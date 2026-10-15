# Lesson 04 — BGP and Segment Routing: BGP-free ISP networks

Covers slides 1–15 of `6-SR-BGP.pptx` — how BGP and segment routing can
cooperate to build "BGP-free" ISP networks. The rest of the deck (BGP in
datacenters) was not reached in this session and is deferred to a future
lesson.

[SLIDE 6-SR-BGP:1 — title]
[SLIDE 6-SR-BGP:2 — Agenda: BGP-free ISP networks, BGP in datacenters]

The goal is to see how BGP and segment routing can cooperate, in particular
to achieve **BGP-free ISP networks** — networks that reduce the use of the
(large) BGP forwarding table inside the ISP. BGP in datacenters is left for a
future course, since it's less relevant to the project.

[SLIDE 6-SR-BGP:3 — What is a BGP-free network?]

![What is a BGP-free network?](slides/6-SR-BGP-03.png)

Until now, running BGP meant running it on every router, using either an
iBGP full mesh or route reflectors — every packet is forwarded by looking up
the (huge, ~1 million entries in IPv4) BGP routing table on every router
along the path. For a network with only a few tens of routers, this is not
the most efficient approach: forwarding tables could be much smaller and
faster.

There are two possible variants of a BGP-free network:

1. The BGP table is consulted only at the **ingress and egress** of the
   network: one BGP lookup on entry, the packet is then forwarded (without
   any BGP lookup) to the BGP next hop, and one more BGP lookup on exit
   before leaving to the next AS.
2. The BGP table is consulted only on the **ingress** router: a single BGP
   lookup decides both which router and which link the packet will leave
   on, and the whole path across the network is encoded so that no further
   BGP lookup is needed.

MPLS forwarding is more efficient than IP forwarding for this purpose: MPLS
needs only a single memory lookup (the next router is already known),
whereas IP needs a full BGP routing table longest-match lookup, which is
more costly.

Realizing the "one lookup per AS" variant requires knowing not just the BGP
next hop, but also *which link* that next-hop router will use to leave the
AS — this needs an extra trick, discussed on the following slides.

[SLIDE 6-SR-BGP:4 — Benefits and drawbacks]

Benefits of a BGP-free network: core routers don't need to maintain full BGP
routing/forwarding tables, so they use less memory; fewer BGP lookups are
performed overall. Also, recall the **deflection** problems seen earlier with
incomplete iBGP meshes / limited route-reflector visibility — those come
from running the BGP decision process independently on multiple routers
along the path. If a packet only ever goes through a single BGP lookup per
AS, deflections become impossible inside that AS.

[SLIDE 6-SR-BGP:5 — First approach: distribute node segments + nexthop-self]

**First approach.** Use link-state routing to distribute a node segment
(prefix SID) towards the loopback address of every router, and enable
**BGP next-hop-self** on all BGP routers. Recall that next-hop-self means
the router that receives an external BGP route rewrites the BGP next hop to
be itself (its own loopback address), rather than propagating the external
peer's IP address — this avoids having to distribute a large number of
external BGP next-hop addresses inside the AS.

[SLIDE 6-SR-BGP:6 — Realizing the "blue path" with SR]

![Realizing the blue path with SR](slides/6-SR-BGP-06.png)

With next-hop-self and a node SID per router, the blue path is
realized directly: say R3 receives a route from AS1 for prefix P and
announces itself as the BGP next hop. R1 picks the path via R3 as best.
Segment routing has already set up a path to reach R3's SID (16003)
everywhere in the network via the shortest IGP path, with penultimate hop
popping. So when R1 receives a packet towards P, it simply pushes label
16003; the packet follows the MPLS path to R3, arrives as a plain IP packet
(thanks to PHP), and only then does R3 perform the (single) BGP lookup and
forward it onward. The same works for any other border router in the AS.

[SLIDE 6-SR-BGP:7 — Worked example with a route reflector]

![Worked example with a route reflector](slides/6-SR-BGP-07.png)

Worked example: R9 is the route reflector for the AS, with external BGP
sessions on R3 and R7 (an iBGP full mesh towards R9, not individually
shown). R3 and R7 each announce their learned path for prefix P to R9; R9
compares them and prefers the path via R7 (closer next hop), then reflects
*only* that one path to every other router (R1, R8, etc.) — so all of them
only know the path via R7, regardless of what R3 might have offered. Since
BGP gives a single path, segment routing is used to realize it: from R1 or
R8, the shortest IGP path to R7's SID (16007) is computed, and the packet is
simply pushed with label 16007. The packet is forwarded purely at the MPLS
level — no BGP lookup — all the way until it reaches R7 (the only router
that needs to do penultimate hop pop and then the actual BGP lookup). Only
two BGP lookups occur end-to-end (ingress and R7), and only packets destined
directly to/from R3 ever use the link to R3.

[SLIDE 6-SR-BGP:8 — Second approach: node segments per BGP next hop]

**Second approach.** Still distribute a node segment to every router's
loopback via link-state routing, but this time *disable* next-hop-self on
BGP routers, and instead distribute a node segment for every external BGP
next-hop address directly in the IGP.

[SLIDE 6-SR-BGP:9 — What changes]

![What changes when SR is enabled](slides/6-SR-BGP-09.png)

This gives a path directly to the real external next hop (e.g. label 17009
for Rx) available throughout the network — any router can realize a path
straight to Rx. The drawback shows up at scale: large ISPs (think Google-size
networks) can have tens of thousands of BGP peers, and each one would need
its own node SID advertised in ISIS/OSPF and installed in every FIB — far
too much state to distribute via the IGP.

[SLIDE 6-SR-BGP:10 — Evaluation]

The benefit of this second approach is a direct path to the real next hop;
the question is whether the same can be achieved without consuming so many
labels and so much IGP state.

[SLIDE 6-SR-BGP:11 — Improved second approach: BGP + MPLS labels]

**Improved approach.** Keep next-hop-self enabled (so external next hops are
hidden and no per-peer node SID is needed), but extend BGP itself to
associate an MPLS label with each advertised prefix (there is an RFC
specifying this extension to the BGP UPDATE message — the exact syntax isn't
important, what matters is that a label now travels along with the prefix
and its other attributes).

[SLIDE 6-SR-BGP:12 — Worked example with two upstream ASes]

![Worked example with two upstream ASes](slides/6-SR-BGP-12.png)

Example: R4 is connected to two external ASes, learning prefix p1 via AS1
and p2 via AS2. R4 does next-hop-self and re-advertises both prefixes
internally, additionally assigning one *local* MPLS label per egress
interface — e.g. 9001 for traffic to Rx, 9002 for traffic to Rz (one label
per interface, so this scales well). These labels are attached to the
corresponding iBGP announcements. So R1, wanting to reach p1, learns "next
hop R4, label 9001" from BGP, and separately knows (from segment routing)
that label 16004 reaches R4 along the shortest IGP path with PHP. R1 then
pushes **two** labels: first 9001 (the BGP-assigned label, telling R4 where
to send it next), then 16004 on top (to get the packet to R4 at all).
Intermediate routers only look at the top label (16004) to forward the
packet; when it reaches R4, PHP has already removed 16004, so R4 directly
sees label 9001, pops it, and forwards the plain packet to Rx without any
further BGP lookup. This uses two labels, but is far more scalable than
assigning a node SID per external next hop, since large ISPs can have tens
of thousands of BGP peers. Crucially, only one BGP lookup per AS is
performed (at ingress), so there is no possibility of BGP deflection.

[SLIDE 6-SR-BGP:13 — Revisiting the missing-iBGP-session deflection example]

![Revisiting the missing-iBGP-session deflection example](slides/6-SR-BGP-13.png)

[SLIDE 6-SR-BGP:14 — Revisiting the iBGP forwarding-loop example]

![Revisiting the iBGP forwarding-loop example](slides/6-SR-BGP-14.png)

These two slides revisit earlier examples (from the iBGP/route-reflector
lesson) where incomplete iBGP visibility caused a **deflection** (the packet
bounces back out to a neighbouring AS because a transit router doesn't have
the same BGP next hop selected) and a **forwarding loop** (two routers each
think the shortest way to the correct BGP next hop is via the other one).
In both cases, the fix is the same: once segment routing is used to push an
MPLS label that encodes the real intended path to the BGP next hop,
intermediate routers (e.g. R3, R6, R5 in the deflection example; R5, R6 in
the loop example) never perform their own BGP lookup — they just forward on
the label — so neither a deflection nor a loop can occur, regardless of
whether their BGP routing tables happen to be synchronized.
