# Lesson 12 — Finishing traffic control: shaping, policing, buffer acceptance, and scheduling

Continuation of `9-TraffControl.pptx` (slides 23–65), picking up exactly where
lesson-11 Part B left off (right after classification) and finishing the chapter.

---

## Specifying an application's throughput requirement

[SLIDE 9-TraffControl:23 — Quality of Service parameters: Throughput]

Before deciding how to treat traffic differently, a network engineer needs a precise
way to say *how much* throughput an application needs. Several naive answers were
tried and discarded in the discussion:

- **Bytes/bits per second alone** doesn't distinguish a *constant*-rate application
  (e.g. voice over IP) from a *bursty* one (e.g. web browsing) that sends the same
  average volume but in short, intense bursts followed by silence — yet the two put
  very different demands on **buffers**: a constant-rate flow barely needs any,
  while a bursty flow needs enough buffer to absorb the burst without loss.
- **Packets per second** doesn't help either, since most Internet packets are already
  close to the ~1500-byte MTU, so it doesn't capture burstiness any better than bytes.
- **Peak and average rate together** is more informative (and matches intuition: a
  big file download sits close to its average rate, voice over IP has peak ≈ average,
  while web browsing can have a peak 5–10× its average, which is what lets a page
  load quickly), but it pushes the problem elsewhere: specifying an "average" also
  requires specifying *over what time window*, and different applications would
  need different windows, which is awkward to standardize.

### The token bucket

[SLIDE 9-TraffControl:24 — Token bucket]

![Token bucket: filling at rate R, draining by packet size L on arrival](slides/9-TraffControl-24.png)

The standard solution networking engineers use instead: a **token bucket**, with
just two parameters — rate **R** (tokens/second, i.e. bits or bytes per second) and
depth **B** (maximum tokens, i.e. the burst size). The bucket starts full, refills at
rate R up to the cap B, and for each arriving packet of length L: if the bucket holds
at least L tokens, the packet is accepted and L tokens are removed; otherwise the
packet is outside the contract.

**Exercise: how many bits does a token bucket (R, B) accept in T seconds?**
Answer: **T·R + B**. During T seconds the bucket gains T·R tokens from refilling;
the extra B comes from the worst case where the bucket starts completely full (a
burst of up to B bits arrives instantly and drains it), after which only the steady
rate R applies for the rest of the interval. This single number is exactly what lets
an operator **dimension buffers**: B bounds the largest burst that must be absorbed
in a short period.

### Two uses of the same mechanism: policing vs. shaping

[SLIDE 9-TraffControl:26 — Shaping]

![Shaping: delaying packets until they conform to the token-bucket envelope](slides/9-TraffControl-26.png)

[SLIDE 9-TraffControl:27 — Policing and shaping in the traffic-control pipeline]

![Classification feeding into shaping or policing before the buffer](slides/9-TraffControl-27.png)

The *same* token-bucket test can be applied in two different modes:

- **Policing**: non-conforming packets are **discarded** (or marked) outright. Used
  by an operator (e.g. 5G, DSL) to enforce a hard traffic contract — exceed your
  negotiated rate and your excess traffic is simply dropped.
- **Shaping**: non-conforming packets are **delayed** instead of dropped, held back
  until the bucket refills enough to admit them. The output is then guaranteed to
  conform to the (R, B) envelope, which is useful both to protect downstream buffers
  and as a practical bandwidth cap — e.g. throttling a user's traffic to a few
  hundred kbps once they've used up a data allowance, while still letting some
  burstiness through.

Both sit in the router right after classification: classify first, then shape/police
the packets belonging to each class before they reach the buffer.

## Buffer acceptance: which packets get into the buffer at all?

[SLIDE 9-TraffControl:29 — Buffer Acceptance]

Once packets are classified (and shaped/policed), the next algorithm decides whether
an arriving packet is admitted to the buffer. Two questions any such algorithm must
answer: **when** to start discarding, and **which** packet to discard. Design
constraint raised early in the discussion: once packets are *inside* the buffer, you
generally don't want to do expensive lookups/sorting on them — it's cheaper to make
the accept/reject decision once, at the input, than to repeatedly search or re-sort
an already-full buffer under load.

### Tail drop: the default, and its problems

The simplest policy, **tail drop**: accept the packet if the buffer isn't full,
otherwise discard it. It's trivial to implement and is the default in most routers
and switches — but it has two real weaknesses:

1. **No notion of priority.** It treats all packets identically, so there's no way to
   protect important traffic (e.g. VoIP, video conferencing) over less important
   traffic (e.g. background downloads, cloud backups, OS software updates — which
   deliberately throttle themselves to avoid competing for bandwidth). Whether a
   given flow even *counts* as "important" is itself context-dependent: a university
   treats VoIP as important because its office phones depend on it, a physics
   department might consider large CERN data transfers critical, and a lecture hall
   might treat a polling tool as important and Netflix as not — the point being that
   it's normally the **network operator**, not the user, who decides.
2. **Bufferbloat.** TCP's congestion control actively tries to fill whatever buffer
   is available before it sees loss. Years ago, many home access routers used all
   their available RAM for buffering (to *avoid* packet loss), which meant a single
   large download could push the buffer's queuing delay up to multiple **seconds**
   — making interactive traffic sharing that link (SSH, DNS lookups) painfully slow,
   even though the download itself wasn't "misbehaving." This single effect motivated
   much of the later work on smarter buffer management.

### Active Queue Management (AQM) and the CoDel algorithm

[SLIDE 9-TraffControl:32 — Active Queue Management: goodput/delay vs. incoming throughput]

![Goodput rising then falling, and delay rising sharply, as incoming load increases](slides/9-TraffControl-32.png)

As incoming load increases past the link's capacity, **goodput** (application-level
throughput, excluding wasted retransmissions) rises, then actually **falls** — because
retransmitted packets that already made it through still consume capacity without
contributing to goodput — while **delay** rises and eventually explodes once losses
trigger TCP retransmission timeouts. Active Queue Management (AQM) techniques try to
keep the router operating away from this bad regime.

A real measurement study (10 years old, 50 ms RTT, TCP CUBIC) sending 4 long TCP
downloads plus short ICMP/UDP request-response traffic plus a 64 kbps VoIP call
through a plain tail-drop (`pfifo_fast` on Linux) bottleneck found:

[SLIDE 9-TraffControl:35 — Impact on Voice over IP]

![VoIP delay distribution badly affected by concurrent TCP downloads under tail drop](slides/9-TraffControl-35.png)

- On a 100 Mbps link: ~90 Mbps TCP goodput (the rest is protocol overhead/retransmits),
  but **80 ms** of added latency for interactive traffic.
  On a 10 Mbps link: ~9.2 Mbps TCP goodput, but latency **doubled** (added ~100 ms)
  compared to the already-present 50 ms RTT.
- VoIP suffered badly: only 40% of packets had under 20 ms delay; 20% had **over
  70 ms** — all caused by just 4 concurrent TCP downloads sharing the link with a
  tiny 64 kbps voice stream.

**What's the ideal queue occupancy?** The class worked through the trade-off directly:
an *always-empty* queue is ideal for VoIP/interactive traffic (minimum latency) but
terrible for TCP throughput (any burst loses multiple packets at once, forcing a
retransmission timeout and halving the congestion window). A queue with *many*
packets helps TCP ramp up its throughput but adds latency for everyone else. The
sweet spot is **a few packets** — just enough that the output link is never left
idle waiting for data, without letting delay build up.

**CoDel (Controlled Delay)** — roughly 20 years in the making, deliberately minimal
in parameters (too many knobs makes a technique impossible to deploy safely) — targets
exactly this: it measures each packet's **sojourn time** (time spent in the queue,
a better congestion signal than raw queue occupancy) and tracks the **minimum**
sojourn time over a sliding interval. If that minimum stays below a target, nothing
is dropped (no congestion); otherwise it starts dropping **probabilistically**, at a
rate that grows with how far the minimum sojourn time exceeds the target. Suggested
parameters: a 100 ms measurement interval, 5 ms sojourn-time target.

**Why probabilistic rather than deterministic drop?** Deterministic (if-this-packet-
arrives-when-full, drop-it) is cheaper to implement, but **probabilistic drop is
fairer**: it drops packets roughly in proportion to how much traffic each flow is
contributing, so a large download is far more likely to lose a packet than an SSH
session sharing the same queue, rather than an unlucky SSH packet getting dropped
just because it happened to arrive at the wrong instant.

**Which packet to drop, once you've decided to drop one?** Four options were compared:

- **Drop the incoming packet** — simplest (nothing to do, since it was never
  enqueued), but for TCP it **delays loss detection**: the receiver only notices the
  gap once later packets (already in flight) arrive, triggering duplicate ACKs.
- **Drop the packet at the tail of the queue** — the packet already in the buffer is
  closer to being transmitted, so it's generally better to send it and drop the
  *new* arrival's slot instead... except for TCP specifically, dropping from the tail
  lets the **next, later sequence number** reach the receiver sooner, which triggers
  faster duplicate-ACK-based loss detection than waiting for the next packet to
  arrive after a dropped incoming one.
- **Drop a random packet in the queue** — more likely to hit the flow actually
  causing congestion (the one sending the most), but needs random-access structure
  (e.g. an array, not a linked list) for the queue, which is more complex to implement.
- **Drop the entire queue** — reasonable on a core/backbone router serving thousands
  of independent TCP connections (clears roughly one packet from very many flows at
  once), but a bad idea on an access link with few flows (e.g. a home ADSL line),
  where it would hit far too few connections far too hard.

[SLIDE 9-TraffControl:41 — Impact on Voice over IP (CoDel vs. FIFO/tail drop)]

![CoDel substantially reducing induced VoIP latency compared to plain tail drop](slides/9-TraffControl-41.png)

Measured benefit of CoDel on the same test setup: on the 100 Mbps link, TCP goodput
stayed essentially unchanged, but mean induced latency dropped from ~80 ms to ~30 ms;
on the 10 Mbps link, latency dropped by roughly 60 ms versus tail drop, for only a
small loss in goodput. VoIP delay improved similarly — a clear win for interactive
and real-time traffic at almost no cost to bulk throughput.

## Queuing and scheduling: treating classes differently

[SLIDE 9-TraffControl:45 — The traffic control building blocks]

![Classification, shaping/policing, queuing, and the scheduler, end to end](slides/9-TraffControl-45.png)

Once traffic is classified, packets of different classes can be placed in **separate
queues**, and a **scheduler** decides which queue to serve next. Several scheduling
disciplines were covered:

### Priority scheduling

[SLIDE 9-TraffControl:48 — Priority scheduling]

![Serve high priority first, then medium, then low — pseudocode](slides/9-TraffControl-48.png)

Always serve the highest-priority non-empty queue. Gives the best possible delay and
throughput to high-priority traffic, but risks **starvation**: a low-priority queue
can, in principle, never get served at all if higher-priority queues are never empty
— so it must be used carefully (don't put traffic that must eventually be served into
the lowest priority tier unconditionally).

### Round-robin and its fairness problem

[SLIDE 9-TraffControl:50 — Round-Robin scheduling]

![Visiting each queue in turn, one packet per visit](slides/9-TraffControl-50.png)

Visit each queue in turn, sending (at most) one packet per visit. Fairer than
priority (every queue gets a turn every cycle), but **not fair at the byte level**:
a queue sending large packets gets more actual bandwidth per cycle than a queue
sending small ones, since round-robin operates per-packet, not per-byte.

### Deficit Round-Robin (DRR): fairness with variable-length packets

[SLIDE 9-TraffControl:53 — Deficit Round-Robin: example]

![Each queue accumulating a deficit counter per visit, charged by packet length](slides/9-TraffControl-53.png)

DRR fixes round-robin's byte-fairness problem: each queue has a **deficit counter**,
incremented by a fixed **quantum** every time the queue is visited. A packet is sent
only if the queue's deficit covers its length (and the deficit is then reduced by
that length); otherwise the packet waits for the next visit. This makes DRR fair
across variable-length packets, unlike plain round-robin.

### Weighted Round-Robin (WRR)

[SLIDE 9-TraffControl:55 — Weighted Round-Robin: line-rate shares]

![Static A/B/C bandwidth shares when all queues are saturated](slides/9-TraffControl-55.png)

WRR gives each queue a configurable **weight** by letting its identifier appear
multiple times in the scheduling cycle (e.g. cycle `A, B, B, C` gives B twice the
share of A or C). When every queue is sending at least at its target rate, each gets
exactly its configured share of the output link (e.g. A=25%, B=50%, C=25% for that
cycle).

**What happens with a burst, when queues are *not* all saturated?**

[SLIDE 9-TraffControl:57 — Weighted Round Robin: impact of a burst of traffic]

![A, B, C shares shifting as queue C's offered load increases from 0% to 100%](slides/9-TraffControl-57.png)

The class worked through this by hand for weights A=1, B=2, C=1 (so a target share
of A=25%, B=50%, C=25%), with A and B always saturated (sending at full line rate)
and C's offered load varied from 0% up to 100% of the line rate:

- While **C sends less than its 25% share**, every packet C offers gets served
  quickly (the scheduler visits C's slot in the cycle often enough that C's queue
  never really builds up), so **C's output tracks its input exactly** — linear, not
  some curved function. The leftover bandwidth (100% − C's share) is then split
  between A and B in their relative weight ratio (2:1 for B:A in this example).
- Once C's offered load reaches its 25% target share, C is saturated too, and from
  that point on the shares freeze at the configured A=25%/B=50%/C=25%, regardless of
  how much more C tries to send (the excess simply queues up and grows C's backlog,
  or is dropped by buffer acceptance).

A second worked example with weights A=75%, B=24%, C=1% and offered loads A=20%,
B=60%, C=100% (of a 100 Mbps link) illustrates the general rule cleanly: a queue
offering **less** than its configured share always gets served immediately and uses
exactly what it offers (A here uses only 20%, its full offered load, since its queue
never has a backlog); the **remaining** capacity (100% − actual A usage = 80% here)
is then split among the still-contending queues in proportion to *their* weights
(B:C = 24:1), giving B ≈ 24% (it also offers less than that split would need, so B's
own 60% offered load is throttled to whatever its weight affords once A's leftover is
accounted for) and C getting whatever remains, up to filling the link to 100% total.
The broader point: configuring a **high weight on low-volume, latency-sensitive
traffic** (like A in this example) is a practical way to get it consistently low
delay even on a router that only offers weighted round-robin / DRR, not a dedicated
priority scheduler — and any genuinely idle capacity still gets handed to
lower-priority traffic rather than wasted.

### Combining buffer acceptance with multiple queues

With several weighted queues, **which one is "responsible" for congestion is not
simply "the low-weight one"** — any queue growing faster than its scheduled service
rate will start accumulating backlog. The practical rule: whichever queue currently
holds the **most packets** is the one being overloaded relative to what the
scheduler is giving it, so buffer-acceptance decisions (which packet/queue to
discard) can key off queue *length*, not weight.

### Fair Queuing + CoDel (FQ-CoDel)

[SLIDE 9-TraffControl:60 — Fq-Codel: scheduler]

![FQ-CoDel: hashing flows into queues, serving new-flow queues before old ones](slides/9-TraffControl-60.png)

FQ-CoDel combines DRR-style fair queuing with CoDel's delay-based dropping. Since
one queue per TCP connection is the ideal but impractical to maintain exactly, flows
are hashed (by source/destination IP and port) into a bounded number of queues.
Queues are split into two lists — **new** (just received a packet after being empty —
assumed interactive, served first) and **old** (already had packets — served in
round-robin after the new list) — giving short, bursty flows like DNS lookups
effectively immediate service without starving ongoing bulk flows. In the same
measurement setup as before, FQ-CoDel drove the induced latency for both interactive
traffic and VoIP down to essentially **zero**, with goodput slightly *better* than
plain CoDel or tail drop — fair queuing turns out to help even the raw throughput
picture, not just latency, as long as the number of concurrent connections stays
modest (it degrades only once connection counts climb into the hundreds or
thousands, e.g. on a busy backbone link).

### Combining scheduling disciplines

[SLIDE 9-TraffControl:64 — Combining schedulers]

![A priority scheduler feeding into a weighted round-robin scheduler for the remaining classes](slides/9-TraffControl-64.png)

Schedulers can be nested: e.g. a priority scheduler always drains a small voice
queue first, and whatever bandwidth is left over is split by a round-robin (or
weighted round-robin) scheduler among the remaining data classes. Worked example:
voice at 10% offered load with top priority always gets served immediately (using
exactly its 10%); the remaining 90% is split by plain round-robin among three equal
data classes (data1, data2, data3), each getting 30% — if any of them offers more
than that 30% share, its excess simply queues up (and may be discarded by buffer
acceptance), while the others are unaffected.

---

This completes the traffic-control pipeline: **classifier** → **shaper/policer**
(token-bucket based) → **buffer acceptance** (tail drop, or AQM like CoDel) →
**queuing strategy + scheduler** (priority, round-robin, DRR, WRR, FQ-CoDel, or
combinations). These are exactly the building blocks a home router — or any router
in the network — uses to give different traffic classes different treatment.
