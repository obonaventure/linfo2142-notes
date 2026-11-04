# Lesson 06 — VPN Route Targets, Route Distinguishers, and Packet Forwarding

Continuation of the VPN lesson, covering slides 31–45 of `7-SR-VPN.pptx`: using
route targets to realize full-mesh and hub-and-spoke (and more complex)
VPN topologies, how packets are actually forwarded using two levels of
segment-routing labels, and the trade-offs of sharing vs. differentiating
route distinguishers across PE routers. The move to layer-2 VPNs was
announced for the following week and is not covered here.

## Route targets: worked example

[SLIDE 7-SR-VPN:31 — Route targets: which CEs can exchange packets?]

![Route-target import/export configuration example](slides/7-SR-VPN-31.png)

Recap of the route-target mechanism with a concrete 5-site example: PE1
announces p1 with route target 7, and PE4 imports route target 7 — so only
PE4's VRF receives p1, meaning CE1 can exchange packets with CE4 but not
with CE2/CE3. Symmetrically, PE4 announces p4 with route target 8, imported
only by PE1. Meanwhile PE2 and PE3 both announce and import route target 9,
so CE2 and CE3 can reach each other. Even though all PE routers receive all
BGP-advertised VPN routes via iBGP (typically via a route reflector), each
PE only *imports* into its VRF the routes whose route target matches one it
cares about — that's what gives the isolation between VPNs, without needing
to filter at the BGP distribution level itself.

[SLIDE 7-SR-VPN:32 — Full-mesh connectivity in VPN]

![Full-mesh VPN connectivity](slides/7-SR-VPN-32.png)

To realize full-mesh connectivity for a VPN (every CE site able to reach
every other CE site of the same VPN), the simplest approach is to use a
**single route target for the entire VPN**: every attached PE announces and
imports that same value. Adding a new site then only requires configuring
the one new PE attached to it, with the existing route target — no change
needed anywhere else, which is exactly the scalability goal from the
previous lesson.

[SLIDE 7-SR-VPN:33 — Hub-and-spoke connectivity in VPN]

![Hub-and-spoke VPN connectivity](slides/7-SR-VPN-33.png)

For hub-and-spoke connectivity (e.g. a headquarters with branch offices,
where branches must reach the hub but never reach each other directly), a
single shared route target doesn't work — it would require manually adding
each new spoke's route target to a growing list configured on the hub,
which doesn't scale. The solution uses **two route targets**: the hub
announces one value (imported by all the spokes), and all the spokes
announce a second, shared value (imported only by the hub). Adding a new
spoke then only requires configuring that spoke's own PE, reusing the
existing pair of route target values — the hub's configuration never
changes.

## Forwarding packets: two levels of labels

[SLIDE 7-SR-VPN:34 — How to efficiently forward packets?]

The CE routers keep sending ordinary, unmodified IP packets — simplicity
for the customer is preserved. On the PE routers, several routing tables
coexist: one VRF per attached VPN, plus one routing table for the ISP's own
backbone. The PE routers encapsulate VPN packets so that the plain P
routers never see any VPN-specific information. MPLS/segment routing is the
common encapsulation choice, though GRE, L2TP or IPsec tunnels work too.

[SLIDE 7-SR-VPN:35 — VPN with Segment Routing: principle]

With segment routing, the PE router pushes **two** labels onto the packet —
the same two-level trick already used to build BGP-free backbones:

- An **outer label**, a node segment pointing at the destination (egress)
  PE router, learned from the IGP. It can be replaced by a longer list of
  segments if traffic engineering or policy requires a specific path.
- An **inner label**, telling the remote PE which VRF to use when
  forwarding the packet once it arrives. This is learned via **iBGP**,
  using the multiprotocol BGP VPN extensions discussed in the previous
  lesson.

[SLIDE 7-SR-VPN:36 — Packet flow in VPN-A]

![Packet flow in VPN-A with two SR labels](slides/7-SR-VPN-36.png)

Worked example: a packet from VPN-A, destined to 11.0.0.1 (reachable via
CEA2, behind PE5), arrives on PE1. A BGP lookup in the blue VRF says the
next hop is PE5, with inner label 1234 identifying the blue VRF on PE5. PE1
pushes two labels: the outer one (e.g. 9005, an SR node segment reaching
PE5 through the backbone) and the inner one (1234). Backbone P routers only
ever look at the outer label — they have no idea a VPN packet is inside.
When the packet reaches PE5, it reads the now-exposed inner label 1234,
recognizes it as the identifier for the blue VRF, and forwards accordingly.

[SLIDE 7-SR-VPN:37 — Packet flow in VPN-A with penultimate hop pop]

![Packet flow with penultimate hop popping](slides/7-SR-VPN-37.png)

With penultimate hop popping (seen in the SR+MPLS lesson), the second-to-
last router on the path to PE5 pops the outer label before forwarding, so
PE5 only has to deal with the inner VRF label directly — slightly faster,
since PE5 skips one pop operation.

## Route distinguishers, route reflectors, and path visibility

[SLIDE 7-SR-VPN:38 — Which paths are used? (same route distinguisher)]

![Same route distinguisher, single route target, full mesh](slides/7-SR-VPN-38.png)

With a route reflector, a single shared route target (full mesh), and the
**same route distinguisher used on every PE router**, the route reflector
sees routes to the same prefix from different PEs as routes to the *same*
BGP destination (since the route distinguisher is identical, BGP can
meaningfully compare them). It therefore runs the normal BGP decision
process and picks a single best path, hiding the alternative(s) from every
other PE. For example, if prefix p1 is reachable via both PE1 and PE2, the
route reflector picks whichever has the closest IGP metric (say PE1) and
advertises *only* that path to PE3 and PE4 — they never learn that PE2 was
also an option. Because segment routing is used for forwarding, this
causes no deflection even when a chosen path happens to physically transit
through the router that wasn't selected (e.g. a packet routed via PE1 that
IGP-wise transits PE2): the transit router never does a BGP lookup, it just
forwards on the label.

[SLIDE 7-SR-VPN:39 — Which paths are used? (different route distinguishers)]

![Different route distinguishers per PE, single route target](slides/7-SR-VPN-39.png)

If instead **each PE uses its own distinct route distinguisher**, then the
same prefix announced by two different PEs is seen by BGP as two genuinely
*different* VPN-IPv4 routes (since the route distinguisher is part of the
opaque bit string BGP compares). The route reflector can't meaningfully
pick a "best" one between them — both are distributed to every other PE.
Each receiving PE then imports both into its VRF, strips the route
distinguisher, and *locally* runs its own BGP decision process to pick the
best path for its own purposes. The result: more PE routers see more
candidate paths, at the cost of distributing (and storing) more BGP state.

This is a genuine trade-off: using the same route distinguisher everywhere
lets the route reflector reduce the number of distributed routes (saving
memory on PE routers), at the cost of hiding alternate paths from everyone
except the route reflector itself. Using different route distinguishers
per PE distributes every path everywhere, costing more memory but giving
every PE full visibility and faster local failover.

## Configuring more complex topologies

[SLIDE 7-SR-VPN:40 — How to configure hub-and-spoke?]

![Hub-and-spoke configuration exercise](slides/7-SR-VPN-40.png)

Revisiting hub-and-spoke concretely: the hub's PE needs one VRF; each spoke
PE needs one VRF. Route targets: two values, one announced by the hub and
imported by all spokes, one announced by all spokes and imported by the
hub. The route distinguisher can be chosen freely — shared (letting the
route reflector decide and reducing distributed routes) or distinct per PE
(maximizing path visibility), depending on how much memory headroom the
operator has and how many routes the customer is expected to advertise
(e.g. a small customer with a handful of prefixes vs. a customer that is
itself another ISP advertising a million routes).

[SLIDE 7-SR-VPN:41 — Beyond hub and spoke]

![Asymmetric VPN connectivity requirements](slides/7-SR-VPN-41.png)

More elaborate connectivity policies can be built purely with route
targets, without touching the VRF or route-distinguisher mechanism for
isolation purposes:

- To let site 1 reach only p3 and p5 via PE1: use a route target specific
  to p3/p5 that is imported on PE1 but deliberately *not* imported on PE2
  — without that import, those routes can never be learned via PE2.
- To let site 1 reach p2 and p4 via any PE: use a separate route target for
  p2/p4, imported on both PE1 and PE2.
- To make sites 3 and 5 use site 1 as a hub, and let sites 2 and 4 reach 3
  and 5 but never reach site 1 directly: again, just a matter of which
  route target is imported where — site 1's route target is simply not
  imported on PE2/PE3, so it can never be reached from there.

Route targets and VRFs alone can express asymmetric, policy-driven
connectivity considerably richer than plain full-mesh or hub-and-spoke.

[SLIDE 7-SR-VPN:42 — Can all PEs learn one path to p3 and two paths to p4?]

![Mixed single-path / multi-path route-distinguisher exercise](slides/7-SR-VPN-42.png)

Combining the two distinguisher strategies on the same VRF is possible: use
the **same** route distinguisher for p3 on PE3/PE4 (so the route reflector
picks a single best path and every PE learns only one path to p3), while
using **different** route distinguishers for p4 on the same routers (so
every PE learns both paths to p4). The route distinguisher choice can be
made independently per prefix/session, not just globally per VPN.

## Failures, backups, and load balancing

[SLIDE 7-SR-VPN:43 — What happens when links fail?]

![Link-failure scenario with route reflector](slides/7-SR-VPN-43.png)

With the **same** route distinguisher (route-reflector picks one best
path): if the link behind the chosen path fails, the owning PE sends a BGP
withdrawal to the route reflector, which must then re-run its decision
process and advertise the new best path — introducing extra convergence
delay (one BGP round-trip through the reflector) before everyone else
learns the alternative.

With **different** route distinguishers (every PE already holds all
paths): the alternate path is already present on every PE before the
failure happens. On receiving the withdrawal, affected PEs can switch to
the already-known alternate path immediately — faster convergence, at the
cost of carrying more routes (more memory) all the time.

[SLIDE 7-SR-VPN:44 — How to create backup links?]

To make one link strictly a backup for another (only used if the primary
fails), ordinary BGP path-selection tools apply exactly as they do outside
VPNs: use **MED** to mark a link as less preferred, or — the more
classical choice — **local preference**, advertising the backup path with
a lower local-pref than the primary. Using the same route distinguisher is
a necessary precondition for this kind of comparison to even happen (with
different route distinguishers, the two paths are seen as unrelated
prefixes and can't be compared or preferred against each other at all).

[SLIDE 7-SR-VPN:45 — Can we load balance the traffic?]

To load-balance traffic for a site across multiple incoming links/PEs
instead, the opposite choice is needed: use **different** route
distinguishers, so that every PE sees (and can use) every available path
simultaneously, rather than having one path hidden as a pure backup.

---

This concludes the layer-3 (IP-forwarding) VPN material — the same
mechanism works equivalently for IPv4 and IPv6. The next lesson moves to
layer-2 VPNs, i.e. providing Ethernet-switch-like connectivity instead of
plain IP forwarding.
