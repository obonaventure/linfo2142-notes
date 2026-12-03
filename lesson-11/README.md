# Lesson 11 — Finishing IP multicast; starting traffic control

Two recordings from the same lesson, in the order they were taught:

- **Part A** — the rest of `10-Multicast.pptx` (slides 36–74): shared trees, PIM
  Sparse Mode and the rendezvous point, SSM vs. ASM, IPv6 multicast, multicast with
  Ethernet switches, and BIER. This finishes the multicast chapter entirely.
- **Part B** — the start of `9-TraffControl.pptx` (slides 1–22): metrics for network
  quality, the components of end-to-end delay, real-world propagation-delay case
  studies, and the first step of traffic control — classification.

---

## Part A — Shared trees, PIM Sparse Mode, and BIER

### From source trees to shared trees

Source trees (last lesson) give one tree per (source, group) — fine when there is a
single sender, but wasteful for applications like videoconferencing where *every*
participant both sends and receives: with N participants that's N separate trees.
**Shared trees** fix this by using one tree per *group*, shared by all sources.

The router state changes from **(S, G)** to **(\*, G)**: "for this group, regardless
of source, forward like this." But a tree needs a root, and without a fixed source
there is no natural root — so PIM Sparse Mode designates an arbitrary router as the
**rendezvous point (RP)**, and receivers build the shared tree by sending `join (*, G)`
towards it, exactly the same join mechanism as source trees, just addressed to the RP
instead of to a specific source.

[SLIDE 10-Multicast:37 — Shared Tree: create (\*,G) tree from central node]

![Receivers joining the shared tree rooted at the central node (RP)](slides/10-Multicast-37.png)

### Getting a sender's traffic onto the shared tree

Once the (\*, G) tree is built towards the RP, any sender — not just the one who
happened to trigger the tree — must be able to inject traffic onto it, and none of
the intermediate routers (which only know about the group, not about sources) should
need any extra state to make that work. The trick: the sender's first-hop router
**encapsulates** the multicast packet inside an ordinary **unicast** packet addressed
to the RP (segment routing or any other IP-in-IP encapsulation works equally well).
Every router between the sender and the RP forwards it as plain unicast, using the
unicast FIB they already have — no new (S, G)/(\*, G) state is created anywhere along
that path. Once the packet reaches the RP, it is decapsulated, matched against the
(\*, G) state, and forwarded down all branches of the shared tree exactly like any
other multicast packet.

[SLIDE 10-Multicast:42 — PIM Sparse Mode: what are the roles of the rendezvous point?]

![The rendezvous point: root of the receiver-built tree and decapsulation point for senders](slides/10-Multicast-42.png)

A consequence worth internalizing: **in multicast, joins always flow from receiver to
root** — never "I am a sender, let me register" — because the protocol has no way to
know in advance who will send. A brand-new sender starting to transmit requires **no
change at all** to the shared tree or to anyone's unicast table: it just starts
encapsulating to the RP, and the existing tree takes care of the rest.

[SLIDE 10-Multicast:51 — Internet Group Management Protocol / Multicast Listener
Discovery]

![IGMP/MLD: how receivers tell their first-hop router which groups they want](slides/10-Multicast-51.png)

The protocol a receiver's own host uses to signal interest to its first-hop router is
**IGMP** (IPv4) or **MLD** (IPv6) — conceptually simple: send a message on joining a
group, send another on leaving. Early IGMP versions had no explicit "leave" message
and relied on a timeout, which meant routers kept delivering multicast traffic to
hosts no longer interested; modern versions send explicit join *and* leave messages.
Crucially, **only the first-hop router** ever learns who the receivers are — this
information is never propagated upstream to other routers, and never reaches the
sender. A TV operator's servers, for instance, never learn which set-top boxes are
actually watching a given channel.

### Reacting to link failures (shared trees)

Shared-tree state depends on the unicast routing table exactly like source-tree
state: when a link fails, a router whose shortest path to the RP changed sends a new
`join (*, G)` along the new path, rebuilding just the affected branch, with no
network-wide recomputation needed. The same tie-break subtlety as before applies
when a repaired router has two equally-short new paths to the RP.

### Where to place the rendezvous point?

[SLIDE 10-Multicast:46 — Is the RP-rooted tree optimal? Can we do better?]

![Questioning whether the chosen RP location gives an optimal shared tree](slides/10-Multicast-46.png)

[SLIDE 10-Multicast:47 — What is the best location of the RP?]

![Exercise: finding a better RP location for given sender/receiver positions](slides/10-Multicast-47.png)

A shared tree rooted at an arbitrary RP is generally **not** as efficient as a source
tree: traffic from a sender first travels (encapsulated) to the RP, then back out —
possibly re-crossing links it already needs to cross on its way to receivers. The
class worked through an exercise placing the RP at various routers for a given set of
senders/receivers and comparing total link usage. Takeaways from the discussion:

- There is no single "optimal" location without first defining the optimality
  criterion (minimize total network load? minimize average source-to-receiver
  delay? avoid routing packets back over links they already traversed?).
- In practice, operators pick a **central, highly-capable router** — not a small/weak
  one, and not a leaf router that could be disconnected by a single link failure.
- If sources are known in advance, placing the RP near them helps; if they can be
  anywhere, a backbone-central location is the usual compromise.
- The optimal RP can be different for different sources — but a network can't
  practically move the RP per source, so this is a trade-off the operator accepts:
  shared trees use **less state** than one source tree per sender, at the cost of a
  **less optimal path**.

### Distributing the RP's address, and coping with RP failure

Every router needs to know the RP's address before it can build the shared tree.
Two distribution mechanisms were discussed:

1. **Flood the announcement.** The RP itself floods a "I am the RP" message using
   flood-and-prune — simple, reuses an existing mechanism, but is still a broadcast.
2. **Carry it in the IGP.** Extend OSPF/IS-IS to advertise "I am the RP" (with a
   **priority**, so multiple candidate RPs can be ranked) — avoids a separate
   broadcast mechanism, piggybacking on link-state flooding that's already happening.

Electing the RP by computing "the most central router" dynamically was raised and
rejected: it would make the RP's identity change every time the topology changes
(e.g. after a link failure), which is operationally fragile — a network engineer
troubleshooting "multicast is broken" would first need to *find* where the RP
currently is.

**RP failure is a big deal**: because the entire shared tree is rooted there, losing
the RP breaks the whole tree, not just one branch, and the tree must be rebuilt from
scratch once a backup RP takes over (via a timeout-based primary/backup scheme, or
via IGP priority: when the high-priority RP's advertisement disappears, routers fall
back to the next-highest-priority one). This is disruptive enough that it shouldn't
happen often in a well-run network.

### SSM vs. ASM — the models again, and why SSM wins

- **SSM** (single source multicast) is built on **source trees**: each (S, G) pair
  always gets its own dedicated tree, even if two different sources both send to
  the same group address G — they get **two distinct trees**, never merged, because
  SSM traffic is always identified by the (source, group) pair.
- **ASM** (any source multicast) can use either flood-and-prune (whoever starts
  sending triggers a flood+prune cycle) or a shared tree rooted at an RP — in
  practice almost always the latter, since flood-and-prune doesn't scale.
- ASM's fundamental weakness is **security**: since *any* sender can transmit to the
  group address, any user on a network using ASM (e.g. a campus network) could
  inject traffic to every receiver of any group. This is why **SSM is far more widely
  deployed** than ASM today (e.g. IPTV deployments use SSM).

### IPv6 multicast: more room to be clever

[SLIDE 10-Multicast:57 — Format of IPv6 multicast addresses]

![IPv6 multicast address format: flags, scope, group ID](slides/10-Multicast-57.png)

An IPv6 multicast address is 128 bits (first 8 bits all 1s identify it as multicast),
leaving far more room than IPv4's 32-bit addresses. Two IPv6-specific features:

- **Scope field** (4 bits) bounds how far a packet can propagate: link-local,
  site-local, organization-local, or global. A university with multiple campuses
  (e.g. Louvain-la-Neuve, Woluwe, Mons) could use site-local scope to confine a
  group to one campus, or organization-local to reach all of them but no further.
- **Embedded RP address.** Because the address space is so much larger, the RP's
  address itself can be encoded directly inside the multicast group address (RFC
  3956) — different groups can specify different RPs (e.g. an IPTV operator putting
  the RP for East-Coast channels in Atlanta and for West-Coast channels in Los
  Angeles), something IPv4's tighter address space makes impractical.

### Multicast and Ethernet switches

[SLIDE 10-Multicast:60 — Multicast and switches: what will be the multicast tree?
IGMP?]

![Switches distinguishing receivers via IGMP snooping instead of flooding](slides/10-Multicast-60.png)

Enterprise networks have far more switches than routers (at UCLouvain, hundreds of
switches vs. dozens of routers). A naive Ethernet switch treats any multicast packet
as broadcast, flooding it everywhere on its spanning tree — correct but wasteful. The
fix, **IGMP snooping**: switches, even though they normally operate only at layer 2,
passively listen to the IGMP/MLD messages passing through them to learn which of
their ports have an interested receiver attached, and forward multicast packets only
out those ports rather than broadcasting.

### BIER: multicast with no router state

[SLIDE 10-Multicast:66 — BIER architecture]

![BFIR and BFER roles in a BIER network](slides/10-Multicast-66.png)

All the techniques above need (S,G) or (\*,G) **state** stored in high-performance
router memory — and a router can realistically only hold on the order of thousands
to tens of thousands of such entries, not millions. **BIER (Bit Index Explicit
Routing)** — whose name is a pun on *bière*, invented by Belgians — removes this
constraint entirely by encoding the multicast tree **inside the packet itself**
instead of in router state, using only the ordinary unicast forwarding table.

[SLIDE 10-Multicast:67 — BIER in a nutshell: principle]

![One bit per egress router: the bitstring says which egress routers must receive the packet](slides/10-Multicast-67.png)

The mechanism: assign a unique identifier (and a bit position) to every **egress
router** (a "bit-forwarding egress router", BFER). A packet carries a **bitstring**
with one bit set for every egress router that must receive it. A router forwarding a
BIER packet:

1. Looks up, via its ordinary IGP-derived unicast table, the next hop toward each
   egress router whose bit is still set.
2. Groups together the egress routers that share the same next hop, creates **one
   packet copy per distinct next hop**, and clears (in each copy) the bits of
   egress routers *not* reachable through that next hop.
3. Forwards each copy accordingly; an egress router whose own bit is set receives
   and accepts the packet, and the bit is cleared once delivered so it isn't sent
   there again on a subsequent hop.

[SLIDE 10-Multicast:68 — BIER in a nutshell: example]

![Worked example: splitting a bitstring into two copies at a branch point](slides/10-Multicast-68.png)

Worked example: a packet destined for egress routers R2 and R4 (bits 2 and 4 set)
travels to R7, which forwards it toward R5 (the shared next hop); at R5 the packet
splits into one copy continuing directly to R2 and another going to R4, each copy's
bitstring only keeping the bit relevant to its branch. No router besides the ingress
and the branch points needed to store anything about this particular multicast
flow — only the ordinary unicast table, and the bit-to-egress-router mapping
distributed once via the IGP, were needed. BIER is designed for **SSM, not ASM**
(the bitstring identifies destinations for one specific source's traffic). Standard
bitstring headers range from 64 up to 4096 bits — large bitstrings cost per-packet
header overhead, so BIER suits networks where the number of distinct egress routers
stays modest.

### BIER-TE: engineering specific paths with link bits

[SLIDE 10-Multicast:71 — BIER Tree engineering: principle]

![Using bits to identify directed links rather than egress routers](slides/10-Multicast-71.png)

[SLIDE 10-Multicast:72 — BIER Tree engineering example]

![Worked example: red and green trees encoded as sets of link bits](slides/10-Multicast-72.png)

A variant, **BIER-TE**, assigns a bit to each **directed link** in the network
instead of to each egress router. This needs more bits (there are more links than
routers), and now the forwarding routers must know the full link topology (distributed
via the IGP), not just unicast next-hops — but it buys **explicit path control**: the
tree doesn't have to follow shortest paths at all, since the originator can set
exactly which links a packet should traverse. As a packet crosses each link, the bit
for that link is cleared so it isn't retransmitted on it again; when all bits of a
copy reach zero, that copy has reached the end of its assigned path. Compared to
plain BIER (forwards along shortest-path trees derived from the unicast table), BIER-TE
can build **arbitrary trees or paths**, at the cost of needing full topology knowledge
instead of just unicast reachability.

---

With that, the multicast chapter is complete: flood-and-prune, source trees, shared
trees with PIM-SM, service models (SSM/ASM), Ethernet-switch considerations, and the
stateless BIER/BIER-TE alternative.

---

## Part B — Traffic control: metrics, delay, and classification

[SLIDE 9-TraffControl:1 — Traffic control techniques]

TCP/IP was designed as a **best-effort** service: every application gets a fair
share of network resources and is expected to **adapt** when resources are scarce
(e.g. video streaming lowering its bitrate, or TCP's congestion control reacting to
loss). Traffic control is about the mechanisms a network — and a single router —
can use to go beyond plain best-effort and give different applications different
treatment.

### Metrics for network quality

What metrics do network engineers use?

- **Uptime/availability** — "four nines" (99.99%, i.e. ~0.01% unavailability) is a
  commonly cited bar for a well-run network; 100% is not achievable in practice.
- **Latency** — matters hugely for interactive applications (the class's example:
  *Fortnite* — what matters to the player is low latency to the game server, not raw
  throughput).
- **Packet loss** — generally minimized, but **zero** loss is hard and costly: it
  needs either very conservative buffering/bandwidth provisioning, or (as in finance)
  deliberately running a gigabit link at a fraction of its capacity (e.g. 1 Mbps of
  actual traffic) purely to guarantee that latency-critical trading data is never
  dropped.
- **Bandwidth/throughput**.

### Components of end-to-end delay

[SLIDE 9-TraffControl:14 — Components of end-to-end delay]

![Network access, propagation, and queuing delay along a path through R1-R2-R3](slides/9-TraffControl-14.png)

Breaking down the delay between a client and a server into its components, each with
a different lever to pull if you want to reduce it:

- **Network access delay** — getting onto the first link (e.g. Wi-Fi/4G); usually
  negligible on the server side, can be several ms–tens of ms on the client side.
- **Serialisation delay** — the time to put a packet, bit by bit, onto a link; scales
  inversely with link bandwidth, so faster links directly reduce this delay.
- **Propagation delay** — distance-bound, roughly 5 microseconds per kilometer; the
  only lever here is physically moving the endpoints (e.g. the server) closer.
- **Queuing delay** — time spent waiting in a router's buffer; depends on how much
  buffering the router provides. A real anecdote: some home-ISP access routers used
  to buffer **several seconds** worth of packets (to avoid any packet loss at all),
  which meant one household member's large download could add seconds of latency to
  another's game traffic queued behind it on the same access link — a clear
  illustration of the loss-vs-latency trade-off in buffer sizing.

### Propagation delay in the real world: high-frequency trading

[SLIDE 9-TraffControl:15 — Propagation delay matters (High-frequency trading
NY/Chicago)]

![Microwave networks built between New York and Chicago to shave milliseconds off trading latency](slides/9-TraffControl-15.png)

[SLIDE 9-TraffControl:16 — Seven years of network evolution]

![Latency improvements over several competing microwave links, 2013-2020](slides/9-TraffControl-16.png)

A striking case study: banks trading between the New York and Chicago stock exchanges
built dedicated **microwave** links (faster than fiber for this distance, and able to
follow a straighter line than digging fiber through mountainous terrain) purely to
shave milliseconds off the delay. Several companies spent **millions of dollars** over
multiple network generations to squeeze out a final improvement of only **about two
milliseconds** — because in high-frequency trading, being a couple of milliseconds
faster than a competitor is worth exactly that much money. The same dynamic happened
in Belgium: on the shortest path between London and Frankfurt (which happens to run
through Belgium), a former Belgian army antenna near Koksijde — originally slated to
be sold for scrap steel — was instead bought by banks for **millions of euros**,
purely because of its location on that path, to build a faster microwave relay.

The same principle, less dramatically, shows up in submarine optical cable routing
(e.g. a Marseille–Africa–Asia path being slower than a path via the Suez Canal,
purely due to extra distance) and is part of why an Arctic Ocean fiber route is being
considered — shorter geodesic paths mean lower latency, worth pursuing wherever the
economics justify it.

[SLIDE 9-TraffControl:17 — Propagation delay in optical networks]

![Submarine optical cable routes between continents](slides/9-TraffControl-17.png)

### Satellite networks: GEO vs. LEO

[SLIDE 9-TraffControl:18 — GEO satellite networks]

![Geostationary satellite at ~36,000 km altitude](slides/9-TraffControl-18.png)

A **geostationary (GEO)** satellite sits at a fixed point roughly 36,000 km above the
Earth, implying a round-trip delay on the order of **~200 ms** — far too much for
interactive use, acceptable only for things like broadcast TV.

[SLIDE 9-TraffControl:19 — LEO satellite networks (Starlink)]

![Measured Starlink latency and throughput](slides/9-TraffControl-19.png)

**Low Earth Orbit (LEO)** constellations like Starlink fly much lower and move
relative to the ground, trading added complexity (constant handoffs between
satellites) for vastly lower latency: measurements made from Louvain-la-Neuve put
Starlink's minimum ping around **20 ms**, median **40–50 ms**, with uplinks around
30 Mbps and downlinks up to 200–300 Mbps at the time of the measurement (results have
since improved further). This is also the research context for the UCLouvain
Starlink antenna on the Réaumur building, and for the Aerospace Lab's own European
LEO constellation effort.

### Traffic control on a single router: classification

[SLIDE 9-TraffControl:21 — How to identify flows requiring better QoS?]

![A classifier tagging incoming IP packets with an internal service ID](slides/9-TraffControl-21.png)

To treat applications differently inside a router, the **first** step is always
**classification**: tagging each incoming packet with an internal identifier for
"which service class does this belong to," before any buffering/scheduling decision
can use that information. Possible classification criteria, discussed with concrete
examples:

- **Source address/port** — e.g. prioritizing one user's traffic over another's on a
  home router; prioritizing **BGP** (TCP port 179) inside an ISP's own network,
  because a broken BGP session is a bigger operational problem than a user's web
  traffic being briefly deprioritized.
- **Destination address** — e.g. UCLouvain's network prioritizing VoIP phone traffic
  (small volume, latency-sensitive, zero-loss-sensitive) over bulk traffic to Moodle
  or large web servers (which can tolerate more delay and loss).
- **Transport protocol** — tempting (e.g. "prioritize UDP because Fortnite uses UDP"),
  but unreliable in practice: QUIC/HTTP3 (used by e.g. YouTube for ordinary bulk
  downloads) also runs over UDP, so this criterion alone can't separate latency-
  sensitive gaming traffic from bulk downloads.
- **Layer 7 / application content** — e.g. reading the **TLS SNI** (Server Name
  Indicator) at the start of a TLS handshake to identify which service is being
  reached, or deeper packet inspection to identify a specific application.

Classification only decides which class a packet belongs to; what the router actually
*does* with that class (buffering, shaping, scheduling) is the subject of the rest of
the chapter — continued next week.
