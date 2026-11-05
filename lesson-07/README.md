# Lesson 07 — IPv6 Segment Routing (SRv6)

Covers the full `8-SRv6.pptx` deck (slides 1–63, minus a handful of hidden
slides): replacing MPLS with IPv6 segment routing, SRv6 network programming,
micro-SID compression, and realizing VPNs with SRv6. The lesson closes with
a short real-world anecdote and a pointer to next week's topic (link
failures).

[SLIDE 8-SRv6:1 — title]
[SLIDE 8-SRv6:2 — Agenda: replacing MPLS with IPv6 Segment Routing]

IPv6 is growing and is quite flexible — can we replace MPLS with segment
routing realized directly in IPv6? We'll first look at that, then at how to
do VPNs with IPv6 segment routing.

## From IPv6 headers to the Type 0 routing header

[SLIDE 8-SRv6:3 — The IPv6 packet format]
[SLIDE 8-SRv6:4 — Sample packets: TCP/UDP]

A quick recap of the IPv6 header: version (6), traffic class (for quality
of service, using the CE/ECT bits for ECN), flow label (identifies a flow,
usable by routers for load balancing over equal-cost multipaths), payload
length, next header (identifies the type of the following header — UDP,
TCP, or an IPv6 extension header), and hop limit (for loop detection,
decremented at every hop).

[SLIDE 8-SRv6:5 — Extension headers]

IPv6 extension headers include hop-by-hop options (processed by every
device on the path), a routing header, a fragment header, destination
options, and authentication/encapsulating security payload headers (used
for IPsec). New header types can be defined — this is exactly how segment
routing is realized in IPv6.

[SLIDE 8-SRv6:6 — Type 0 routing header]

The original IPv6 specification defined a **Type 0 routing header**: a base
header plus a list of IP addresses, described in the RFC as "a means for a
source to list one or more intermediate nodes to be visited on the way to a
packet's destination." The header carries a `segments left` field, a
pointer into that address list.

[SLIDE 8-SRv6:7 — Worked example]

![Type 0 routing header worked example](slides/8-SRv6-07.png)

Worked example: to send a packet via a red router then a black router to a
final (blue) destination, the source puts the **next** router to visit
(red) as the packet's destination address, and lists the remaining hops
(black, then the final blue destination) in the extension header. When the
red router receives the packet (it recognizes itself as the destination),
it decrements `segments left`, moves the next address (black) into the
destination address field, and does a normal FIB lookup to forward it.
Intermediate routers that don't understand the extension header at all
(e.g. a plain router between red and black) can still forward the packet
correctly — they only ever look at the current destination address. When
black receives the packet (again recognizing itself as destination), it
repeats the process, moving the final (blue) address into the destination
field, and the packet reaches its true destination.

Because only the destination address field changes at each hop — the
address *list* itself is never rewritten or extended in transit — this
doesn't change the packet's size anywhere in the network, so there's no
risk of exceeding a link's MTU partway through.

[SLIDE 8-SRv6:8 — Non-shortest path]

![Forcing a non-shortest path with the Type 0 routing header](slides/8-SRv6-08.png)

The same mechanism lets a source force a non-shortest path: instead of
letting the network pick the default route to the final destination, list
an intermediate router to visit first, and the packet will be redirected
there before continuing — conceptually very close to segment routing
already.

## Why Type 0 was deprecated

[SLIDE 8-SRv6:9 — Issues]

The IPv6 specification was ambiguous about exactly how to process Type 0
routing headers — it refers to "a node" without being precise about
whether a router or a host (or both) should apply the mechanism.

[SLIDE 8-SRv6:10 — Problem 1: bypassing firewalls]

![Firewall-bypass problem with the Type 0 routing header](slides/8-SRv6-10.png)

First problem: a firewall that filters based on destination address alone
(blocking access to a private server, allowing access to a public one) can
be bypassed. An attacker sends a packet whose destination address is the
*allowed* public server, but whose routing header says "once you receive
this, change the destination to the private server and forward it on" — if
the firewall doesn't itself inspect routing headers, the private server
becomes reachable from the outside, defeating the firewall's purpose.

[SLIDE 8-SRv6:11 — Problem 2: forwarding loops]

![Loop-attack problem with the Type 0 routing header](slides/8-SRv6-11.png)

A more serious problem: an attacker can construct a routing header that
makes a packet bounce back and forth between two routers (each decrementing
`segments left` and handing the packet back to the other) many times before
it's finally delivered — a single packet can be made to traverse the same
link repeatedly, saturating it. Defending against this would require every
router to inspect the routing header of every incoming packet, even at
several hundred gigabits per second — not practical.

[SLIDE 8-SRv6:12 — Type 0 IPv6 routing header is deprecated]

For these reasons, the Type 0 routing header was formally deprecated about
19 years ago (should be removed from all IPv6 stacks). But the underlying
idea — using IPv6 and an extension header listing intermediate addresses —
is still attractive given IPv6's address space and flexibility, which is
what motivates a properly-designed replacement.

[SLIDE 8-SRv6:13 — Segment Routing with IPv6]

## The IPv6 Segment Routing Header (SRH)

[SLIDE 8-SRv6:19 — IPv6 SR header]

The **SRv6 header** looks structurally similar to the Type 0 header
(next header, header length, `segments left`), but with routing type 4
instead of 0, and an added "last entry" index (needed to distinguish the
end of the segment list from an optional TLV field that Type 0 never had).

[SLIDE 8-SRv6:20 — The three types of SR nodes]

Three node roles: a **source node** (a host that creates an IPv6 packet
with an SRH, or an ingress router that encapsulates a received packet in a
new outer IPv6 header carrying an SRH — encapsulation turns out to matter a
lot in SRv6); a **transit node** (forwards purely by destination address,
doesn't need to understand the SRH at all); and an **SR segment endpoint
node** (a node that receives a packet whose destination address is one of
its own locally-configured addresses).

[SLIDE 8-SRv6:21 — Packet processing on the source node]

On the source: the destination address is set to the *first* segment in
the list; the segment list is populated in reverse order (the first element
is the *ultimate* segment, the second is the *penultimate* segment, and so
on); `segments left` and the "last entry" field are both set to n-1 for an
n-element policy.

[SLIDE 8-SRv6:22 — Optimization: the reduced SRH]

Since the first segment is already duplicated as the packet's destination
address, it doesn't need to also appear in the segment list — this is the
**reduced SRH**, saving 128 bits per packet.

[SLIDE 8-SRv6:23 — Packet processing on a transit node]

A transit node does regular IPv6 forwarding (longest-match on the
destination address) and simply decrements the hop limit — it never looks
at the SRH.

[SLIDE 8-SRv6:24 — Packet processing on an endpoint node]

An endpoint node checks `segments left`: if zero, it processes the next
header (it's truly the final destination); otherwise it decrements
`segments left`, copies the appropriate segment into the destination
address, decrements the hop limit, and forwards — exactly the same idea as
the Type 0 header.

[SLIDE 8-SRv6:25 — SRv6 example]

![Basic SRv6 forwarding example (A to B via R4, R3, R2)](slides/8-SRv6-25.png)

Worked example: a path from A to B via R4, R3, R2. The packet is sent with
`segments left = 2`, and each endpoint router (R3, then R2) decrements
`segments left` and swaps in the next address, until it finally reaches B.

[SLIDE 8-SRv6:26 — SRv6 example with reduced SRH]

![SRv6 forwarding example with the reduced SRH](slides/8-SRv6-26.png)

With the reduced SRH, the first hop after the source (R3 in this example)
isn't listed explicitly in the segment list at all, since it's already the
destination address — shorter header, same behavior.

## Preventing the Type 0-style abuses

[SLIDE 8-SRv6:27 — Preventing the problems of Type 0]

Two approaches are used to prevent the same loop/firewall-bypass abuses
with SRv6:

[SLIDE 8-SRv6:28 — Trusting servers and routers: filtering]

**First approach** — only trust specific devices (routers, and designated
servers) to originate packets carrying an SRH at all: SIDs are allocated
from an IPv6 prefix owned by the operator, and packet filters at the
network's edges drop any SRv6 packet from an untrusted source.

[SLIDE 8-SRv6:29 — Trusting servers: HMAC]
[SLIDE 8-SRv6:30 — HMAC performance impact]

**Second approach** — an HMAC TLV: a server shares a secret with the
network and computes an HMAC over the packet's source address and SRH
contents, which the first-hop router verifies. This was implemented (by
David Lebrun, in his PhD thesis here at UCLouvain) and measured on a 10
Gbps host: plain SRv6 encapsulation reached about 1 Gbps, but adding the
HMAC check dropped throughput to roughly 250–300 Mbps — a 3-4x performance
penalty. Despite being standardized and implemented in the Linux kernel,
this cost is high enough that essentially nobody actually deploys it in
practice.

## Binding segments

[SLIDE 8-SRv6:32 — The binding segment]
[SLIDE 8-SRv6:33 — Benefits of the binding segment]

What is actually used instead is the **binding segment**: an opaque SID
that encodes a *policy* (e.g. "use the low-delay path," "avoid satellite
links," "use a protected path") rather than a literal address list. The
customer only ever sees this one opaque SID; the ingress router translates
it into the real SRH internally. Rather than *replacing* the SID with the
real SRH (costly — routers aren't efficient at rewriting packet contents,
and it would expose internal topology to the customer), the ingress router
instead **encapsulates** the original packet inside a new outer packet
carrying the real SRH — routers are very good at encapsulation, and the
operator never has to disclose its topology or get customer cooperation to
change the underlying path later.

## SRv6 network programming

[SLIDE 8-SRv6:35 — SRv6 network programming: principles]

Unlike MPLS's 20-bit labels (giving about 1 million distinct values), IPv6
addresses give 128 bits per SID — enough to encode a full **locator** (which
router processes the packet), a **function** (which behavior to run on that
router), and optional **arguments** to that function, all within one
address. This is **SRv6 network programming**.

[SLIDE 8-SRv6:36 — End: equivalent to the prefix SID]

The **End** function is the SRv6 equivalent of MPLS's prefix SID — just a
way to reach a specific router.

[SLIDE 8-SRv6:37 — End.X: equivalent to the adjacency SID]

**End.X** is the equivalent of the adjacency SID, generalized to a *set* of
outgoing interfaces rather than just one.

[SLIDE 8-SRv6:38 — H.Encaps]
[SLIDE 8-SRv6:39 — H.Encaps example]

![H.Encaps: imposing a path via encapsulation](slides/8-SRv6-39.png)

**H.Encaps**: a node encapsulates a received packet in a new outer SRv6
packet to impose a specific path. Worked example: to force a path to B via
R3 then R2, R4 wraps the original A→B packet in a new outer packet
(source R4, carrying an SRH listing R3 then R2); the policy is invisible to
the customer, since only the encapsulated inner packet is ever exposed
again after decapsulation at the egress.

[SLIDE 8-SRv6:40 — H.Encaps.Red example]

![H.Encaps.Red: reduced-header variant](slides/8-SRv6-40.png)

A reduced-SRH variant (`H.Encaps.Red`) works the same way with a shorter
header, by not listing the first hop explicitly.

[SLIDE 8-SRv6:41 — End.B6.Encaps]
[SLIDE 8-SRv6:42 — End.B6.Encaps example]
[SLIDE 8-SRv6:43 — End.B6.Encaps: matching a customer-sent SID]

![End.B6.Encaps: realizing a binding segment via match + encapsulate](slides/8-SRv6-43.png)

**End.B6.Encaps** realizes the binding segment concept directly: the
router matches on a SID the *customer* sent (e.g. "123"), and in response
imposes its own chosen encapsulation/path — the customer only ever has to
know the single opaque SID, never the real path.

[SLIDE 8-SRv6:44 — End.B6.Encaps.Red]
[SLIDE 8-SRv6:45 — End.B6.Encaps.Red example]

![End.B6.Encaps.Red: reduced-header variant](slides/8-SRv6-45.png)

A reduced variant again saves header space by keeping only the first
segment in the destination address field rather than duplicating it in the
SRH.

[SLIDE 8-SRv6:46 — Other SRv6 network programming functions]

Other defined functions: **End.T** (lookup in a specific FIB), **End.DT**
(decapsulate, then lookup in a specific FIB), **End.DX** (decapsulate and
cross-connect to a specific outgoing interface) — these become the building
blocks for VPNs, covered later in the lesson.

## Optimizations and routing-protocol extensions

[SLIDE 8-SRv6:47 — Optimizations]
[SLIDE 8-SRv6:48 — Penultimate segment pop]
[SLIDE 8-SRv6:49 — Ultimate segment pop]
[SLIDE 8-SRv6:50 — Ultimate segment decapsulation]

As with MPLS's penultimate hop popping, it can be useful to strip the SRH
(or the whole encapsulated outer header) one hop early, reducing overhead
right before the final router or destination.

[SLIDE 8-SRv6:51 — Extensions to link-state routing]

Both OSPF and ISIS are extended to support SRv6: a router capability
indicating SRv6 support (and limits like maximum SID depth), SRv6 locator
advertisements, SRv6 End SID advertisements (endpoint behavior), and SRv6
adjacency SIDs (End.X), optionally combined with penultimate/ultimate
segment pop or ultimate segment decapsulation.

## Compressing the SRH: micro-SID (uSID)

[SLIDE 8-SRv6:52 — Reducing the SRH]

The cost of all this flexibility is that every segment costs a full 128
bits — a 3-4 segment list already adds significant overhead. Since every
SID in a given deployment is a function drawn from the *same* IPv6 block,
encoding each one doesn't actually require the full 128 bits.

[SLIDE 8-SRv6:53 — uSID: compressed IPv6 SIDs]

**uSID (micro-SID)** allocates SIDs from the `FC00::/8` unique local
address block: 32 bits define the SRv6 block, and only 16 bits identify a
specific SID within it (so up to ~64,000 distinct node SIDs). Routers
advertise a /48 combining the block and their own SID. A single IPv6
address (or SRH entry) can then pack *several* 16-bit SIDs back to back,
and routers forward by **shifting** the destination address left by 16 bits
at each hop to expose the next one, rather than needing a full 128-bit
address swap per hop.

[SLIDE 8-SRv6:54 — uSID example: IGP configuration]

Each router advertises its own /48 (e.g. `fc00:cafe:0300::/48` for R3).

[SLIDE 8-SRv6:55 — A classical SRv6 path]

![Classical (uncompressed) SRv6 path example](slides/8-SRv6-55.png)

Realizing a path 4→6→3→1 the classical way: the packet is encapsulated
with a full segment list of three 128-bit addresses, each router replacing
the destination address and decrementing `segments left` in turn.

[SLIDE 8-SRv6:56 — uSID example: the same path, compressed]

![uSID path realization via address shifting](slides/8-SRv6-56.png)

The same path with uSID: the destination address is a *single* IPv6 address
encoding `fc00:cafe:0600:0300:0100::` — three 16-bit router IDs packed
together. At each hop, longest-match forwarding (e.g. R5 matches on
`fc00:cafe:0600::/48` and sends the packet to R6) delivers the packet to
the next SID-bearing router, which then shifts the destination address left
by 16 bits to expose the next router's ID, and repeats. The effect is
identical to the classical version, but at a fraction of the per-hop
overhead — 16 bits per hop instead of 128.

[SLIDE 8-SRv6:57 — Supporting longer paths with uSID]

A /48 only has room for about 5 compressed hops; if more are needed, an
ordinary SRH entry can carry an additional IPv6 address full of further
packed uSIDs — in practice, five hops' worth is more than sufficient for
most use cases, but the mechanism isn't fundamentally limited to that.

## Realizing VPNs with SRv6

[SLIDE 8-SRv6:58 — Agenda (recap)]
[SLIDE 8-SRv6:59 — What changes with IPv6 Segment Routing?]

The same principles as for any other VPN apply: PE routers support multiple
VRFs, and BGP (via VPN-IPv4, VPN-IPv6, or EVPN address families) is used to
distribute routing information — what's new is simply a dedicated set of
SRv6 network functions to realize it.

[SLIDE 8-SRv6:60 — End.DT4/DT6 and End.DX4/DX6]

**End.DT4/DT6** decapsulate the packet and perform a lookup in a specific
VRF — realizing a layer-3 VPN with a VRF lookup on the egress router.
**End.DX4/DX6** decapsulate and forward directly to a specific outgoing
interface — a layer-3 VPN *without* needing a VRF lookup on egress.

[SLIDE 8-SRv6:61 — End.DT2U and End.DX2]

The equivalent pair for layer-2 VPNs: **End.DT2U** (decapsulate and
layer-2 cross-connect, with an egress lookup) and **End.DX2** (decapsulate
and layer-2 cross-connect, without an egress lookup).

[SLIDE 8-SRv6:62 — Conclusion]

SRv6 is a genuine alternative to the MPLS realization of segment routing,
supporting the same set of services, usable directly by both routers *and*
hosts (since it's just IPv6). Its added benefits: network programming gives
a clean abstraction for building new services, and the IPv6 address space
gives a lot of room to work with.

[SLIDE 8-SRv6:63 — References]

As a closing, real-world example: a former PhD student (from this same
research group) now responsible for model training infrastructure at OpenAI
described using IPv6 segment routing — in a purely static way, without any
IP routing protocol at all (no OSPF, ISIS, or BGP) — to interconnect a
100,000-GPU data center efficiently. It's a narrow but striking use case for
the flexibility of SRv6 at very large, purpose-built scale.
