# LINFO2142 — Computer Networks Configuration and Management
## Lesson 2 — BGP Route Reflectors and Traffic Engineering

[SLIDE 3-BGP-RR-TE:1 — Title: Week 2, BGP Route Reflectors and Traffic Engineering]

Today we continue our discussion with BGP, and we will try to see how BGP route
reflectors work — we'll go beyond what we discussed last week with internal BGP.

[SLIDE 3-BGP-RR-TE:2 — Agenda: how to scale iBGP to large networks, BGP traffic engineering]

Last week we saw that with internal BGP sessions, we are supposed to have a full mesh of
iBGP sessions. But if we have a full mesh, the issue is that the number of sessions we
have to create grows with the square of the number of BGP routers, which is a problem in
very large networks. So today we will see how to scale internal BGP in large networks.

## Recap: IGP / iBGP interactions

[SLIDE 3-BGP-RR-TE:3 — Interactions between IGP and iBGP]

As a reminder of last week: what are the interactions between internal BGP and the
intra-domain routing protocol? iBGP sessions are TCP connections between routers,
typically established between the loopback addresses of the routers, because we want
the iBGP session to remain active even if there is a change in the intradomain topology
— if there is a link failure, we want to keep the iBGP session up. The BGP next-hop is
reachable using the intradomain routing protocol, and we use the intradomain routing
protocol to check the reachability of the BGP next-hop (the first step of the BGP
decision process) and also to compute the cost to reach the BGP next-hop, which is used
for hot potato routing (another step of the decision process).

[SLIDE 3-BGP-RR-TE:4 — Creation of iBGP sessions: manual router configuration example]

To create iBGP sessions, typically it's configured manually on each router. On a Juniper
router (the syntax is slightly different on the FRRouting routers you'll use in the lab),
you have to specify the session type (here, internal), the local address of the router
creating the session, the neighbor's remote address (IPv4 or IPv6), and the AS number.
We discussed last week the use of BGP Next-Hop-Self — advertising the router's own
loopback address as the BGP next-hop instead of the address learned over the external
BGP session — that's an option you can enable here too. Additional configuration
specifies the import/export filters, which you'll practice configuring with Anthony
during the lab.

## Exercise: what happens if iBGP sessions are missing?

The following three exercises reuse the same physical/IGP topology (AS1 with routers
R1, R3, R4, R5, R6, connected to AS2/AS3/AS4/AS5, announcing prefix P from AS2) but vary
which iBGP sessions actually exist, to show what goes wrong when the iBGP full mesh is
incomplete.

[SLIDE 3-BGP-RR-TE:5 — Exercise 1: iBGP sessions only R1–R4 and R1–R5 (no R1–R6, no R4–R5, no R4/R5–R6)]
![Slide 5 — Missing iBGP sessions, exercise 1](slides/3-BGP-RR-TE-05.png)

**Setup 1.** Only two iBGP sessions exist: R1–R4 and R1–R5 (R6 has no iBGP session at
all). AS2 announces prefix P; the route arrives at AS5 and AS3, and AS3 forwards it to
R1 with AS path AS3:AS5:AS2 (3 AS hops), while R4 and R5 each receive it directly with
AS path AS4:AS2 / AS5:AS2 (2 AS hops).

**Solution.** R1's external route (3 hops) is initially its only route, so it advertises
it to R4 and R5 over iBGP. R4 and R5 each already have their own external route (2 hops,
preferred over the iBGP-learned one), so they keep using their own, but now both also
know R1's external route (unused). R4 and R5 then exchange their own external routes with
each other over iBGP — each prefers its own external route over the iBGP-learned one from
the other, so both keep two known routes but use their own external one.

Back on R1: it now learns, via iBGP, the two external routes from R4 and R5 (2 AS hops
each — shorter than its own 3-hop external route). Its own external route loses the
AS-path-length comparison, so R1 switches to an iBGP-learned route. Between R4 and R5
(both now equal on AS path length), hot-potato routing picks the one with the closest
IGP next-hop: cost 2 to reach R5 vs. cost 3 to reach R4, so **R1 selects the route via
R5**. Since R1 no longer uses its own external route, it withdraws it from R4 and R5 (a
router only advertises over iBGP a route it actually uses).

**Packet forwarding**: R4 and R5 forward packets for P directly out their own external
session. R1 does a BGP lookup, finds next-hop R5, and forwards along the IGP shortest
path to R5 — which goes via R6. But **R6 has no iBGP session at all**, so it has no BGP
route to P: the packet is discarded. This is a **black hole** — a packet is forwarded
towards a router that has no route to the destination, because the network doesn't have
a full iBGP mesh.

If the link between R1 and R6 fails, R1's IGP cost to reach R5 (now 8) becomes worse than
to reach R4 (now 7), so R1 switches its BGP next-hop to R4, and packets now correctly
reach the destination via R4.

[SLIDE 3-BGP-RR-TE:6 — Exercise 2: iBGP sessions R4–R5, R5–R6 (no R1–anything, no R4–R6)]
![Slide 6 — Missing iBGP sessions, exercise 2](slides/3-BGP-RR-TE-06.png)

**Setup 2.** Same physical topology, different iBGP sessions this time: R4–R5 and
R5–R6 exist, but R1 has no iBGP session to anyone.

**Solution.** R4 and R5 exchange their external routes as before, each preferring its
own. Both send their (used) external route to R6 over the R5–R6 (and, since none exists,
not R4–R6) session — R6 only has the R5–R6 session, so it only learns from R5, plus it
has its own direct external route from AS3 (3 AS hops, longer, so not preferred once a
2-hop alternative is known). Running the decision process on R6: routes via R4 and R5
(both learned over iBGP from R5... only R5's session exists, so R6 actually only
receives R5's route over iBGP) — R6 ends up preferring the route via R5 (closest
next-hop, cost 1) over its own longer external route via AS3.

R1 has no iBGP session, so it only ever uses its own external route (3 AS hops) — it
never learns anything from the rest of the network, and never advertises anything either.

**Packet forwarding**: R1 exits directly via AS3. R6 forwards via R5 (IGP shortest
path). R5 and R4 exit directly via their own external sessions. If the R1–R6 physical
link fails, the R1–R6 **iBGP session isn't affected** (it doesn't exist in this setup to
begin with) — actually what matters is that R1 was never depending on it, so nothing
changes for R1; R6 keeps using R5 as before, unaffected by that link failure since IGP
reroutes around it.

[SLIDE 3-BGP-RR-TE:7 — Exercise 3: one more router, sparse iBGP mesh — deflection]
![Slide 7 — Missing iBGP sessions, exercise 3](slides/3-BGP-RR-TE-07.png)

**Setup 3.** One more router is added to the topology, again with a sparse/incomplete
iBGP mesh (not a full mesh between all routers).

**Solution — this is where a new, important failure mode shows up: deflection.**
Consider a case where R1's best BGP route, once converged, points to next-hop R4 (learned
over iBGP), but the *IGP shortest path* from R1 to R4 physically transits through R3, then
R6, then R5. When the packet reaches an intermediate router (say R3) that itself only
knows a *different* best BGP route (say, via R5, because R3 never learned R1's route —
recall a router never re-advertises over iBGP a route it learned over iBGP), that
intermediate router forwards the packet according to *its own* BGP table, not R1's. The
packet ends up taking a different — and possibly worse — path than the one R1 "intended,"
or in the worst case, arrives at a router (like R6 in this example) whose only known route
sends the packet back out an eBGP session to a different, suboptimal AS path. This
mismatch between "the path the originating router computed" and "the path the packet
actually follows, because intermediate routers apply their own independently-computed
BGP decision" is called a **deflection**.

If a deflection sends the packet back the way it came, you get a **forwarding loop**: the
packet's TTL is decremented at every hop, and once it reaches zero the packet is
discarded — so even a loop still eventually resolves into a black hole, just after
wasting several hops' worth of forwarding first.

**Takeaway: without a full mesh of internal BGP sessions, you can get black holes and
deflections — this is why the full mesh matters, and why we need a way to scale it
without breaking it.**

## Scaling iBGP

[SLIDE 3-BGP-RR-TE:8 — Scaling issues with iBGP: N(N-1)/2 sessions, CPU/memory cost]

A concern with a full iBGP mesh is that for a network with N routers, you need
N·(N−1)/2 iBGP sessions, manually configured and maintained on every router. This is a
scalability problem in terms of CPU usage (processing and sending iBGP messages — with
close to 1 million routes on the IPv4 Internet today, this is a lot of messages), the
number of sessions each router has to maintain (TCP state, BGP keepalives, etc.), and
memory consumption (Adj-RIB-In, Adj-RIB-Out for every session).

[SLIDE 3-BGP-RR-TE:9 — Improving iBGP scaling: Route Reflectors vs. BGP Confederations]

There are two approaches to improve iBGP scaling. The first is **Route Reflectors**,
which we'll focus on today because it's the solution used by most service providers. The
second is **BGP confederations** — dividing a large AS into smaller sub-ASs (each with a
full iBGP mesh internally, connected to each other via eBGP) — rarely used in practice,
so we won't spend time on it.

## Route Reflectors

[SLIDE 3-BGP-RR-TE:10 — What is a Route Reflector?]

A **Route Reflector (RR)** is a router that distributes iBGP routes using two new BGP
attributes (the cluster ID and the originator ID, discussed below), which let it create
BGP sessions that don't need to follow the strict "never re-advertise an iBGP-learned
route over iBGP" rule of a plain full mesh.

[SLIDE 3-BGP-RR-TE:11 — A BGP Route Reflector has two types of iBGP neighbours]

A Route Reflector has two types of iBGP neighbours: **clients**, from whom the RR learns
routes, runs the BGP decision process, and to whom it advertises its best route over all
client sessions; and **peers** (non-client sessions), for which the same rules as
ordinary iBGP apply (never re-advertise a route learned over a non-client iBGP session).

[SLIDE 3-BGP-RR-TE:12 — How to design an iBGP hierarchy: client and non-client sessions]
![Slide 12 — Designing an iBGP hierarchy](slides/3-BGP-RR-TE-12.png)

Clients are typically connected directly to a route reflector — initially to just one,
but for redundancy we usually connect each client to **two** route reflectors, so it can
still receive BGP routes if one RR fails. Non-client sessions (between route reflectors
themselves) follow the ordinary iBGP full-mesh rules: you only advertise over a
non-client session what you learned from an eBGP session or from a client, never what
you learned from another non-client session (since non-client sessions are assumed to be
a full mesh among themselves).

[SLIDE 3-BGP-RR-TE:13 — Operation of Route Reflectors]

When a route reflector receives a new route, it runs the BGP decision process based on
*its own* position in the network topology (its own IGP costs to each next-hop). Once
the best route is determined:

- If the best route was learned over an **eBGP** session → advertise it over all iBGP
  sessions (client and non-client) — same rule as ordinary iBGP.
- If the best route was learned from an **iBGP client** → also advertise it over all
  iBGP sessions (client and non-client) — i.e., treat a client-learned route like an
  eBGP-learned one for re-advertisement purposes. This is the key relaxation that makes
  route reflection work.
- If the best route was learned from a **non-client** iBGP session → advertise it only
  to client sessions (non-clients are already in full mesh with each other, so they'll
  already get it directly).

[SLIDE 3-BGP-RR-TE:14 — Benefits of using Route Reflectors]

Two important benefits: **simplified configuration** (adding a new router just means
connecting it to the route reflectors — two commands, and it gets all the BGP routes,
instead of manually meshing it to every other router), and **reduced memory/CPU usage**
(fewer iBGP sessions per router overall, and route reflectors only announce a subset of
routes to their clients, reducing the clients' memory footprint too).

[SLIDE 3-BGP-RR-TE:15 — Caveats with Route Reflectors]

The trade-off: route reflectors **hide routes** from their clients. An RR only advertises
its single best route towards each prefix over a given iBGP session, computed from its
own position in the network — so a client could, in principle, have selected a different
best route than the one the RR gives it. This can create the black holes and deflections
seen above if the reflector topology isn't designed carefully, and it can also **increase
convergence time after a failure**: in a full mesh, a router directly knows all
alternative eBGP next-hops and can switch locally and instantly if one fails; with a
route reflector, the client only has the one route the RR chose, so after a failure the
RR has to re-run its decision process and re-advertise — potentially re-announcing a huge
number of routes with a new next-hop, which takes time. So there's a trade-off between
memory savings and convergence speed.

[SLIDE 3-BGP-RR-TE:16 — Caveat: loops from a badly configured non-client topology]
![Slide 16 — Loop risk in a badly configured non-client topology](slides/3-BGP-RR-TE-16.png)

You also have to be careful when creating non-client sessions between route reflectors:
if you create a loop in that topology, a BGP message could loop forever inside the
network, since nothing in ordinary iBGP would stop it.

[SLIDE 3-BGP-RR-TE:17 — Loop prevention: ORIGINATOR_ID and CLUSTER_LIST]

To prevent this, BGP route reflection introduces two new attributes. **ORIGINATOR_ID**:
set by the router that first learns a route over an eBGP session, identifying it as the
originator, so every router in the network can see where the route came from.
**CLUSTER_LIST**: the list of all route reflectors that have handled the route so far —
every time a route reflector receives a route, it adds its own router ID to the list, and
if its router ID is *already* in the list, that means the route has looped back to it, so
it rejects the message and stops processing it. This lets you detect (and stop) a loop
caused by a badly configured route-reflector topology.

[SLIDE 3-BGP-RR-TE:18 — Fault tolerance: redundant route reflectors]

Since a route reflector runs BGP on behalf of many client routers, its failure would have
a large impact — all its clients would stop receiving BGP routes, and a router with no
BGP routes can't forward packets. To mitigate this, deployments typically use **redundant
route reflectors deployed in pairs**, with each client router attached to at least two
different RRs.

[SLIDE 3-BGP-RR-TE:19 — Fault tolerance: clients attached to two nearby RRs]
![Slide 19 — Clients attached to two nearby route reflectors](slides/3-BGP-RR-TE-19.png)

In practice, each BGP router is usually attached to the two route reflectors that are
closest to it in the IGP topology.

## Exercise: placing route reflectors

[SLIDE 3-BGP-RR-TE:20 — Single route reflector on R3, all others as clients]
![Slide 20 — Single route reflector on R3](slides/3-BGP-RR-TE-20.png)

**Setup.** Instead of a full mesh in AS1, there is a single route reflector on R3, with
every other router (R1, R2, R4, R5, R6) as its client (client sessions only, no non-client
sessions needed since there's only one RR).

**Solution.** R6 and R5 each have their own external route (the best they know), which
they advertise to R3 as their client session. R3 runs the BGP decision process: since
both are external routes with the same AS path length, it picks the one with the closest
IGP next-hop — **R6**. A route reflector only announces its single best route to its
clients (just like a normal router would over a single session), so R3 advertises the
route via R6 to all its other clients (R1, R2, R4, R5) — it doesn't need to re-advertise
to R6 itself, since R6 already knows it.

**Packet forwarding.** R1, R2, R3 all forward via R6 — no problem. But **R4**'s only known
route is "via R6" (that's what R3 told it), so it forwards the packet along the IGP
shortest path towards R6 — which actually passes through **R5** first. When the packet
reaches R5, R5 does its own BGP lookup and finds that *its own* best (external) route
sends the packet directly out to AS4 — a different path than what R4 "intended." This is
a **deflection**: R3, by hiding R5's own external route from R4, caused R4 to compute a
suboptimal (though not broken) path.

[SLIDE 3-BGP-RR-TE:21 — Two route reflectors: R3 and R5]
![Slide 21 — Two route reflectors, R3 and R5](slides/3-BGP-RR-TE-21.png)

**Setup.** Same topology, but now there are two route reflectors, R3 and R5, connected to
each other via a non-client session; all non-RR routers are clients of *both*.

**Solution.** R6 sends its external route to both R3 and R5 (client of both). R5 has its
own external route (the best it has) and sends it to R3 (its non-client peer). On R3, the
decision process compares R6's route and R5's route — R6 wins (closest next-hop). R3
advertises R6's route to all its clients. R5 keeps using its own external route and
advertises it to all its clients. So now every non-RR router learns **both** R6's route
(via R3) and R5's route (via R5) — the two-RR setup restores more of the visibility that a
full mesh would have provided, at the cost of doubling the RR infrastructure.

[SLIDE 3-BGP-RR-TE:22 — Two route reflectors, more complex topology: deflection can still occur]
![Slide 22 — Two route reflectors, more complex topology](slides/3-BGP-RR-TE-22.png)

**Setup.** A more elaborate topology with two route reflectors (still R3 and R5, in a
non-client session with each other), and more external routes entering from R1, R4, R5,
and R6.

**Solution.** R4, R5, and R6's external routes each have a 2-hop AS path; R1's has a
3-hop AS path, so R1's own external route gets dropped as soon as it learns a shorter one
via iBGP (e.g. from R5). R5 always prefers its own external route (nothing beats it). On
R3, once it has learned the routes via R4, R5, and R6, it picks **R6** (closest
next-hop) and advertises that to its clients; R5 advertises its own route to its
clients. So R2 (a client of both R3 and R5) ends up with **two** equally-costed
candidate next-hops (R6 via R3, R5 via R5 — both cost 2), and could load-balance 50/50
between them. If a packet is sent via R5 as next-hop but the router forwarding it (say
R4) doesn't have R5's route in the way R2 expects, you get a deflection again — this
illustrates that even with two route reflectors, deflections aren't fully eliminated;
it depends on exactly which routes get hidden from which clients.

[SLIDE 3-BGP-RR-TE:23 — Where to place a single route reflector to minimize deflections?]
![Slide 23 — Where to place a single route reflector?](slides/3-BGP-RR-TE-23.png)

**Discussion.** Given a topology (the one from the two-RR exercise above), if you had to
choose a location for a *single* route reflector so as to reproduce, as closely as
possible, the paths a full mesh would give (no black holes, no deflections, shortest
paths), where would you put it?

**Discussion outcome.** There's no single perfect answer — it's a genuine trade-off, and
the exercise is meant to make you reason through the impact of RR placement on route
selection, not to reach one "correct" answer. Two candidate placements came up:

- **On R6**: R4 and R5 keep using their own external routes; R6 imposes itself as the
  BGP next-hop for everyone else. R1, R3, and R2 all leave via R6 — no black holes, no
  deflections — but this isn't necessarily the shortest IGP path for every router (e.g.
  R2's shortest path might actually have been via R4).
- **On R2**: R4, R5, R6 keep their own external routes; R2 runs the decision process and
  settles on R4 as the best next-hop, advertising that to everyone. R3 can reach R4
  cleanly (no deflection), but R1 might reach R4 either via R3→R2→R4 or via R6→R5→R4 —
  and if it takes the second path, there's a deflection, since R6 and R5 have their own
  (different) preferred exits that don't agree with "go via R4."

The point of the exercise isn't to memorize a single best placement, but to understand
that the position of a route reflector in the topology directly determines which paths
get hidden from which routers, and that placing route reflectors well (or using more than
one, positioned carefully) is a real network-design trade-off. In practice, real networks
use a **hierarchy of route reflectors** — a topic picked up again next week — and
tomorrow's lab session with Anthony covers configuring OSPF/ISIS.
