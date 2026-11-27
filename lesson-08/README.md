# Lesson 08 — Reacting to link failures: detection, MPLS protection, LFA and remote LFA

Source: the first part of `5-SR-failures.pptx` (slides 1–57). The lesson asks a
simple question — how can a network react when a link fails? — with the focus on
**link** failures rather than node failures. It starts from measurements of real
failures, then covers failure detection and routing convergence, and then three
families of local repair: MPLS-based, pure-IP (loop-free alternates) and, briefly,
segment routing. The segment-routing material (the limits of remote LFA,
topology-independent LFA, micro-loops) continues in lesson 09.

---

## Part A — Link failures in real networks

[SLIDE 5-SR-failures:2 — Agenda: link failures, routing convergence, MPLS-based, IP-based and SR-based fast restoration]

### What an IS-IS trace can show

[SLIDE 5-SR-failures:3 — Network measurements (Abilene IS-IS data)]
[SLIDE 5-SR-failures:4 — IS-IS events]

Twenty years ago the Abilene network (the US research backbone, about a dozen
routers, running IS-IS) published raw `tcpdump` traces of the IS-IS packets seen on
one router. Because every link-state change is flooded to every router, a trace taken
at a single router reveals every event in the network. The events that can be told
apart in IS-IS are:

- **Refresh LSPs** — an LSP has a lifetime (20 minutes by default, configurable up to
  65,500 seconds, since the field is 16 bits) and must be re-sent when it expires even
  if the topology did not change.
- **Adjacency down / up** — a link coming up or going down. When a link comes up the
  adjacency usually appears first, and a second LSP announcing the IP prefix follows a
  fraction of a second later, once the router has assigned the address.
- **Metric changes** — operators change a link's weight to divert traffic from one
  path to another.
- **Overload bit** — a router sets it in its LSP to say "do not forward through me".
  Routers do this while booting, until their BGP sessions are up and they have the full
  routing table; forwarding through a router that is still learning routes would cause
  a transient problem. Seeing the overload bit therefore reveals reboots.
- **Lifetime set to zero** — the LSP is being purged because the router was removed
  from the network (rare).

[SLIDE 5-SR-failures:6 — Link down events: 71 failures in one month]
![Link down events in Abilene](slides/5-SR-failures-06.png)

During the month studied, Abilene saw about 110 LSPs per hour in steady state with
peaks at events, and **71 link failures in one month** — a lot for a dozen routers.
Failures come in clusters, for two reasons. IS-IS links are unidirectional, so one
physical failure shows up as two events. And operators do maintenance in a reserved
window (for example 4–5 a.m.). A third pattern is **link flapping**: a transceiver
whose transmit power is marginal may be heard by the far end one minute and not the
next, so the link bounces up and down. Flapping is a warning sign that an interface is
degrading and will probably fail completely within weeks or months, so it can be
used to predict failures.

### A larger network

[SLIDE 5-SR-failures:8 — Link failures in a large ISP (tier-1, 400 routers, TE enabled)]
[SLIDE 5-SR-failures:9 — Hourly IS-IS load]

The same analysis was done on a worldwide tier-1 ISP with 400 routers in one IS-IS
area, using RSVP-TE traffic engineering. The load was far higher and very variable,
even though the operators had set the LSP lifetime to almost a day to reduce
refreshes: only **6 %** of the LSPs were refreshes, so the rest reflected real
changes.

[SLIDE 5-SR-failures:10 — Adjacency changes per hour]
![Adjacency changes per hour in the tier-1 ISP](slides/5-SR-failures-10.png)

Over the month there were about 5,000 adjacency-down and 4,000 adjacency-up events —
roughly **ten events per router per month**, with some hours above 140 events
(flapping or maintenance). The network keeps working despite all of them, so it has
to be able to react to failures routinely.

---

## Part B — Detecting failures and converging

[SLIDE 5-SR-failures:12 — Detecting link failures]

The first step is detection. Options, from best to worst:

- **The physical/data-link layer.** On optical fibre, absence of light is detected
  within about 10 ms and the interface raises an interrupt. This does not work
  everywhere: on wireless links the signal may be absent while the link is "up", and
  if a router is connected to another through a switch it does not see the failure
  directly.
- **Routing-protocol timers.** BGP sends a keepalive every 30 s and declares the peer
  dead after 90 s. OSPF hellos default to every 10 s with a 40 s dead interval, and
  IS-IS is similar. These timers are processed by the router's main CPU, so they cannot
  be made very short without overloading it.

The operational target is **recovery in less than 50 ms**. The figure comes from
optical-layer protection, which always recovers within 50 ms, and it is good enough
that voice calls and TV streams show no visible glitch. BGP and OSPF timers are about
a thousand times too slow.

### BFD

[SLIDE 5-SR-failures:13 — Faster detection with BFD]

**BFD** (Bidirectional Forwarding Detection) is a simple UDP-based protocol designed
to run on the line card's own small CPU, not on the router's main CPU. It has two
modes:

- **Poll/final** — a router sends a poll (as often as every millisecond if wanted) and
  expects an immediate final reply, generated by the far line card.
- **Asynchronous** — each side announces how often it will send BFD packets (for example
  every 10 ms and every 20 ms respectively); if several in a row (for example three)
  are missing, the link is declared down.

The timers are tuned according to the line card, CPU and reaction time wanted: too
aggressive and a very short transient problem gets advertised through the whole
network; too slow and detection is late. Detection in the order of 10 ms is typical.
The advice is to use BFD, not to tune BGP keepalive or OSPF hello timers.

### How fast can IS-IS converge?

[SLIDE 5-SR-failures:14 — Tuning IS-IS for fast convergence]
[SLIDE 5-SR-failures:15 — Important factors: time to update a FIB entry]
[SLIDE 5-SR-failures:16 — Factors influencing IS-IS convergence]

About twenty years ago, together with Cisco, the lecturer's group modelled what
affects IS-IS convergence after a link failure. The key hardware fact is that the
routing table is updated on the main CPU, but then the **FIB**, implemented in
hardware, has to be updated entry by entry. Measured on the router of the time that
took about **110 µs per prefix** (about 70 µs on modern routers). With about a
million IPv4 prefixes on the Internet, a failure that forces a large FIB rewrite is
costly. The other factors that were varied:

- **LSP processing time** — 2–4 ms per LSP then, less now.
- **LSP pacing timer** — IS-IS paces the LSPs it sends so that a fast router does not
  overload a small one; the default was 100 ms between LSPs (values of 33 ms and 6 ms
  were also tried).
- **Initial SPF wait** — after receiving an LSP the router waits 10–100 ms before
  running Dijkstra, because the LSP for the other direction of the same link will
  probably arrive immediately and a second SPF run would be wasted.
- **SPF computation time** — 20–30 ms on the 400-router tier-1 ISP, 2–4 ms on GÉANT.
- **Full versus incremental FIB update** — updating only the prefixes whose path
  changed is clearly better, but needs a hardware data structure that supports
  incremental updates.

[SLIDE 5-SR-failures:17 — Fast convergence in the GÉANT network]
![Convergence time per link in GÉANT](slides/5-SR-failures-17.png)
[SLIDE 5-SR-failures:18 — Fast convergence in a tier-1 ISP]
![Convergence time per link in the tier-1 ISP](slides/5-SR-failures-18.png)

On GÉANT (the European research backbone) convergence is a few tens of milliseconds
for most links and up to about 200 ms for some, and a full FIB update is clearly
worse than an incremental one. A long initial SPF wait costs time on every router
along the way, so waiting only about 10 ms is better. On the tier-1 ISP, for the 50
most important links, a full FIB update gives up to about 400 ms and incremental
updates with a short initial wait bring the worst link down to about 200 ms.
Topology and network size mattered much more than link delay or prefix count.

The conclusion is that a well-tuned IS-IS converges in roughly **400 ms** in a
worldwide network, still an order of magnitude above 50 ms. Reaching 50 ms needs a
different idea, common to all three techniques that follow: **repair locally**. The
router next to the failed link immediately sends traffic around the failure, and the
routing protocol updates the other routers' tables later without hurting traffic.

---

## Part C — MPLS-based fast restoration

[SLIDE 5-SR-failures:21 — Benefits of MPLS compared to IP]

MPLS suits this because its label forwarding table can be precomputed and does not
depend on the IP topology. With RSVP-TE one can build an LSP from A to B that avoids a
given link or router (link-disjoint and node-disjoint LSPs), so a repair can be
installed in advance.

### End-to-end secondary LSP

[SLIDE 5-SR-failures:22 — End-to-end secondary LSP]
![End-to-end secondary LSP](slides/5-SR-failures-22.png)

For traffic from R3 to R2 along a primary LSP, R3 also precomputes a **secondary
LSP** sharing no link with the primary (compute the primary's path, remove its links
and routers from the topology, rerun Dijkstra). When a failure is detected, R3 only
has to switch the entry in its own label forwarding table; the other routers'
tables are already in place, so gigabits of traffic move with one local change. The
difficulty is **detection**: R3 must learn that a link somewhere along the path
failed. Sending an acknowledgment per packet is impossible at that rate; a BFD
session between the two ends of the LSP can work, provided the LSP is bidirectional
(it is harder for unidirectional LSPs).

### Link protection

[SLIDE 5-SR-failures:23 — Link protection]
![Link protection with one backup LSP per link](slides/5-SR-failures-23.png)

A better design protects each link individually, since a neighbour can run BFD over
the link itself. For each link of the primary LSP a protection LSP is pre-established
around that link. The trick for the label tables is that when R3 detects that R3–R5
has failed, it pushes a label onto the packet and sends it over the protection path,
and the protection path swaps the label so that **the packet arrives at R5 carrying
the same label it would have had on the primary path**. From R5 on, the packet follows the primary LSP unchanged. Each router
along the protection path only needs to give the packet the label that the rejoining
router expects, and the repair is again one local switch.

### Protecting many LSPs together

[SLIDE 5-SR-failures:24 — Can we protect several LSPs together?]
![One protection LSP shared by several primary LSPs](slides/5-SR-failures-24.png)

One protection LSP per primary LSP does not scale if thousands of LSPs cross a link.
Because MPLS has a **label stack**, one protection LSP per link is enough: on R5, for
each primary entry that uses R5–R4, the backup action is "push the protection label,
then perform the primary swap" — that is, also set the inner label R4 expects. The
protection LSP (through R1 and R2 here) is popped at the penultimate router (R2), so
R4 sees exactly the labels it expects. When R5–R4 fails, R5 flips all the affected
entries to their backups at once, and only a single protection LSP, using one label
per router, is needed on R1 and R2.

### Node and SRLG protection

[SLIDE 5-SR-failures:25 — Node protection]
![Node protection](slides/5-SR-failures-25.png)

To protect against the failure of a **node**, the same technique is used but the
protection LSP must end on the router *after* the protected one rather than on the
protected one itself. Router failures are rare in today's networks, so this is not
often configured.

[SLIDE 5-SR-failures:26 — SRLG protection]
[SLIDE 5-SR-failures:27 — SRLG protection exercise]
![Protecting against an SRLG failure](slides/5-SR-failures-27.png)

More important in practice is the **Shared Risk Link Group** (SRLG): different links
that use the same physical infrastructure — the same fibre duct, the same optical
equipment, or the Eurotunnel for links between the continent and the UK. They fail
together, so a link must never be protected by another link in the same SRLG.

[SLIDE 5-SR-failures:28 — SRLG protection in practice]

In practice each link is tagged with a list of integers (whose meaning is defined by the operator) identifying the physical facilities it uses, and this is
distributed in the IS-IS database so that every router knows which links share
risk. Technically this is easy; operationally it is hard, because the operator
may lease fibre from another provider that reroutes it without telling them.

---

## Part D — IP-based fast reroute

[SLIDE 5-SR-failures:29 — Agenda]

### The FIB and why it matters

[SLIDE 5-SR-failures:30 — Flattened FIB]
![Flattened FIB](slides/5-SR-failures-30.png)

Can plain IP, without MPLS, also reach 50 ms? First look at how a router stores its
forwarding table. In the **flattened FIB**, BGP and IGP information are combined: if
prefix P is announced by AS1 through two next hops R5 (preferred) and R6, then P is
stored directly as "via R5's interface". When the link to R5 fails, BGP must
converge, then every affected entry (potentially a million prefixes like P) has to be
rewritten at about 100 µs each.

[SLIDE 5-SR-failures:31 — IP-based fast reroute: key idea]
[SLIDE 5-SR-failures:32 — Hierarchical FIB]
![Hierarchical FIB](slides/5-SR-failures-32.png)
[SLIDE 5-SR-failures:33 — The hierarchical FIB: primary and backup interface plus a flag]

Modern routers use a **hierarchical FIB**: prefix P points to its BGP next hop
(R5/32), and the next hop points to an outgoing interface. If the next hop changes,
only a pointer is rewritten. The next step is to store, for each primary outgoing
interface, a **backup interface** and a flag. If the flag says the link is up,
packets use the primary; on a failure **one memory write flips the flag** and every
dependent prefix moves to the backup at once. The routing protocols update the
tables properly in the background. The price is more memory lookups per packet in the
hardware.

The key idea of IP fast reroute is therefore: a router can quickly reroute packets
sent over link *i* if **all** destinations that were reached via *i* can be reached via
another link without passing over *i*. The destination-by-destination alternatives
would require per-prefix updates and lose the speed advantage.

### Loop-free alternates (LFA)

[SLIDE 5-SR-failures:34 — How can we reroute quickly?]
[SLIDE 5-SR-failures:35 — Sub-50 ms recovery in pure IP networks]
![Loop-free alternates: reroute to a neighbour](slides/5-SR-failures-34.png)

If R3–R5 fails, R3 could send R5-bound traffic to its other neighbour R1 instead. A
**loop-free alternate** (RFC 5286) is a neighbour N of the router S such that N's own
shortest path to the destination D does not come back through S:
`dist(N, D) < dist(N, S) + dist(S, D)`. This must hold for **every** destination that
S reaches over the failed link, because the switch is done by flipping a single flag
for all of them.

[SLIDE 5-SR-failures:36 — Loop-free alternate]
![Checking an LFA on R5's SPT](slides/5-SR-failures-36.png)

Practical test: compute the shortest-path tree of the candidate neighbour and check
that the protected link does not appear in the paths to the affected destinations.
Examples from the lesson:

- R3 cannot use R1 to protect R3→R5: R1's shortest path to R5 goes back through R3, so
  the packet would return to R3 (a loop).
- In the other direction R5→R3 *can* be protected by R1: R1's shortest path to R3 is
  direct, not through R5.

[SLIDE 5-SR-failures:37 — Loop-free alternate: example (R5 as LFA for R4→R2)]
![Can R5 protect R4→R2?](slides/5-SR-failures-37.png)

The example R4→R2 shows the trap of **equal-cost multipath**. The destinations R4
reaches over R4→R2 are R2, R1 and R3. R5 has two equal-cost paths to R2 (via R1 and
via R4), so half of the packets for R2 would be sent back to R4 and R5 is **not** an
LFA.

[SLIDE 5-SR-failures:38 — Loop-free alternate: example (can R5→R1 be protected?)]
![Can R5→R1 be protected?](slides/5-SR-failures-38.png)

For R5→R1, the destinations reached via R1 are R1, R3 and R2, and the candidates are
R5's neighbours R4, R6 and R3. R4 and R6 fail, because their own shortest paths to
some of these destinations use R5–R1. R3 works: its shortest path to R5 happens to use the
R1–R5 link, but R5 is not a destination being rerouted, so that is harmless; only
R1, R3 and R2 matter. The method a router follows when it configures a link is
exactly this: compute its own SPT, list destinations reached via the protected link,
compute the candidates' SPTs, intersect, stop as soon as a candidate fails.

[SLIDE 5-SR-failures:39 — LFA coverage]
![LFA coverage on real networks](slides/5-SR-failures-39.png)

On Abilene, GÉANT and a large ISP, LFAs cover most links, with one exception: a ring
topology of a network that no longer exists, where LFAs are very hard to find. The
rule of thumb that came out of the exercises is that **triangles are well protected
and squares are not**, so a network designed for LFA should contain many triangles
and few squares. Two exercises (slides 40–41) had students mark, for each
*directed* link, whether an LFA exists and which neighbour it is; links must be
considered in each direction because one direction can be protected and not the other.
Whenever an LFA exists it is preferred to anything more complicated, because it needs
no encapsulation.

### Not-via addresses

[SLIDE 5-SR-failures:45 — How to improve coverage? Not-via addresses]
![Not-via addresses](slides/5-SR-failures-45.png)
[SLIDE 5-SR-failures:46 — Fast reroute using not-via addresses]
![Tunnelling to a not-via address](slides/5-SR-failures-46.png)

To protect squares too, one proposal defines extra addresses: `R2nvR4` means "R2,
reached without passing through R4". When R4–R2 fails, R4 encapsulates packets
towards R2's not-via-R4 address, which follows a path that avoids the failed link, and R2
delivers them to their destinations. [SLIDE 5-SR-failures:47 — Limitations of not-via] The drawback is that each such address needs its own
Dijkstra (on the topology with the excluded element removed), on every router, which
does not scale in the control plane, so not-via was never deployed.
(The hidden slides on U-turns were not presented.)

### Remote LFA

[SLIDE 5-SR-failures:48 — Use remote LFA]
![Remote LFA: tunnel to a non-neighbour](slides/5-SR-failures-49.png)

The practical way to improve coverage is the **remote LFA**: a router that is *not* a
neighbour but can reach all the affected destinations without using the failed link,
reached through a tunnel. Finding it uses two sets, shown for the link R4→R2:

[SLIDE 5-SR-failures:49 — P-space]
[SLIDE 5-SR-failures:50 — Extended P-space]
![Extended P-space](slides/5-SR-failures-50.png)
[SLIDE 5-SR-failures:51 — Q-space]
![Q-space](slides/5-SR-failures-51.png)

- **P-space**: the routers R4 (the head of the failed link) can reach without using the
  failed link. The **extended P-space** adds the routers reachable from R4's
  neighbours without using the link.
- **Q-space**: the routers that can reach the other end of the failed link (R2)
  without using the failed link.

[SLIDE 5-SR-failures:52 — Intersection between P and Q spaces]
![P ∩ Q](slides/5-SR-failures-52.png)
[SLIDE 5-SR-failures:53 — Remote LFA]
![Remote LFA tunnel](slides/5-SR-failures-53.png)

A router in the intersection can be reached from R4 and can then deliver packets to R2
without touching the failed link. In the lecture's example the intersection is R3 (the
slide animation then illustrates the tunnel with R1 as endpoint — the lecturer
mentioned both). When several exist, the best is the one
minimizing `cost(head, RLFA) + cost(RLFA, tail)`. The tunnel can be IP-in-IP, GRE,
MPLS with LDP, or segment routing.

[SLIDE 5-SR-failures:54 — Segment routing to the rescue]
![Segment routing to the rescue](slides/5-SR-failures-54.png)

When link weights are **symmetric**, it can be proven that if P and Q do not
intersect they are at least **adjacent**: some P-space router has a direct link to a
Q-space router. Then segment routing solves it: a node segment to the P-space router
followed by an **adjacency segment** over that link; once packets are in Q-space, they can reach the tail by
any path.

[SLIDE 5-SR-failures:55 — Remote LFA coverage]
![Remote LFA coverage](slides/5-SR-failures-55.png)

With remote LFAs the coverage becomes very high — most links in most networks can be
protected.

### Exercise: a frequent ISP topology

[SLIDE 5-SR-failures:57 — A frequent topology in ISP networks]
![PE1/PE2 with P1/P2](slides/5-SR-failures-57.png)

In a point of presence an ISP typically connects two PE routers to two provider
routers (P1, P2) that go to the backbone. The link PE1–PE2 is only meant as a
backup, so its weight is very low (5) while the uplinks are expensive (999), and the P1–P2
link is 100. How are the three PE links (PE1–P1, PE1–PE2, PE2–P2) protected?

- **PE1–P1:** no neighbour is an LFA (PE2 would send traffic back), but a remote LFA
  exists. P-space of PE1 = {PE2, P2}; Q-space of P1 = {P2, P1}; the intersection is
  **P2**, which is therefore a remote LFA.
- **PE1–PE2:** P-space and Q-space do not intersect but are adjacent, so an
  adjacency segment can be used: a node segment to P1 and then the adjacency segment
  P1→P2.
- **PE2–P2** is symmetrical to PE1–P1.

(Weights are asymmetric in some real topologies, which is exactly the case in which
remote LFA can fail — the subject of the next lesson. The in-class discussion of the
last two links was hard to follow in the recording, so the details above are
reconstructed from the slide topology and the method.)
