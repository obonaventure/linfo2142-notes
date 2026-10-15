# Lesson 05 — Virtual Private Networks (VPNs) with Segment Routing

Covers slides 1–31 of `7-SR-VPN.pptx`: the VPN problem, customer-provisioned
vs. provider-provisioned VPNs, and how BGP/MPLS VPNs (RFC 4364-style) are
realized on top of segment routing. The IPv6 segment-routing-based VPN
realization (end of the agenda) was not reached in this session.

[SLIDE 7-SR-VPN:1 — title]
[SLIDE 7-SR-VPN:2 — Agenda: the VPN problem, realizing VPNs with Segment
Routing, realizing VPNs with IPv6 Segment Routing]

Virtual Private Networks are one of the services that has created the most
business value for large service providers — important both commercially
and as a way to architect a network that provides multiple services over a
single infrastructure. BGP will again play a key role here. We will first
look at the VPN problem itself, then at how to realize VPNs with segment
routing (IPv6 segment routing VPNs will be covered once IPv6 segment routing
itself has been introduced).

## The VPN problem

[SLIDE 7-SR-VPN:3 — Private networks]

![Private networks topology](slides/7-SR-VPN-03.png)

A simple way to build a private network for a company is to rent optical
fibers between its sites. The drawback is that the enterprise then needs IT
staff to manage the routers and the link provisioning — rarely a company's
core business. Two popular structures: **hub-and-spoke** (branches connect
to a central site) and **full mesh** (every pair of sites directly
connected) — full mesh only works for a handful of sites, not for twenty.

[SLIDE 7-SR-VPN:4 — Benefits and drawbacks of private networks]

Advantage: full control over the network and its performance. Drawbacks:
the number of leased lines can be high (n·(n-1)/2 for a full mesh of n
sites, meaning n-1 interfaces per router); adding a new site may require
new physical lines, which can take months to install; cost is high since
there's no statistical multiplexing and you pay for leased capacity whether
or not you use it.

[SLIDE 7-SR-VPN:5 — The VPN problem]

So instead, companies want to outsource network management to a specialized
provider. The goal: a network provider manages one network containing all
of alpha.com's sites and another containing all of beta.be's sites, while
isolating the two customers from each other and bringing statistical
multiplexing and added value.

[SLIDE 7-SR-VPN:6 — Objectives for a good VPN]

A good VPN service should: support a large number of customers (hundreds or
thousands, not just two); isolate traffic between different customers;
provide performance guarantees (discussed later, under quality of service);
and be easy to manage both for the customer (just connect a site) and for
the provider (manage only the site connections, nothing more).

### Customer-provisioned VPNs

[SLIDE 7-SR-VPN:7 — Customer-provisioned VPN]

![Customer-provisioned VPN over the Internet](slides/7-SR-VPN-07.png)

One approach: connect each site's router to the Internet, then build IP
tunnels between the customer's own routers, using IPsec or DTLS for
security. The network still has to be managed by the enterprise itself.

[SLIDE 7-SR-VPN:8 — IP tunneling types]

Several tunneling protocols exist — GRE, PPTP, L2TP, IPsec — differing in
what they can carry inside: some carry Ethernet frames, others IP packets,
depending on whether the VPN service should deliver Ethernet or IP
connectivity.

[SLIDE 7-SR-VPN:9 — GRE tunnel]

![GRE tunnel packet format](slides/7-SR-VPN-09.png)

Example: a GRE tunnel over IPv4. An IPv4 header (using protocol number 47
to indicate GRE) carries a GRE header followed by the tunneled packet. The
GRE header indicates whether the encapsulated packet is IP or Ethernet, and
optionally carries a checksum to detect corruption.

[SLIDE 7-SR-VPN:10 — Evaluation of this approach]

Advantage: flexibility — a single physical Internet access interface per
router, with cost shared by multiplexing traffic to many sites over that
link. Drawbacks: the number of tunnels can be high (again n·(n-1)/2 for a
full mesh); adding a VPN requires adding tunnels on all routers; security
depends entirely on the chosen tunneling mechanism (weak with GRE, better
with IPsec or DTLS); and the enterprise still has to manage all its own
routers.

[SLIDE 7-SR-VPN:11 — Can we use SR directly?]

Since we're working with segment routing, could the ISP simply let
enterprise customers use SR directly, exposing network visibility (or
binding segments) to them? In practice, this hasn't been adopted: most
providers are reluctant to reveal their internal MPLS labels to customers,
since knowing them could let a customer reach destinations it shouldn't.

### Provider-provisioned VPNs

[SLIDE 7-SR-VPN:12 — Provider-provisioned VPN]

The approach actually used by the industry is the **provider-provisioned
VPN**: a solution that must be as automatic as possible, especially for the
provider (who may manage hundreds of thousands of customer sites, so
per-site manual configuration is far too costly), and simple for the
customer. The target objective: adding a new site to a VPN should require
configuring only the two routers that get a new physical link between them
— the customer's router and the provider's router it connects to — and
nothing else; everything else must be auto-configured via distributed
protocols. The solution has to scale to networks the size of a large
national ISP.

[SLIDE 7-SR-VPN:13 — Agenda (recap)]

## Realizing VPNs with Segment Routing

[SLIDE 7-SR-VPN:14 — Architecture]

![VPN architecture: CE, PE and P routers](slides/7-SR-VPN-14.png)

Three router roles in the architecture:

- **P (Provider) routers** — core backbone routers, optimized for the
  highest possible forwarding throughput. For scalability, they carry
  **no VPN information whatsoever** — completely transparent to the VPN
  service.
- **CE (Customer Edge) routers** — managed by the enterprise, send and
  receive plain IP packets, and treat the provider's backbone as a black
  box. A CE router can attach to one or more PE routers.
- **PE (Provider Edge) routers** — managed by the provider, holding VPN
  configuration only for the sites directly attached to them. The PE
  routers do all the real complexity: they forward packets to their
  directly-attached sites, and pick the right exit PE router to reach any
  other site of the same VPN.

[SLIDE 7-SR-VPN:15 — How do customers view the network?]

From a customer's viewpoint, the whole backbone should look like a single
virtual router that lets any site of their own VPN reach any other site of
that same VPN — with no visibility into the provider's internal topology.

[SLIDE 7-SR-VPN:16 — Problem 1: packet forwarding]

![Packet-forwarding problem](slides/7-SR-VPN-16.png)

Say a packet needs to go from site A2 (behind PE3) to prefix p3 (attached to
CE5, behind PE2). PE3 needs to know that p3 is reachable via PE2 — this can
be distributed with an **internal BGP** session between PE3 and PE2. The
packet then has to travel from PE3 to PE2 through the backbone (via P2);
for scalability, P2 must **not** need to know about prefix p3 at all. This
is exactly what segment routing gives us: P routers just forward on SIDs,
with no visibility into what's being carried, so PE routers only need to be
reachable via SR node SIDs inside the backbone. Once the packet reaches
PE2, PE2 in turn needs to know that p3 is reachable via CE5 — learned over
an **external BGP** session between PE2 and CE5.

[SLIDE 7-SR-VPN:17 — Problem 2: RFC 1918 private addresses]

![RFC 1918 overlapping-address problem](slides/7-SR-VPN-17.png)

A complication: most enterprise networks use private address space (RFC
1918), so two different customers (e.g. the red and the green VPN) can
easily use the *same* prefix (e.g. 10.2.0.0/16) for different destinations.
It is therefore not enough to distribute prefixes alone — the solution must
also track *which VPN* a prefix belongs to, since the same IP value can mean
different things in different VPNs.

### Building the routing tables

[SLIDE 7-SR-VPN:18 — Routing tables on P routers]

P routers only need reachability to the other P and PE routers (via the
intradomain routing protocol) — nothing about VPNs or CE routers.

[SLIDE 7-SR-VPN:19 — Routing tables on CE routers]

CE routers learn their own local prefix plus the remote prefixes of other
sites in the same VPN, via an external BGP session with their attached PE
router — which also lets the PE router learn the CE's routes in return.

[SLIDE 7-SR-VPN:20 — How CE routers learn routes from other CEs]

Several options exist for distributing routes between CE and PE: static
routes, an intradomain protocol (an older approach), or — the most common in
practice — BGP; RIP is sometimes used instead of BGP for small customer
sites with few routes.

[SLIDE 7-SR-VPN:21 — Routing tables on PE routers]

PE routers are where the real complexity lives: they combine (a)
reachability to every other PE router, learned via the intradomain protocol
(OSPF/ISIS), and (b) the BGP routes learned from the locally-attached CE
sites (red or green, local or remote next hops).

[SLIDE 7-SR-VPN:22 — How do PE routers learn routes?]

From other PE/P routers: via the intradomain protocol. From CE routers:
typically via eBGP.

[SLIDE 7-SR-VPN:23 — How do PE routers exchange VPN routes?]

![Exchanging VPN routes between PE routers](slides/7-SR-VPN-23.png)

PE routers must exchange the VPN routes they've learned from their CEs with
every other PE attached to the same VPN. A full mesh of internal BGP
sessions is the simple answer, but — as already seen for BGP in general —
doesn't scale to a large number of PE routers; **route reflectors** are
used in practice instead. Crucially, the plain P routers never receive any
VPN routes at all.

[SLIDE 7-SR-VPN:24 — Worked example: routes towards p1, p2, p3]

![Worked routing-table exercise for p1, p2, p3](slides/7-SR-VPN-24.png)

Walking through a concrete topology with three VPN prefixes (p1, p2, p3)
attached respectively to different CE/PE pairs: the plain **P routers never
see any VPN prefix** at all (not p1, not p2, not p3) — purely for
scalability, since a backbone router of a large provider might otherwise
need routes for hundreds of thousands of customer prefixes. Each **PE**
router only learns the VPN prefixes of the sites *directly attached to it*;
it reaches every other PE's prefixes by first routing (via the intradomain
protocol / segment routing) to that remote PE, then relying on that PE to
know the final CE hop. The key takeaway: no PE or P router ever holds VPN
routing information for VPNs it has no site attached to.

### Isolating VPNs with VRFs and BGP extensions

[SLIDE 7-SR-VPN:25 — How to provide isolation?]

Packets from one VPN (say a bank) must never leak into a competing VPN.
This is implemented using a **VPN Routing and Forwarding table (VRF)**: each
PE router maintains multiple independent routing/forwarding tables — one
for the provider's own intradomain routing, and one *per attached VPN*. A
PE only needs a VRF for the VPNs that actually have a site attached to it.

[SLIDE 7-SR-VPN:26 — How to distribute VPN routes in iBGP?]

![Distributing VPN routes with iBGP: the problem](slides/7-SR-VPN-26.png)

The remaining question: how do we distribute VPN-A's routes and VPN-B's
routes over iBGP so that each PE only receives the routes for the VPN(s) it
actually serves — e.g. so PE4 gets only VPN-B routes, never VPN-A's?

[SLIDE 7-SR-VPN:27 — Multiprotocol BGP]

The answer relies on two BGP extensions that confusingly reuse the same
*syntax* for two different purposes:

- **Multiprotocol BGP (MP-BGP)** extends BGP to advertise address families
  other than plain IPv4 — used for IPv6, and here for **VPN-IPv4**. A
  VPN-IPv4 address is the concatenation of an 8-byte **route
  distinguisher** and an ordinary IPv4 prefix; BGP treats the whole thing
  as one opaque bit string. A route distinguisher is built as
  `AS-number:value` or `IPv4-address:value`, using identifiers the provider
  already owns uniquely — this guarantees global uniqueness, including
  across VPNs that span multiple cooperating providers.

[SLIDE 7-SR-VPN:28 — Controlling the distribution of VPN routes]

Prepending the route distinguisher solves the RFC 1918 overlap problem: two
VPNs both routing 10.0.0.0/8, but with different route distinguishers, are
seen by BGP as entirely different (opaque) prefixes. The second extension,
**route targets**, controls *distribution*: one or more route targets are
associated with each VRF, and a route tagged with route target `x` must be
sent to every PE router that has a VRF configured with that same route
target `x`. Route targets are encoded the same way as route distinguishers
(`AS-number:value` or `IPv4-address:value`) but serve a completely
different purpose — controlling propagation, not disambiguating prefixes.
A PE router can either advertise only the VPN-IPv4 routes relevant to each
peer's known route targets, or advertise everything and let peers filter
incoming routes by route target.

[SLIDE 7-SR-VPN:29 — Worked example, part 1 (Blue VPN)]

![Route-distinguisher / route-target example — Blue VPN](slides/7-SR-VPN-29.png)

Worked example: PE2 announces VPN-A's routes tagged with route target
*Blue*; these go into the Blue VRF, built both from locally-attached CE
routes and from any iBGP routes received with the Blue route target. PE5
does the same for its own Blue-tagged routes. So when CE1 (behind PE2)
advertises 10.0.0.0/8, PE2 sends an iBGP UPDATE with next hop 2.2.2.2, the
VPN-IPv4 address (route distinguisher `20:22`, prefix `10.0.0.0/8`), and
route target Blue. PE4, which has no Blue VRF, discards the update; PE5,
which does have one, imports it (stripping the route distinguisher) as
"10.0.0.0/8 via 2.2.2.2" in its Blue VRF. The same happens symmetrically for
11.0.0.0/8 announced by PE5.

[SLIDE 7-SR-VPN:30 — Worked example, part 2 (Magenta VPN)]

![Route-distinguisher / route-target example — Magenta VPN](slides/7-SR-VPN-30.png)

A second, independent VPN (Magenta) runs the same mechanism in parallel on
PE4 and PE5, using its own route distinguisher (`20:10`) and its own Magenta
route target — completely isolated from the Blue VPN's state, even though
both involve overlapping prefixes (10.0.0.0/8 appears in both, disambiguated
by the different route distinguishers).

[SLIDE 7-SR-VPN:31 — Route targets: which CEs can exchange packets?]

![Route-target import/export configuration example](slides/7-SR-VPN-31.png)

A more general example with five sites and asymmetric route-target
import/export policies (e.g. announcing p1 with RT:7 while importing RT:8)
shows how route targets can be used to build more flexible VPN topologies
than simple any-to-any full mesh — e.g. hub-and-spoke VPNs — purely through
BGP policy, without touching the underlying segment-routing forwarding
plane. The IPv6 segment-routing realization of VPNs, and further
combinations of route distinguishers and route targets, are deferred to the
next lesson.
