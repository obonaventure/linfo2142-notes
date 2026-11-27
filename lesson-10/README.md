# Lesson 10 — Flood and prune, and source trees

Continuation of `10-Multicast.pptx` (slides 25–34), picking up exactly where lesson
09 Part B left off: reverse-path forwarding and the flood-and-prune construction of
a broadcast tree. Most of the lesson is a hands-on blackboard exercise, so this note
follows the worked example rather than just the slides.

---

## Recap: the RPF check

[SLIDE 10-Multicast:25 — Flood and prune: how to broadcast a packet in this network?]

![Example topology with 11 routers and asymmetric weights](slides/10-Multicast-25.png)

Quick reminder of the rule from last week: when a router receives a packet, it looks
up not the destination but the **source address** in its unicast routing (forwarding)
table. If the packet arrived on the interface that is the shortest path *to the
source*, it is forwarded on all other interfaces; otherwise it is discarded. This is
the **reverse path forwarding (RPF) check**. It guarantees that exactly one copy of
the packet reaches each router (Dijkstra's tie-break always leaves one single
shortest path), so there is no need for sequence numbers or any other loop-prevention
state — the unicast FIB, which already exists, is enough.

## Worked example: building the broadcast tree

[SLIDE 10-Multicast:27 — Flood and prune: can you draw the forwarding tree?]

![The resulting broadcast tree on the 11-router topology](slides/10-Multicast-27.png)

Students built the tree link by link, on the topology where the source is attached
to R1 and most links cost 1, except for a few deliberately asymmetric weights (e.g.
R1–R3). The key teaching point, repeated at every hop: **a router always looks at the
shortest path *to the source*, never the shortest path *from* the source.** With
symmetric weights the two coincide, so the mistake is easy to miss until weights are
asymmetric. Going through the topology:

- **R2, R3** both reach the source most cheaply via R1, so both accept the packet
  from R1 and are included in the tree.
- **R4** has equal-cost paths to the source via R2 and via R5 (cost 3 either way).
  With equal-cost multipath, a router keeps only **one** upstream interface — it does
  not do RPF on multiple paths. Which one wins depends on how the routing software
  orders equal-cost next hops; the exercise assumed R2 was selected, so R4 accepts
  packets from R2 and discards any copy arriving from R5.
- **R8** reaches the source only via R2, no ambiguity.
- **R5** could receive copies from R3 or from R4. Its shortest path to the source is
  via R3 (cost 3) rather than via R4 (cost 4), so R5 keeps R3 as its upstream
  interface and discards packets coming from R4 — even though R4 might be "closer"
  geographically in the diagram, what matters is the cost to the source.
- **R7** prefers R3 over R5 and R11 as upstream, by the same logic.
- **R9** clearly prefers R8 over R10 (cost 7) as upstream.
- **R10** can receive from R9, R11, or R5; comparing costs via R11 (4+1=5) and via R5
  (4), R10 selects **R5** as upstream, not R9 or R11.

The general lesson: **flood-and-prune broadcast follows the shortest path from every
router back to the source, not the shortest path from the source outward.** With
asymmetric link weights the resulting tree can look surprising, and it is *not*
optimal from the source's point of view — it is just the cheapest tree to build,
because it reuses the unicast FIB directly instead of requiring a separate Dijkstra
run per source.

## Representing the multicast state

[SLIDE 10-Multicast:28 — Can you formalize the state that a multicast router needs
to store to maintain the multicast tree?]

Once the first packet of a flow has triggered the RPF check everywhere, each router
caches the result instead of redoing the lookup for every packet. The cached entry is
keyed by **(S, G)** — source and group (here G is the broadcast "group") — and holds:

- the **incoming interface**: the one interface from which packets of this (S, G)
  are accepted (the one on the shortest path to S);
- the **outgoing interface list**: initially *all other* interfaces, so that the
  first packet is still flooded everywhere.

This (S, G) state is exactly the mechanism reused later by every multicast routing
protocol, so it is worth being comfortable writing it out by hand for a few routers,
e.g. "on R5: (S, broadcast) → incoming R3, outgoing {R10, R7, R4}".

## Pruning: removing useless branches

Flooding to all outgoing interfaces initially sends packets down branches that no one
wants (e.g. R5 sending to R4 and R10 even if neither has downstream receivers). Two
ways for a router to stop receiving traffic it doesn't need:

1. **Reactive (the "prune" in flood-and-prune).** A downstream router that receives
   a packet failing its own RPF check (i.e., on the wrong interface) — or that simply
   has no receivers and no further outgoing interfaces — sends a **prune message**
   upstream: "I'm not interested in (S, G), remove me from your outgoing interface
   list." The upstream router removes that interface and stops forwarding. This is
   simple but wastes at least one round of useless packets per branch, and prune
   state needs to be **periodically refreshed** (soft state with a timer), or the
   branch re-floods after the timer expires.
2. **Predictive (discussed but more expensive).** A router could run Dijkstra rooted
   at each neighbour to predict, without receiving a single packet, whether that
   neighbour would ever accept its traffic — avoiding the wasted packet, at the cost
   of running one extra SPF computation per neighbour, which does not scale with
   many neighbours or frequent topology changes.

Flood-and-prune's real-world drawback is exactly this: every (S, G) pair installs
state on every router, state has to be refreshed periodically, and on a large network
(or a campus network where many students could originate multicast traffic) this
does not scale — "it would be a nightmare" for the routers' memory and CPU.

## Reacting to failures (flood and prune)

[SLIDE 10-Multicast:29 — Flood and prune: what happens when a link fails? When a
router fails?]

![The broadcast tree before a link/router failure](slides/10-Multicast-29.png)

[SLIDE 10-Multicast:30 — What is the most important limitation of this forwarding
technique? Can you extend it to support IP multicast?]

![Extending flood to true multicast with several groups](slides/10-Multicast-30.png)

Multicast (S, G) state is **derived from the unicast routing table**, so whenever the
unicast table changes, the multicast state built on top of it can become stale:

- **Simplest reaction**: discard *all* multicast state on the affected router and let
  it be recreated when the next packet of each flow arrives. Always correct, but
  wastes the state that was already pruned/optimised, and loses packets until the
  state rebuilds.
- **Smarter reaction**: on each router, check whether the *unicast* change actually
  affects the *incoming interface* for a given (S, G). If the router's path to that
  particular source didn't change (e.g. the failure is on an unrelated part of the
  network), its multicast state for that source stays valid and does not need to be
  rebuilt.

**Router failure vs. link failure.** A link failure is detected and signalled by
OSPF/IS-IS as a single flooded event. A **router** failure is really the simultaneous
failure of *all* of that router's links, but its neighbours typically do **not**
learn this at the same instant — each adjacent link failure is detected and
propagated separately, a few milliseconds apart. So a router may briefly react to
"R3 is reachable, minus one link" before later learning that R3 is fully gone, and it
updates its multicast state incrementally as each piece of news arrives, rather than
in one atomic step. This makes router failure strictly more complex to reason about
than link failure, even though conceptually it's "just" several link failures at once.

### Extending flood and prune to true multicast (not just broadcast)

With two separate groups — say a "red" group reaching R4 and R7, and a "blue" group
reaching R2 and R7 — every router now maintains **one (S, G) state per group that
actually passes through it**, not one state per router overall:

- A router with no downstream interest in a given group (e.g. R4 for the blue group)
  sends a prune message specific to that (S, blue) pair upstream, distinct from any
  prune it might send for (S, red). Pruning is per-(source, group), never a blanket
  "stop sending me everything."
- A router can end up with state for some groups and not others (e.g. R5 might have
  no state at all if it has no downstream receivers for either colour).
- When equal-cost multipath exists, a router still has to settle on **one** upstream
  interface for a given source, the same way as the pure-broadcast case — it does not
  duplicate incoming traffic across multiple upstream links.

This confirms flood-and-prune generalises to multicast directly: broadcast is just
the special case where every router is interested in the group.

## Source trees: building the tree with control-plane messages instead of flooding

[SLIDE 10-Multicast:31 — Limitation of flood and prune: can we use the control plane
to create a source tree?]

The headline problem with flood-and-prune is clear: it wastes bandwidth and router
state proportional to the number of (S, G) pairs flowing through the network, even
for groups with very few receivers, and that state must be refreshed continuously.
**Source trees** replace this flood-then-prune approach with an explicit
control-plane protocol: routers attached to a receiver proactively signal their
interest *towards the source*, building the tree branch by branch, with **no
flooding at all**.

### Building a source tree by hand

[SLIDE 10-Multicast:32 — Reporting membership to source: how can routers attached to
receivers create source trees using control-plane packets?]

![Topology with receivers at R8, R9 and R11](slides/10-Multicast-32.png)

[SLIDE 10-Multicast:33 — Source trees: create the source tree with (S,G) state on
all routers]

![The resulting source tree, built hop-by-hop with join messages](slides/10-Multicast-33.png)

Assume routers R8, R9 and R11 each learn — via a local protocol between hosts and
their first-hop router (**IGMP** for IPv4, **MLD** for IPv6, mentioned but not yet
detailed) — that they have a local receiver interested in (S, G). Each such router:

1. Computes the shortest path **to the source** S (the same unicast table used by
   RPF), to decide which neighbour to talk to.
2. Sends a **join message** identifying (S, G) to that next-hop neighbour, exactly
   following the shortest path towards the source.
3. Any router that receives a join message and has no existing (S, G) state creates
   it (outgoing interface = the interface the join arrived on), then — if it is not
   the source itself — generates and forwards its **own** join message one hop
   further towards the source, again along its own shortest path.

Example: R11's shortest path to S is via R7, R3, R1. R11 joins to R7; R7 has no (S,G)
state, creates it (outgoing = R11) and joins to R3; R3 creates state (outgoing = R7)
and joins to R1; R1 already has the source attached, so it just adds R3 (and
similarly R2, from R8/R9's join) to its outgoing interface list. The join messages
travel leaf-to-root, each hop re-using the already-computed shortest path to the
source, so **no flooding and no Dijkstra recomputation is needed anywhere** beyond
the unicast SPF each router already runs. As before, this is the shortest path *to*
the source, which may differ from the shortest path *from* the source when weights
are asymmetric — the same caveat as flood-and-prune.

This explains why, in a network with sparse receivers (e.g. watching a hyper-local TV
channel that almost nobody subscribes to), the multicast tree naturally stays small:
routers with no join requests simply never create any state for that (S, G), with no
need for an explicit prune step.

## Reacting to failures (source trees)

[SLIDE 10-Multicast:34 — Source tree: what happens when a link/router fails?]

![Source tree after a link failure: branches re-converge via new joins](slides/10-Multicast-34.png)

Just as with flood-and-prune, source-tree state depends on the unicast routing
table, so link/router failures must be reflected in the (S, G) state:

1. OSPF/IS-IS detects the failure and distributes it; every router recomputes its
   unicast shortest paths as usual.
2. Any router whose **shortest path to the source changed** reacts by sending a
   **new join message** along its new upstream path — this is the dynamic
   equivalent of the flood step, except it only happens on the specific routers
   actually affected, not network-wide.
3. Routers *not* affected (their path to the source is unchanged) do nothing.
4. The old branch that is no longer used does not need an explicit teardown message:
   each (S, G) entry has an associated **refresh timer**, maintained by periodic join
   messages from downstream. If a router stops receiving refreshing joins from a
   given interface, it simply lets that interface time out of the outgoing list
   (or sends an explicit prune, as an optimisation). Once a router is left with no
   outgoing interfaces and no local receiver, it in turn lets its own upstream state
   expire — the "disconnection" naturally propagates towards the source without a
   dedicated protocol message.

Worked example: after the R1–R2 link fails, R2 recomputes its path to the source
(now via R4, R5, R3, R1) and sends a fresh join along that new path, rebuilding one
branch of the tree; R8, whose shortest path is now via R9, R10, R5, R3, R1, does the
same independently. Each router only acts on what changed for *it*; there is no
global synchronisation step, and the two new branches converge back onto the parts
of the tree that are unaffected (R3, R1 already have the right state).

Router failures are handled the same way as for flood-and-prune: because the several
link failures implied by one router going down are typically learned at slightly
different times, routers update their joins incrementally as each piece of topology
news arrives, rather than in one atomic recomputation.

---

Next: shared trees (one tree per group instead of one per source), and PIM Sparse
Mode's use of a rendezvous point.
