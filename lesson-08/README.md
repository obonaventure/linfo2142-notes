# Lesson 08 — Layer 2 VPNs (EVPN)

Covers slides 46–56 and 61 of `7-SR-VPN.pptx`: extending the layer-3 VPN
mechanism to provide an Ethernet (layer-2) service instead of plain IP
forwarding — i.e. **EVPN**. The lesson opened with an oral recap of the
layer-3 VPN architecture (CE/PE/P roles, VRFs, route targets for full-mesh
vs. hub-and-spoke, and the two-label segment-routing forwarding scheme),
already covered in lessons 05–06, so that part isn't repeated here. The
agenda slide pointing to IPv6 Segment Routing VPNs (slides 57–60) belongs to
the following SRv6 lecture, already covered in lesson-07.

## The Layer 2 VPN problem

[SLIDE 7-SR-VPN:46 — Layer 2 VPN]

![Layer 2 VPN topology](slides/7-SR-VPN-46.png)

Instead of a service that forwards IP packets, some customers want their
provider to deliver plain **Ethernet frames** — the provider doesn't care
what's inside (IPv4, IPv6, IPX, AppleTalk, anything), it only guarantees
delivery of Ethernet frames between the customer's own sites. This is
attractive for customers who want to run their own routing protocols or
otherwise keep full control over their own IP layer, without the provider
touching their addressing at all. The isolation requirement is the same as
for layer-3 VPNs: sites of one VPN should only exchange frames with other
sites of the *same* VPN — even though nothing guarantees that Ethernet (MAC)
addresses are unique across different customers' networks.

[SLIDE 7-SR-VPN:47 — How to realize a L2 VPN?]

The design reduces to building a **distributed Ethernet switch** using BGP
and segment routing: recall how a regular Ethernet switch learns MAC
addresses — on receiving a frame, it records the source MAC address against
the incoming port in its MAC address table; if the destination MAC isn't
yet known, it floods (broadcasts) the frame out every other port and
learns from the reply. The same idea has to be realized here, across PE
routers — but broadcast that's harmless on a small LAN becomes very costly
at the scale of a wide-area network carrying many customer sites, so some
optimization is needed to limit broadcast traffic between PE routers.

[SLIDE 7-SR-VPN:48 — Layer 2 VPN service model]

![Layer 2 VPN service model: the ISP network as one big Ethernet switch](slides/7-SR-VPN-48.png)

The service model: all of a customer's sites appear to be part of the same
Ethernet LAN — the whole ISP backbone behaves like one big Ethernet switch.
A frame from MAC address B to MAC address C is delivered directly to
whichever CE site C is attached to; a broadcast frame (destination
`FFFF...`, all bits set) must be replicated to every other CE site of the
same VPN except the one it came from.

## Extending BGP: EVPN

[SLIDE 7-SR-VPN:49 — Extending BGP]

This is realized by extending BGP with new route types, defined in
**RFC 7432** as **EVPN** (Ethernet VPN) — conceptually the layer-2
counterpart of the BGP/MPLS layer-3 VPN mechanism from the earlier
lessons.

- **Type 2** routes (MAC/IP advertisement) carry a route distinguisher, an
  Ethernet segment identifier, an Ethernet tag (VLAN identifier), a MAC
  address, an (optional) IP address, and an MPLS label.
- **Type 3** routes (multicast Ethernet tag route) carry a route
  distinguisher, an Ethernet tag, the originating PE router's IP address,
  and an MPLS label (used as the L2VNI, see below).

Just as in layer-3 VPNs, the **route distinguisher** is needed because
nothing guarantees MAC addresses are unique across different VPNs — two
different customers' sites could easily end up using the same MAC address
(increasingly likely today, since many devices randomize their MAC address
for privacy when joining a Wi-Fi network), so routes from different VPNs
must be kept distinguishable even if the raw addresses collide. The MPLS
label in a type-2 route plays the same role as in layer-3 BGP/MPLS VPNs:
telling the receiving PE which (MAC-address) VRF-equivalent table to use.

[SLIDE 7-SR-VPN:50 — Identifying Ethernet VPNs]

Each Ethernet VPN is identified by a unique **L2VNI** (Layer 2 Virtual
Network Identifier), configured by the operator on every port attached to
that VPN. On each PE router, the L2VNI identifies a dedicated **virtual MAC
address table** — the layer-2 equivalent of a VRF in layer-3 VPNs. Adding a
new site to the VPN is just a matter of configuring the new site's L2VNI on
its attached PE — it then automatically joins the full mesh, the same
scalability property as layer-3 VPNs.

## Distributing reachability and forwarding frames

[SLIDE 7-SR-VPN:51 — Using type 3 routes]

![EVPN type-3 route distribution](slides/7-SR-VPN-51.png)

Example: a provider assigns L2VNI 17 to the red VPN. Every PE attached to a
red site (PE1, PE2, PE3) configures its customer-facing interface as part
of VNI 17, creates a virtual MAC table for VNI 17, and advertises a type-3
route saying "I'm PE_n, I belong to VNI 17" — this is how PE routers
automatically learn which other PEs belong to the same layer-2 VPN.

[SLIDE 7-SR-VPN:52 — Broadcast frames]

![Replicating a broadcast frame to other PEs of the same L2VNI](slides/7-SR-VPN-52.png)

When a broadcast frame arrives on PE2 (from host B, VNI 17), PE2 already
knows (from the type-3 routes) which other PEs belong to VNI 17 (PE1, PE3),
and replicates the frame to each of them over segment routing — using
exactly the same two-label scheme as layer-3 VPNs: the outer/top label
reaches the destination PE (e.g. 9003 for PE3), and the inner label (17)
tells that PE which (virtual MAC) table to use. On arrival, the PE strips
both labels, recovers the plain Ethernet frame, and forwards it to the
appropriate local site(s).

[SLIDE 7-SR-VPN:53 — Type 2 routes]

![EVPN type-2 route advertisement per known MAC address](slides/7-SR-VPN-53.png)

As soon as a PE has received a frame from one of its local hosts, it
learns that host's MAC address and can advertise a **type-2** route for
it over BGP — so every other PE in the VNI eventually learns, for each
known MAC address, which PE it's reachable through, without needing to
flood that information as plain Ethernet broadcast across the backbone.

[SLIDE 7-SR-VPN:54 — Avoiding ARP/ND broadcast cost]

The same flooding problem applies to **ARP** (and the IPv6 equivalents,
neighbor discovery and router advertisements) — these protocols rely on
multicast/broadcast to resolve an IP address to a MAC address, cheap on a
local Ethernet LAN but expensive to replicate across a wide-area backbone.

[SLIDE 7-SR-VPN:55 — Type 2+ routes]

![EVPN type-2+ routes: MAC plus associated IP address](slides/7-SR-VPN-55.png)

The fix: extend the type-2 advertisement to also carry the **IP address**
associated with each learned MAC address (type 2+) — works equally for
IPv4 ARP and IPv6 neighbor discovery.

[SLIDE 7-SR-VPN:56 — Proxy ARP]

![Proxy ARP: answering locally from BGP-learned information](slides/7-SR-VPN-56.png)

With that MAC↔IP mapping already known from BGP, a PE router can
intercept an ARP request from a local host and answer it **directly**
(proxy ARP/ND) instead of broadcasting the request across the whole
backbone — dramatically cutting the amount of broadcast/multicast traffic
that needs to cross the wide-area network.

## Conclusion

[SLIDE 7-SR-VPN:61 — Conclusion]

Layer-3 VPNs let operators sell a value-added, network-layer service for
interconnecting enterprise sites (hub-and-spoke or full-mesh, realized with
segment routing, MPLS, IPsec or other encapsulations, but relying heavily
on BGP either way) — a service more lucrative than plain Internet access.
Layer-2 VPNs (EVPN) extend the same value proposition to the data-link
layer: customers who need full control over their own IP protocols get a
pure Ethernet service instead, with BGP-based optimizations (type-2/2+/3
routes, proxy ARP) specifically designed to keep broadcast traffic under
control at wide-area scale.
