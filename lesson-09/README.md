# Lesson 09 — Remote LFA limits, topology-independent LFA, micro-loops; introduction to IP multicast

Two recordings from the same lesson, in the order they were taught:

- **Part A** — the rest of `5-SR-failures.pptx` (slides 58–75): the limits of remote
  LFA, topology-independent LFA (TI-LFA) with segment routing, and micro-loops.
- **Part B** — the start of `10-Multicast.pptx` (slides 1–26): motivation, service
  models, and the first approaches to building multicast trees.

The recording of Part A starts at about the 45-minute mark of the lesson (the
earlier part was not transcribed), at the point where the lecturer resumes the remote-LFA discussion of lesson 08.

---

## Part A — Fast reroute with segment routing

### Remote LFA is not always enough

[SLIDE 5-SR-failures:58 — Limitations of Remote LFA: can we protect R6→R7?]

![Topology where remote LFA cannot protect R6→R7](slides/5-SR-failures-58.png)

Recall the definitions: the **P-space** of the head of a failed link is the set of
routers it can reach without using the failed link; the **Q-space** is the set of
routers that can reach the tail of the link without using it. A remote LFA exists if the
two intersect (or, with symmetric weights, are adjacent).

In this topology, to protect R6→R7 the P-space of R6 is only {R5}: R3, R1 and R2 are
all reached through R7 over the failed link, and R4 has equal-cost paths both via R1/R2 and via R5, so
it is also out. The Q-space (routers that can reach R7 without the failed link) is
only {R7} itself, because even R3's shortest path to R7 uses the failed link. P and Q
are neither intersecting nor adjacent, so **no remote LFA exists**. This happens
because the link weights are **asymmetric** — for example because links have different
bandwidth in the two directions and the operator sets weights accordingly — and with
asymmetric weights the "adjacent spaces" guarantee no longer holds.

### Exercise: find remote LFAs

[SLIDE 5-SR-failures:59 — Remote Loop-Free Alternates: find three links protected by remote LFAs]

Students had to find three links in the exercise topology that need a remote LFA
(not a plain LFA). Points the lecturer stressed during the discussion:

- **Always prefer a plain LFA when one exists.** It needs no encapsulation, so it is cheaper
  than a remote LFA even if its path is longer. Only when no neighbour qualifies do
  you compute P- and Q-spaces.
- **Weights count.** P- and Q-spaces are defined with shortest paths, so they
  depend on the weights, not only on the topology.
- **Beware of ECMP.** For example, when protecting R3→R5, R6 and R7 are *not* in R3's
  P-space: R3 reaches R6 at cost 3 both via R1 and via R5, so one equal-cost path
  uses the failed link, and R7 is behind R6. Whenever there is an equal-cost path through
  the failed link, the destination is not in the P-space.
- **Forcing the path.** If the packet has to traverse a specific link (for example
  to enter the Q-space), an ordinary tunnel to the P-space router is not enough
  — a segment (adjacency) is needed to force it.

Worked examples: R3→R2 is protected with **R4** as remote LFA (the P-space of R3 is
large — R1, R6, R7, R5, R4 — but the only router that can reach R2 without the failed
link is R4, which is therefore the intersection). R3→R5 is protected with **R7**,
which is in both the P-space and the Q-space. For R6–R3, R5 and R3 are adjacent
across P and Q, so the repair is a node segment to R3 followed by the adjacency
segment towards R5.

### The delay problem and topology-independent LFA

[SLIDE 5-SR-failures:61 — Fast reroute in large networks (Orange)]
![Orange network: primary path and fast-reroute path](slides/5-SR-failures-61.png)
[SLIDE 5-SR-failures:62 — Fast reroute is not always optimal]
![A very long protection path](slides/5-SR-failures-62.png)

Stéphane Litkowski (Orange) reported a problem in their network. A flow had a
primary path with a delay of 5 ms. When a link in the south of France failed, the
fast-reroute technique used a protection path running along the whole length of
France, with a delay of **33 ms**. Yet IS-IS/OSPF, once converged, would use a much shorter
path (shown in green). So for a few seconds delay jumps from 5 to 33 ms and then
falls again. The operator's question: *can the path that the IGP will use after
convergence — the post-convergence path — be used as the protection path?* If so,
traffic switches once, directly to its final path, instead of switching to a
protection path and then again to the new path (each switch risks losing packets).

[SLIDE 5-SR-failures:64 — Topology-independent LFA: key idea]
![TI-LFA: forward along the post-convergence path with segment routing](slides/5-SR-failures-64.png)

That is **topology-independent LFA (TI-LFA)**: when the failure occurs, use segment
routing to steer packets along the post-convergence path. In the example, a link with
weight 9 is the plain LFA's path, but it is a low-bandwidth link that should not carry
the traffic; after convergence traffic would go via R6, R4 and R3. On R2 a single
pushed node segment (16004, the node segment for R4) is enough: a plain
"to R5" would not do, because equal-cost multipath at R6 could send the traffic back
over the failed link, whereas with segment 16004 R6 forwards the packets straight to R4.
Once IS-IS/OSPF has converged, the segment is simply no longer pushed.

[SLIDE 5-SR-failures:66 — Topology-independent LFA: can we protect R6→R7?]
![TI-LFA protects the case remote LFA could not](slides/5-SR-failures-66.png)

It also solves the case where remote LFA failed. The post-failure path from R6 is
computed, and the P-space is extended (the **extended P-space**: R5's reachable set
R4, R2, R1, R3). The repair is node segment 16003 (reach R3), then the
**adjacency segment** 24037 (the R3–R7 link, which has a large IGP weight and would not
be used by shortest-path routing otherwise), reaching the tail of the failed link, R7.

### How the post-convergence path is encoded

[SLIDE 5-SR-failures:67 — Protect link R1→R5 (primary and post-convergence paths)]
![Primary vs post-convergence paths](slides/5-SR-failures-67.png)
[SLIDE 5-SR-failures:68 — How to encode the post-convergence paths?]
![P-space and Q-space for R1→R5](slides/5-SR-failures-68.png)

The router **simulates the failure and reruns Dijkstra** on the topology without the
link to find the post-convergence path. To encode it as segments:

1. a **node segment** to a router in the P-space (reachable without using the failed link),
2. then an **adjacency segment** to a router in the Q-space (a router from which the
   tail can be reached by *any* path avoiding the failed link, so no more segments are needed).

In the example (a left cluster and a right cluster joined by R1–R5 and a more
expensive R3–R6 link), R3 is in the P-space and adjacent to R6 in the Q-space. For a
packet from R0 to R4, when R1 detects the failure it pushes the node segment to R3
and the adjacency segment R3→R6; at R3 the node segment is removed, the adjacency
segment moves the packet to R6, and from the Q-space it reaches R4 by normal routing.

[SLIDE 5-SR-failures:69 — Can we also protect SR traffic?]
![Protecting traffic that already has segments](slides/5-SR-failures-69.png)

The same repair works for traffic that already carries segments (for example the
node segment 16008 to R8): push the repair segments (16003, 24036) on top. Once the packet is in the
Q-space it simply continues following its original segments, so the technique
protects both plain IP and SR traffic.

[SLIDE 5-SR-failures:70 — Can we also provide node protection?]
![Node protection with TI-LFA](slides/5-SR-failures-70.png)

**Node protection** is possible by assuming that *all* links of the router have
failed when computing the post-convergence path; the price is more segments (here
16003, 24036, then 16009 and 16007 so the packets do not go back through the failed
router). It is less common, because routers rarely fail.

[SLIDE 5-SR-failures:71 — Operational concerns]

In practice, some routers limit the depth of the MPLS label stack they can handle, so
the stack must be kept small. Simulations on real networks showed that **two, at most
three labels** are enough to protect links, which made TI-LFA deployable.

### Micro-loops

[SLIDE 5-SR-failures:72 — Micro-loops]
![A micro-loop caused by FIB update order](slides/5-SR-failures-72.png)

Protecting the data plane is not the end of the story: the control plane
(IS-IS/OSPF) still converges, and updating FIBs in the wrong order creates
**transient loops** (micro-loops) that waste the repair. Example with a link R3–R7 that
fails: R3 protects traffic to 16007 by sending it with segments 16006 and 24067. Then
the IGP updates the FIBs. If R1 has already updated and sends traffic for 16007 along its new path, while R2 has not yet
updated and still believes the shortest path to 16007 is via R1, R3 and R7, then
packets bounce between R1 and R2 and are lost.

[SLIDE 5-SR-failures:73 — How to prevent the micro-loops?]
[SLIDE 5-SR-failures:74 — Micro-loop avoidance]
![Micro-loop avoidance](slides/5-SR-failures-74.png)

The fix: a router can detect that updating its FIB could cause a transition loop. In
that case it computes a **loop-free path** for all the affected destinations (using
segments such as 16006 + 24067) and keeps using it while a timer runs, updating its
FIB only after enough time has passed for all other routers to have updated theirs.
The updates then happen in a safe order: first the routers close to the failure, then
progressively the others (in the example R1 only switches to the direct route to 16007
last, via R2, once R2 has updated), and finally everyone reaches 16007 on the final path
with no loop.

### Conclusion of the fast-reroute chapter

[SLIDE 5-SR-failures:75 — Conclusion]

- All techniques need **fast failure detection**; BFD is the default solution.
- With MPLS: link/node/SRLG protection with precomputed backup LSPs (RSVP-TE can
  reserve bandwidth for the backup if needed).
- With IP and segment routing: LFA, remote LFA and TI-LFA, all local decisions that
  react within the 50 ms target; TI-LFA additionally follows the post-convergence
  path, and micro-loop avoidance keeps the repair safe while the IGP converges.

(The lecture then paused for a break before starting multicast.)

---

## Part B — IP multicast: motivation and service models

[SLIDE 10-Multicast:2 — Agenda]

So far every packet had one source and one destination. Multicast reaches many
destinations **with a single packet**, by building a tree in the network between the
source and the receivers so that a packet crosses each link at most once. The plan:
the motivation, the service models, how to build trees, multicast in enterprise
networks (and the problem posed by Ethernet switches), and finally **BIER**, a newer,
stateless approach (the name was inspired by a Belgian — *bière* — hence BIER).

### Motivation

[SLIDE 10-Multicast:3 — Unicast transmission]
![Unicast: one copy per receiver](slides/10-Multicast-03.png)
[SLIDE 10-Multicast:4 — Multicast transmission]
![Multicast: one copy per link](slides/10-Multicast-04.png)

Most Internet traffic is unicast: with a live stream or a game download, a server
sends a separate copy for every receiver. As an illustration, a very popular game
release of about 200 GB was sold in around 15 million copies in a week, each delivered
by unicast (TCP or QUIC) from CDN servers all over the world; one Belgian operator
reported that it used about 15 % of its network bandwidth for one week. With multicast
the sender transmits a **single copy** and routers, which know where receivers are,
duplicate the packet only where the tree branches. That also removes the need for
many servers, saves energy and cuts the traffic inside the network.

[SLIDE 10-Multicast:5 — Some multicast applications]

Applications:

- **Live television** — by far the largest: about 350 million users worldwide get TV
  over multicast, mostly without knowing it. An operator's servers send each
  channel (and each quality level) over its own multicast tree, and the set-top box
  joins the tree of the channel being watched.
- Distributing the same disk image to many machines in a lab (used inside the university).
- **Stock-exchange feeds**: all banks must learn of a trade at the same moment, since a
  few milliseconds of difference between banks means losing money.
- Distributing satellite images in a research network (meteorological satellites).

### First idea: a list of destinations in the packet

[SLIDE 10-Multicast:6 — How would you forward multicast packets on routers?]
[SLIDE 10-Multicast:7 — Multicast transmission: all receivers want the same live stream]
[SLIDE 10-Multicast:8 — (list of destinations example)]
![Explicit list of receivers in the packet](slides/10-Multicast-06.png)

A thought experiment: put the unicast addresses of all receivers in each packet.
A router does a lookup for each address, forwards a copy on every outgoing link that
is the next hop for at least one of them, and removes from each copy the addresses
that are served through the other branches. This works, but only for a handful of receivers (3–5):
[SLIDE 10-Multicast:9 — Multiple destination addresses] a variable-length header is hard for
hardware forwarders and cannot hold tens or more addresses.

### Group addresses

[SLIDE 10-Multicast:10 — Multicast transmission: G, the group address]
![One group address identifies all receivers](slides/10-Multicast-10.png)

The solution proposed thirty years ago replaces the list by **a single IP address, the group address**
(for example G), and uses the normal IP header (source address and destination
address). Each receiver tells the network which group it belongs to. The network
needs three things:

1. a way for receivers to join a group address,
2. a way for the routers to learn where the receivers of each group are, and
3. a way to build the tree from the sender(s) to all receivers.

### Service models

[SLIDE 10-Multicast:11 — Agenda]
[SLIDE 10-Multicast:12 — IPv4 multicast for discovery]

**Discovery on a LAN.** Some multicast addresses are reserved for finding services on
the local network, and packets sent to them are not forwarded beyond the LAN
(Wi-Fi/Ethernet). Examples: `224.0.0.1` all hosts on the subnet, `224.0.0.2` all
routers on the subnet (ping it to see whether routers respond), `224.0.0.5` OSPF, and
`224.0.0.251` multicast DNS (used by Bonjour and by Dropbox LAN discovery — easy to see with `tcpdump`
on a laptop). IPv6 does the same.

[SLIDE 10-Multicast:13 — Single Source Multicast]
![Single Source Multicast: one source per tree](slides/10-Multicast-13.png)
[SLIDE 10-Multicast:14 — Single Source Multicast IPv4: 232/8]

**Single Source Multicast (SSM).** A receiver says it wants the traffic sent by a
specific source S to a group (called a *channel*, identified by `(S, G)`), through a **join** message to its router; the
routers then build the tree from that source to all receivers of the channel. A
different group address gives a different tree. This is how a TV operator
distributes live TV: a few servers, one group address per channel, and a receiver
joins the tree for the channel it wants. In IPv4 the SSM block is **232.0.0.0/8**; the
addresses are allocated dynamically by hosts when needed, typically to identify the different channels of one server, so one server can run many trees.

[SLIDE 10-Multicast:15 — Any Source Multicast]
![Any Source Multicast](slides/10-Multicast-15.png)
[SLIDE 10-Multicast:16 — Any Source Multicast IPv4 addresses]

**Any Source Multicast (ASM)** is the older model: *anyone* can send to the group
address, and receivers join with just the group address G, receiving from any source.
As soon as a second sender sends to G, the network must immediately build a second
tree to the same receivers. That fits video conferencing or multi-player games where every participant sends. But it has real problems:

- **Security**: anyone on the Internet could send traffic to the members, a
  denial-of-service risk.
- **Scale**: creating a tree per sender is fine for a dozen users in an enterprise
  network, but not for millions of users on the global Internet. ASM is therefore mostly an enterprise model.
- **Address allocation**: if two groups independently pick the same address (for example
  a group of students at UCLouvain and a group in China), nobody can decide where a packet
  should go. Only the `233/8` block, where each AS or prefix gets a block of multicast
  addresses derived from its AS number, avoids it, but this scheme only works for 16-bit
  AS numbers so in practice it does not work. There are also well-known addresses
  (e.g. a block the IETF once used to distribute its meetings).

### Building multicast trees (1): link-state routing

[SLIDE 10-Multicast:21 — Agenda]
[SLIDE 10-Multicast:22 — Building the multicast trees]

The first approach extends the link-state protocol: OSPF/IS-IS would distribute, in
addition to the topology, **which routers have receivers for which group**.

[SLIDE 10-Multicast:23 — Multicast OSPF]
![Multicast OSPF: trees from the link-state database](slides/10-Multicast-23.png)

Since every router knows the full topology and where the receivers are, when the first packet of a source arrives, each router can compute the **shortest-path tree** from the source to all
interested routers. In the example, with receivers of G1 at R2, R4, R6 and R7 (and G2 at R2 and R6),
the tree for source 1 is R1→R3→R7→R6→R4 plus R1→R2, and the tree for source 2 (group G2) reaches R6 and R2 through R7, R6, R4 — note that the weights are
asymmetric, so the shortest path really has to be computed (for R3 to reach R2 the
cost is 5 via R1 but only 4 via R7, R6, R4).
[SLIDE 10-Multicast:24 — What happens if a receiver leaves, or a link fails?] If a
receiver leaves, its router announces it and the branch to it is pruned; if a link fails,
the trees are recomputed by the SPF just like for unicast.

This is **multicast OSPF**, and the lecturer was blunt: it has been specified but
**nobody has deployed it**. Every receiver joining a group would trigger an OSPF
flood and consume link-state-database space on every router, which would explode the
database in a university network where many students subscribe to groups and even
more in a large ISP.

### Building multicast trees (2): flood and prune — the reverse-path trick

[SLIDE 10-Multicast:25 — Flood and prune: how to broadcast a packet in this network?]
![Broadcasting in a network with loops](slides/10-Multicast-25.png)
[SLIDE 10-Multicast:26 — What is the behavior of a router when it receives a broadcast packet?]

The older technique, **flood and prune**, starts from *broadcast*: send a packet to all
routers without looping. OSPF's flooding avoids loops with per-LSP sequence numbers,
but a multicast router cannot store a sequence number for every packet of every TV
channel, and there is no TTL-based fix that is good enough. The only ingredient available is the
**unicast routing table**.

The trick (it was a good student exercise and many partial answers appeared): when a packet arrives, look up not
the destination but the **source address** in the unicast routing table, and find the
interface on the router's shortest path to that source. Then:

- if the packet arrived on that interface (the shortest path to the source), forward it on
  **all other** interfaces;
- otherwise **discard it**: it either already arrived via the shortest path or will
  arrive that way later.

This rule (called reverse-path forwarding) removes all loops, needs no per-packet
state, and uses only the unicast table. If a router has equal-cost paths to the
source, Dijkstra's tie-break picks one, so only one path counts as "shortest". It is the only case in IP where a router looks up the **source** address
rather than the destination. Next week's lesson starts from this rule, building the
broadcast tree on the 11-router example network of the slides, and then goes on to
the other multicast tree construction techniques.
