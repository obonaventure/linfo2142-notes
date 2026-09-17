# LINFO2142 — Computer Networks Configuration and Management
## Lesson 1

[SLIDE 0-Intro:1 — Title: Computer Networks, Configuration and management]

Welcome to the computer networks configuration and management course.

The slides for this course are all available online, through Moodle. They will be slightly updated from time to time.

[SLIDE 0-Intro:2 — Course objectives]

The objective, following the official UCLouvain description, is that students completing successfully this course will be able to design, deploy, and manage data networks. We will go beyond the description of the protocols seen last year for most of you. We will see how enterprise networks, and mainly internet service provider (ISP) networks, can build, design and manage their data networks. We will see some of the threats against networks, but since this part is also covered by the network security course, we will not go too much into detail on security problems. We will deploy mechanisms to ensure quality of service, security and reliability. Another problem we have in large networks is scalability — how to make sure that the network solutions and protocols we deploy are able to scale efficiently.

[SLIDE 0-Intro:3 — Course topics: IP Multicast, BGP for ISPs, Segment Routing / MPLS, VPNs, Dealing with failures, Traffic control]

We will look at quite different topics that are important for internet service providers, in a different order than the one shown on the list.

We will start with BGP, because BGP is very important for service providers and it will be very important for the project you will do. Then we will play with segment routing and multi-protocol label switching. We will see how to build virtual private networks, how to deal with failures, and how to support multicast.

[SLIDE 0-Intro:4 — BGP for ISPs: exchanging routes inside an ISP, confederations, route reflectors, traffic engineering, scalability]

**BGP.** Last year, in the basic networking course, you saw the basics of BGP, so you can exchange BGP routes between different ISPs. We will look at what's happening inside an ISP, and how an ISP which can have thousands of routers can manage BGP efficiently. There are two solutions: BGP configurations that nobody uses, and BGP route reflectors that everybody uses — we'll focus on the solution that everybody uses. We will look at how service providers can play with BGP to control the flow of traffic, using different techniques.

One of the issues we have with BGP is the scalability of the protocol. Today, with IPv4, we distribute 1 million routes using BGP, and every time there is a change in a link you have to resend routing information for those routes — this is a severe scalability problem. If you look at the size of ISP networks, for example Swisscom, the service provider in Switzerland, they have 4,000 routers, and these 4,000 routers are running BGP, so you have to coordinate BGP among 4,000 routers. We'll go into more detail on BGP during at least the first two, maybe three, lessons — BGP is really one of the most important tools for service providers.

[SLIDE 0-Intro:6 — Segment Routing and MultiProtocol Label Switching: key principles, deployment, benefits/drawbacks vs. IP]

**Segment routing.** Segment routing is a new solution to distribute packets inside the network, which can be seen as an extension of multiprotocol label switching (MPLS). It allows forwarding packets based on labels attached to packets, and this is getting more and more important in service provider networks. We will see how segment routing works, how it can be used with MPLS or with IPv6, and what the benefits and drawbacks are compared to IP. Until now you have only used IP, but segment routing has slight differences with IP which make it easier to manage for service providers, with benefits we will discuss during the class, and you will play with it in the lab.

[SLIDE 0-Intro:7 — Virtual Private Networks: alpha.com sites and beta.be sites over a shared network provider]
![Slide 7 — VPN sites over a shared network provider](slides/0-Intro-07.png)

**Virtual Private Networks.** One of the important services that service providers deploy is Virtual Private Networks (VPNs). The idea is that a service provider like Proximus wants to use their network to provide services to many companies, such that the different companies have the illusion that they have their own network, while actually using the infrastructure of Proximus.

If you look at the red network, all its sites should be connected through the Proximus network, but they will have the impression that they are inside their own network. All the traffic will go via Proximus, but there will be no cross traffic between the blue and red networks. For Proximus, it is important to be able to use their network infrastructure to support as many enterprise networks as possible while providing security and isolation between the different networks. We will see how you can build that by combining segment routing and BGP, the two working together to build a scalable solution.

[SLIDE 0-Intro:8 — Dealing with failures: how often links/nodes fail, IP-based and MPLS-based techniques]

**Failures.** In a network, one of the issues we have to deal with is that links will fail from time to time. You can have a hard failure of a link — for example a fiber cut caused by digging works — but more often the problem is that you have two network interfaces connected to an optical link, and one of them is starting to fail, so it behaves imperfectly: from time to time it believes the other endpoint is not working, so it says the link is down, and then a few minutes later it says the link is up again, and so on. You have a link which is partially broken, and this is really annoying to deal with. Measurements show that you can have several thousand of these failures during a week inside a service provider network. You have to be able to keep the traffic flowing even when you have failures. We will see techniques that allow fast recovery from these failures, described using IP, MPLS, or segment routing. The objective for most service providers is that when you have a failure, you want to recover within 50 milliseconds — that's the target.

[SLIDE 0-Intro:9 — IP Multicast: sender/receiver tree topology (R1–R7)]
![Slide 9 — IP Multicast tree topology](slides/0-Intro-09.png)

**Multicast.** Towards the end of the class we will look at IP multicast. IP multicast is not a new solution — it was designed in the 1990s — and it's not so frequently used today. There are two main use cases today.

The first use case is internet service providers distributing television. When you watch television through the Proximus network, there are servers inside the Proximus backbone in Brussels that send the data for all TV channels efficiently, such that there is one copy of each TV channel sent on each link of the network. A single sender sends data through the network, and the routers replicate the packets so that each packet is only sent once on each link, forming a tree to reach all the receivers. This is much more efficient than using TCP to distribute the same information, since with TCP you would send one copy of each packet on each link, wasting resources.

The second use case is what you use when doing Netflix, YouTube, or live Twitch: you just receive information from a server, and if there are millions of users, there are millions of copies of the same data being sent — this is not efficient. Multicast is much more efficient but has deployment problems, which we will look at — how you can support multicast inside a network as a nice network service.

[SLIDE 0-Intro:10 — Traffic control in IP networks: carrying voice/video/data, limiting bandwidth, fairly sharing resources]

**Quality of service.** Finally, in a network we do not only carry IP packets — we want to support different types of services, like voice, video, and high-priority data for banks and similar use cases. How can we control the bandwidth used by applications inside the network? How can we make sure some applications have low delay while others have less stringent delay constraints? How can we share resources inside the network efficiently on routers? We will look at how this can be configured at the router level.

[SLIDE 0-Intro:12 — Course organisation: weekly theory, case-study discussions, mandatory labs, individual project in second half of semester]

For the organization of the course, we will have a class every week, on Thursdays. From time to time I might ask you to read or listen to presentations before class. Most of the time, we will have short presentations during class, and you will spend a lot of time next to the blackboard discussing case studies — solving problems. I will show you a network and ask what happens in this network when we configure BGP a certain way, when this link fails, when we add this receiver, and so on, and you will discuss this with other students.

You will have labs, because we want you to understand how to configure a network, with Anthony Duran — the labs start tomorrow. You will have five or six preparatory labs where Anthony will explain the basics of configuring routers. During the second half of the course, you will do an individual project where you show that you are able to configure and manage your own network, which you will defend and present at the end of the semester.

[SLIDE 0-Intro:16 — Course grading: Lab and projects 25%, Lab participation 5%, Oral exam 70%]

For the grading of the course: the individual project (lab) corresponds to 25% of the grade. There is 5% for participation in the labs — the labs on Friday morning are mandatory, so make sure you don't have a conflict with other courses. Then you will have an oral exam in January for 70% of the grade.

---

## BGP (deck: 2a-iBGP)

[SLIDE 2a-iBGP:1 — Title: INGI2142 Week 1: BGP]

[SLIDE 2a-iBGP:2 — Interdomain routing: goals, best/cheapest path, routing policies per domain]

You remember that in BGP, we want to send packets along the best path subject to routing policies. For BGP, the best path is always the cheapest path from an economic viewpoint, and we apply routing policies.

In a service provider, there are different types of routing policies corresponding to different types of relationships between service providers: **customer**, **provider**, and **peer** (shared-cost / settlement-free peering).

[SLIDE 2a-iBGP:3 — Interdomain links: private link between R1 (DomainA) and R2 (DomainB)]
![Slide 3 — Private interdomain link between R1 and R2](slides/2a-iBGP-03.png)

[SLIDE 2a-iBGP:4 — Interconnection exchanges: connecting several domains together (R1–R4)]
![Slide 4 — Interconnection exchanges (R1–R4)](slides/2a-iBGP-04.png)

[SLIDE 2a-iBGP:5 — Routing policies: customer-provider peering vs. shared-cost peering]

The customer always sends its provider its own routes and the routes it has learned from its own customers. To a peer, an AS sends its own routes and its customer routes (but not what it learns from peers or providers). To a customer, an AS sends everything it knows — all routes.

[SLIDE 2a-iBGP:6 — Routing policies implemented via import/export filters per peer]

These routing policies — customer, provider, shared cost — are implemented using filters: import filters to decide which received routes to accept, and export filters to decide which routes can be exported. You will implement this with Anthony during the lab, and see how BGP routers can be configured to support it.

[SLIDE 2a-iBGP:7 — Border Gateway Protocol: path vector protocol example, AS1/AS2/AS4/AS5 advertising 2001:db8:1/48]
![Slide 7 — BGP path vector example (AS1/AS2/AS4/AS5)](slides/2a-iBGP-07.png)

Remember that BGP is a path vector protocol, advertising the best route to reach each destination as a path vector.

For example, if AS1 advertises a prefix to AS4, indicating an AS path containing AS1, and does the same to AS2, then AS4 will forward the advertisement to AS2, indicating that the path is AS4 followed by AS1. Now AS2 has two available paths to the prefix. In BGP we prefer the shortest path; with routing policies applied, AS2 might prefer the cheaper path and send that one onward — for instance the path AS2, AS4, AS1 — to AS5.

[SLIDE 2a-iBGP:8 — BGP principles: incremental exchange of path vectors over a TCP session (AS3–AS4, R1–R2)]
![Slide 8 — Incremental exchange of path vectors over a BGP session](slides/2a-iBGP-08.png)

BGP is a path vector protocol with **incremental updates**: we only send a new BGP message (an update or a withdrawal) if there is a change in the content of the route. If the route does not change, a BGP router does not send any routing information.

We create the BGP session over a TCP connection; each peer sends all its active routes (those compatible with the routing policies), and thereafter, every time there is a change, we update the routing table incrementally.

[SLIDE 2a-iBGP:9 — BGP basics: UPDATE (path vector) and WITHDRAW messages]

There are two types of messages: the **update** message, which contains a path vector, sent whenever the content of the path vector or its attributes have changed compared to the previous version — you can send multiple updates for the same path, and the last one received is the current one; and the **withdrawal** message, used when you no longer have a path to a destination that you previously announced. A withdrawal message contains only the prefix.

[SLIDE 2a-iBGP:10 — BGP router architecture: Adj-RIB-In, import filter, decision process, Loc-RIB, export filter, Adj-RIB-Out]
![Slide 10 — BGP router architecture](slides/2a-iBGP-10.png)

In a BGP router, we receive messages from a peer and put them through the import filter. The import filter checks whether the message is valid and possibly modifies some attributes. This gives us all the acceptable routes. BGP then ranks the acceptable routes using the **BGP decision process** and selects one best route to reach each destination — this is the route the router actually uses. From there, the route goes to the export filter, which decides whether the route can be exported to other peers. This is mainly where we enforce routing policies: for instance, a route coming from a customer can be sent to a peer, but a route coming from a peer will not be sent to another peer.

[SLIDE 2a-iBGP:11 — Example: R1/R2/R3/R4 in AS10/AS20/AS30/AS40, prefix 2001:db8:12/48, what happens if AS10-AS20 or AS10-AS40 link goes down?]
![Slide 11 — Example topology (R1–R4, AS10/AS20/AS30/AS40)](slides/2a-iBGP-11.png)

[SLIDE 2a-iBGP:12 — BGP session establishment pseudocode: initialize_BGP_session, apply export filter, send updates]

When we open a BGP session, we send all our routes to the peer, modulo the export filter — and we never send back to a peer a route that we received from that same peer (so we won't re-announce to Proximus a route we received from Proximus), because that route already contains Proximus in the AS path and would create a loop. Symmetrically, in the import filter, if our own AS appears in the AS path of a received route, it's clearly an invalid route (it would create a loop), so we reject it.

[SLIDE 2a-iBGP:13 — Simple export filter pseudocode]

[SLIDE 2a-iBGP:14 — Simple import filter pseudocode]

[SLIDE 2a-iBGP:15 — Processing UPDATE pseudocode: import filter, decision process, export filter, send UPDATE/WITHDRAW]

[SLIDE 2a-iBGP:16 — Processing WITHDRAW pseudocode]

### Exercise: BGP path propagation, no routing policies

[SLIDE 2a-iBGP:17 — Simple example: AS1 announces prefix p, no routing policies (AS1–AS5). How many routes in AS5? In AS4?]
![Slide 17 — AS1 announces prefix p, no routing policies](slides/2a-iBGP-17.png)

With AS1 announcing prefix P and no routing policies applied (everybody announces everything to everyone), the question was: how many routes are received at AS5, and how many at AS4 (which is more interesting since AS4 has two paths available)?

**Solution:** On AS5, AS1 sends a BGP update, and AS5 has only one route towards prefix P, so this is the best (and only) route.

On AS4, the situation is more interesting. AS1 sends a BGP update to AS2, AS3, and AS4 announcing prefix P. AS4 immediately gets one direct route. Meanwhile AS2 also receives the update from AS1 (its only path), so it is AS2's best route, and AS2 advertises it onward to AS3 as AS2, AS1. Now AS3 has two paths: the direct one to AS1, and the indirect one via AS2. In BGP, when there are no preferences to distinguish paths, we look at AS path length, and we prefer the shortest. So AS3 prefers the direct path to AS1, and this is the path AS3 uses and exports — so AS3 advertises to AS4 that it can reach prefix P via AS3, AS1. Now AS4 has two paths: the direct one, and the indirect one via AS3. Ranking these, AS4 prefers the shorter, direct path.

### Internal BGP (iBGP)

[SLIDE 2a-iBGP:19 — BGP in large networks: what happens with tens/hundreds/thousands of routers?]
![Slide 19 — BGP in large networks](slides/2a-iBGP-19.png)

[SLIDE 2a-iBGP:20 — How to distribute BGP routes in a large network: eBGP vs iBGP]
![Slide 20 — eBGP vs iBGP](slides/2a-iBGP-20.png)

When running BGP in a large network, we have external BGP (eBGP) sessions between the border routers of AS1 and the border routers of neighboring ASs. We learn routes from AS4, AS2, and AS3 via these eBGP sessions, but then we need a way to exchange these inter-domain routes inside AS1 — this is what **internal BGP (iBGP)** is for. Next to the eBGP sessions, we create iBGP sessions between routers that belong to the same AS, to exchange the routes learned from other ASs.

[SLIDE 2a-iBGP:21 — IP addresses used on routers: /64 prefixes belonging to AS1, AS2, and the inter-AS link]
![Slide 21 — IP addresses used on routers](slides/2a-iBGP-21.png)

To configure these BGP sessions we need IP addresses, since a BGP session is always established as a TCP connection between two endpoints. AS1 will have an IP prefix, part of which is used to create subnets for the links between its own routers, as well as for the inter-AS links (the subnet for a link between two ASs can come from either side's prefix, depending on who configured the link).

[SLIDE 2a-iBGP:22 — A closer look at BGP messages: prefix, AS path, and BGP next-hop values across AS1/AS3]
![Slide 22 — A closer look at BGP messages](slides/2a-iBGP-22.png)

When we receive an update for prefix P from AS3, the AS path is AS3, and the BGP update also carries the **BGP next-hop** — the IP address of the router to use to reach the destination. AS3 announces its own IP address on the link connected to AS1 as the next hop. The router in AS1 that receives this eBGP update forwards it, unchanged (same AS path, same next-hop), over the iBGP session to the other router inside AS1. If AS1 selects this as its best route and wants to advertise it to AS2, it updates two things: the AS path (to indicate it went through AS1), and the BGP next-hop (now the IP address of the AS1 router on the link to AS2). So for AS2, all that matters is being able to reach the IP address of that AS1 router.

[SLIDE 2a-iBGP:23 — Endpoints of eBGP sessions: TCP connections between the routers' IP addresses on the peering link]
![Slide 23 — Endpoints of eBGP sessions](slides/2a-iBGP-23.png)

When you create an eBGP session, you use as TCP endpoints the IP addresses of the routers directly on the connecting physical link. This is deliberate: you want the eBGP session to go down if the link fails, so that you can detect the failure as quickly as possible.

[SLIDE 2a-iBGP:24 — How to distribute BGP routes: full mesh of iBGP sessions — why?]
![Slide 24 — Full mesh of iBGP sessions](slides/2a-iBGP-24.png)

Now we need to distribute the external routes inside the AS. For this, we create a **full mesh** of iBGP sessions: every BGP router is connected to every other BGP router inside the AS, so that all BGP routers have the same information about external routes.

### Exercise: counting sessions in a full mesh

[SLIDE 2a-iBGP:25 — Draw iBGP sessions in AS1]
![Slide 25 — Draw iBGP sessions in AS1](slides/2a-iBGP-25.png)

With 5 routers in a full mesh, there are 5 × 4 / 2 = 10 sessions in total, and each router has 4 sessions (one to each other router).

If you need to configure iBGP in a large network, you have to configure the full mesh manually and create BGP sessions on all routers — meaning that adding a new router requires connecting it to every other router in the network, which is not ideal. We will see better solutions for this later, but for now, remember that we need a full mesh of iBGP sessions, and when the full mesh is incomplete, we get problems (examples to come later).

[SLIDE 2a-iBGP:26 — Endpoints of iBGP sessions: interface address (fails with the interface) vs. loopback address (best current practice)]

These iBGP sessions are TCP connections between routers, and each router has multiple IP addresses (one per interface). Naively, you might think to use the IP address of the interface closest to (or facing) the peer router — but if you tie the iBGP session to a physical link's IP address, then when that link fails, the iBGP session fails too, even though a path between the two routers may still exist through the rest of the network.

To cope with this, we use, as the endpoint of an iBGP session, not one of the router's interface addresses, but an additional **loopback address** — a software address attached to the router itself rather than to any one interface. This loopback address is announced in the intra-domain routing protocol (e.g. OSPF), so as long as the router is reachable in the network, the loopback address remains reachable, and OSPF will reroute around any single link failure. So the iBGP session endpoints remain reachable as long as the network stays connected. When you configure the network, you will configure these loopback addresses, announce them in OSPF, and verify the sessions stay up even when a link fails.

[SLIDE 2a-iBGP:27 — Routers not connected to other ASes, option 1: include them in the iBGP full mesh]
![Slide 27 — Option 1: include unconnected routers in the full mesh](slides/2a-iBGP-27.png)

[SLIDE 2a-iBGP:28 — Routers not connected to other ASes, option 2: make sure they never forward a packet to an external destination (MPLS)]
![Slide 28 — Option 2: tunnel across the AS with MPLS](slides/2a-iBGP-28.png)

A second point: what happens with a router inside an AS that is not itself connected to routers in other ASs? Do we include it in the full mesh or not? If we do, the good news is that it has information about all BGP routes, so it always knows how to reach any external destination. But this means more routers in the full mesh and more routes exchanged.

An alternative is to make sure this middle router never has to forward a packet to an external destination directly: when a border router receives a packet destined beyond the AS, it tunnels the packet across the AS so the middle router never even sees the external destination. This is what we will do later with MPLS and segment routing — it reduces the number of iBGP sessions and the number of routers that need to process full BGP tables, which matters a lot for high-speed backbone routers, since smaller routing tables make them more efficient.

[SLIDE 2a-iBGP:29 — Roles of the IGP: distributes reachability of internal link prefixes, router loopback addresses, and peering link prefixes]

Inside the AS / service provider network, we use two different routing protocols: the inter-domain routing protocol (BGP) and an intra-domain link-state routing protocol (OSPF or ISIS, depending on the provider). This link-state protocol must distribute reachability information for three types of things: (1) the IP prefixes associated with the links inside the network, (2) the loopback IP addresses assigned to routers (typically one IPv4 and one IPv6 loopback per router, needing to be advertised network-wide), and (3) the IP addresses of the peering links between you and other ASs, because the BGP next-hop corresponding to a router in another AS needs to be reachable via the intra-domain routing protocol.

[SLIDE 2a-iBGP:30 — BGP Nexthop-self: reduces the number of routes in the IGP]
![Slide 30 — BGP Next-hop-self](slides/2a-iBGP-30.png)

You might also encounter a configuration called **BGP Next-Hop-Self**. This is an optimization for very large networks. A large network — say, in the US — might have thousands of peering links, meaning thousands of subnets that would need to be announced and distributed inside OSPF, growing the OSPF database. To avoid this, operators use a trick: instead of preserving the original BGP next-hop of a route received from a peering link, the router replaces it with its own loopback address as the update enters the AS — since that loopback address is going to be advertised in OSPF anyway. As the update propagates over iBGP, everyone uses this same reachable address; and when the update is later sent to another AS, the next-hop is again updated to the address of the router on that outbound link. This reduces the number of prefixes carried in OSPF, improving scalability — less relevant for a small network like UCLouvain's, but important for networks with tens of thousands of routers.

### The BGP decision process

[SLIDE 2a-iBGP:31 — The BGP decision process: full ordered list of the 7 steps]

We still have to cover an important part of BGP: the **BGP decision process**, the algorithm BGP routers use to select the best path when there are multiple paths to the same destination prefix. The steps, in order:

1. Ignore routes with an unreachable BGP next-hop.
2. Prefer the route with the highest **local preference**.
3. Prefer the route with the shortest **AS path**.
4. Prefer the route with the smallest **MED** (multi-exit discriminator).
5. Prefer routes learned over an eBGP session over routes learned over an iBGP session.
6. Prefer the route with the closest next-hop.
7. Tie-breaking: prefer the route learned from the router with the lowest router ID.

[SLIDE 2a-iBGP:32 — Step 1: ignore routes with an unreachable BGP next-hop — why would this happen?]

**Step 1 — unreachable next-hop.** A BGP route's next-hop can become temporarily unreachable because BGP and OSPF do not converge at the same speed.

[SLIDE 2a-iBGP:33 — Unreachable next-hop: usually a transient issue (AS1/AS2/AS3)]
![Slide 33 — Unreachable next-hop, a transient issue](slides/2a-iBGP-33.png)

For instance, if AS3 has sent a full BGP routing table of about 1 million IPv4 routes to a small AS1, and the link between AS1 and AS3 fails, OSPF will flood a single link-state packet announcing the failure almost instantly, so the router at the far end of AS1 quickly learns the BGP next-hop (inside AS3) is unreachable. But BGP itself would need to send withdrawal messages for all 1 million routes it had previously advertised, which can take several seconds. So OSPF can be much faster than BGP at propagating information about a link failure — this is why we first discard routes whose next-hop is unreachable per the intra-domain protocol; this is usually a transient phenomenon lasting a few seconds, up to around 10 seconds.

[SLIDE 2a-iBGP:34 — Step 2: prefer highest local-pref — implementing routing policies and backup routes]

**Step 2 — local preference.** We prefer the route with the highest value of local preference. This is mainly used to implement routing policies: we always prefer customer routes over peer routes over provider routes, which we implement using local pref. In the import filter, when a BGP update enters your AS, you set the value of the local-pref attribute, and this value is then distributed inside the AS via iBGP sessions; it can be used both to implement routing policies and to support backup routes. For example, at UCLouvain we have two links to the Belnet network, one at 100 Gbps and one at 10 Gbps; the preferred one gets a higher local-pref than the backup one. Local-pref is only carried over iBGP sessions — you never send it, and never trust a received value of it, over an eBGP session; your peer will ignore whatever local-pref value you send them.

[SLIDE 2a-iBGP:35 — Exercise: BGP routes towards prefix p on all routers in AS1, local-pref=50 (via R5, from AS4) and local-pref=99 (via R6, from AS4)]
![Slide 35 — Local-pref exercise (50 via R5, 99 via R6)](slides/2a-iBGP-35.png)

**Worked example.** R5 receives a route from AS4 with local-pref 50, and it's the only route it knows, so it's the best, and R5 advertises it over iBGP to all other routers (R4, R2, R3, R1, R6). Later, R6 also receives a route from AS4, but with local-pref 99, which is higher, so R6 prefers its own external route and advertises it over iBGP to everyone. All other routers now have two candidate routes and, running the decision process, switch to the one via R6 (higher local-pref). The interesting case is R5 itself: R5 now also receives, via iBGP, the route through R6, which has a higher local-pref than R5's own external route, so R5's own external route is no longer the best — R5 switches to using the path via R6, and, having no route to advertise anymore other than the one it just learned via iBGP (which it cannot re-advertise over iBGP), R5 sends a withdrawal to all other routers for its previously-advertised external route. Once converged, everyone (including R5) uses the path via R6; R5's own external route would only be used again if the link between R6 and AS4 failed.

[SLIDE 2a-iBGP:36 — Step 3: prefer shortest AS-Path — not always a true performance indicator]

**Step 3 — AS path length.** Some operators consider a shorter AS path to be better, though this isn't always actually true, and it favors very large ASs with worldwide coverage — but this is standard practice everywhere.

[SLIDE 2a-iBGP:37 — Step 5: prefer eBGP over iBGP — motivation: hot potato routing]

**Step 5 — hot potato routing.** In an ISP network, when you transit packets for someone else, you want to get rid of the packet as quickly as possible, since the longer it stays inside your network the more it costs you to carry it. For example, if you receive a packet in New York with the choice of exiting via Washington or Los Angeles, you should exit via the closer point (Washington) rather than carry it further at your own expense — this is "hot potato routing." Concretely: prefer routes learned over eBGP sessions over routes learned over iBGP sessions.

[SLIDE 2a-iBGP:38 — Prefer customer, ...: AS1 with R1–R6, peering with AS2–AS7 and associated costs ($)]
![Slide 38 — Preferring customer routes, cost example](slides/2a-iBGP-38.png)

[SLIDE 2a-iBGP:39 — Step 6: prefer closest next-hop — motivation: hot potato routing]

**Step 6 — closest next-hop.** Combined with hot potato routing: first prefer an eBGP-learned route if available; otherwise, among iBGP-learned routes, prefer the one with the closest BGP next-hop (by IGP cost).

[SLIDE 2a-iBGP:41 — Exercise: local-pref=99 via R1, local-pref=50 via R6/AS3, R5/AS5, R4/AS2 — full topology]
![Slide 41 — Local-pref=99 exercise, full topology](slides/2a-iBGP-41.png)

**Worked example.** With local-pref 99 set at R1, all routers prefer to exit via R1 (R2 and R3 have only that route; R6, R5, R4 each have their own external route as well, but all still prefer R1 due to higher local-pref).

When the link between R1 and AS3 fails, the local-pref is now tied across the remaining eBGP entry points, so AS-path length breaks the tie: R6 prefers the shorter path via AS5, R1 and R3 route via R6, R5 and R4 keep their direct/shorter paths, and R2 routes via R4 — following the shortest AS path in each case.

If, in addition, the link between R6 and AS5 also fails: on R6, running the decision process again, local-pref is tied, and the path via AS3 is now too long compared to the (now tied) routes via R4 and R5, so R6 no longer has any external route of its own, and instead prefers to exit via one of R4 or R5 (tied cost — implementation-dependent, e.g. by router ID, or load-balanced across both in some implementations). R3 exits via R4, R1 exits via R5, following the same logic (R6 no longer offers an external route).

[SLIDE 2a-iBGP:42 — Step 4: prefer smallest MED — motivation: cold potato routing, letting a neighbour AS indicate the best peering link]

**Step 4 — MED, cold potato routing.** The idea of MED is to implement "cold potato routing" — the opposite intent of hot potato routing. Hot potato routing serves the service provider's own interest (get rid of the packet ASAP); but a customer of that provider might prefer the provider to carry the packet as close to the customer as possible before handing it off. This is achieved with the MED: we prefer the route with the smallest MED value.

[SLIDE 2a-iBGP:43 — Exercise: BGP routes towards prefix p, MED=50 (via R5) vs. MED=99 (via R6)]
![Slide 43 — MED exercise (50 via R5, 99 via R6)](slides/2a-iBGP-43.png)

The route with the smaller MED (via R5) wins; R6 does not advertise its own route over iBGP, and everybody exits via R5.

Usually, operators don't use static MED values — instead, they set the MED to reflect the IGP cost to reach the BGP next-hop inside their own network.

[SLIDE 2a-iBGP:44 — Exercise: MED=IGP cost, AS2 IGP=7, AS3 IGP=2 (per-router MED values based on internal IGP distance)]
![Slide 44 — MED exercise using IGP cost](slides/2a-iBGP-44.png)

For instance, AS4 might advertise MED 0 from its router closest to the next-hop, and MED 2 from a router two IGP hops away; AS3 similarly advertises MED 0 and MED 3 from its two routers. Since the MED reflects a provider-internal IGP cost, and different providers use different metrics, **MED values can only be compared between routes that come from the same neighboring AS** — never across different ASs.

**Worked example.** Starting with R4's route from AS4 (MED 2) as the only route, it's distributed everywhere and used by default; when R5's route from AS4 (MED 0, lower) becomes available, it's directly comparable (same AS) and wins, so R4's route is withdrawn — only the route via R5 (for AS4) remains. Similarly for AS3: starting from R1 (MED 7), once R6's route (MED 0) becomes available, it wins since they're comparable (both from AS3). We're now left with two non-comparable candidates — the best route via R6 (from AS3) and the best route via R5 (from AS4) — same AS-path length, MED not comparable across ASs, so we fall through to hot-potato routing: R4 exits via R5 (its own eBGP route wins over anything from iBGP), R3 and R1 exit via R6, and R2 (with only iBGP-learned routes on both sides) picks based on the next tie-break step (router ID) since both R6 and R5 have equal IGP cost from R2 — noting that if a router could load-balance across genuinely equal-cost paths, it shouldn't here, since the two paths are not truly equivalent in this scenario.

[SLIDE 2a-iBGP:45 — Step 7: tie-breaking — prefer lowest router ID; note on BGP Multipath load balancing]

### eBGP vs. iBGP: rules to remember

[SLIDE 2a-iBGP:46 — Differences between iBGP and eBGP: which routes are advertised over each]

There is an important distinction between the behavior of eBGP and iBGP sessions:

- Over an **eBGP session**, a router always advertises its single best route (at most one route per prefix, never two), subject to the export filter — some routes may simply be blocked by the export filter (e.g. certain routes are not advertised to a peer or to a provider).
- Over an **iBGP session**, a router always advertises its best route to each destination prefix, provided that route was learned over an *eBGP* session. Crucially: **a router never re-advertises, over an iBGP session, a route that it learned over another iBGP session.** This is because the network is a full mesh — every BGP router already receives all external routes directly, so re-advertising a route learned via iBGP would be redundant and, if the next-hop were changed, could create loops. This is a common mistake that many students make: assuming that re-distributing a route learned via iBGP is somehow "more thorough" — it is not, and must not be done.

[SLIDE 2a-iBGP:47 — Differences between iBGP and eBGP: which filters are used over each]

For all eBGP sessions, we use import and export filters — this is a huge part of BGP configuration, and you will work on this with Anthony in the lab, building filters with substantial complexity, as in real service providers. **For iBGP sessions, there are no filters** — don't configure filters on iBGP sessions. Even though BGP implementations allow filters anywhere ("BGP is like a Swiss army knife"), and some operators do configure filters on iBGP sessions, this is bad practice and puts you in a difficult situation — don't do it.

[SLIDE 2a-iBGP:49 — Differences between iBGP and eBGP: attributes carried — Prefix, AS Path, Local-pref, MED, Nexthop]

Summary of BGP attributes and their scope:

- **Prefix** — carried in both iBGP and eBGP messages.
- **AS path** — carried in both; but it is only updated when a BGP update *leaves* an AS, never when it enters one.
- **Local preference** — purely local/internal: set in the import filter when a route enters your AS from an eBGP session, then distributed inside the AS via iBGP. Never sent over an eBGP session — and any local-pref value received from a peer over eBGP is ignored.
- **MED** — set by your peer when they advertise a route to you, and distributed further over iBGP inside your AS, but never forwarded onward to another AS as-is. If you want to signal a MED to another AS, you compute your own MED based on the cost to reach your own next-hop, rather than propagating what you received.
- **Next-hop** — part of both iBGP and eBGP messages; updated only when a BGP message is sent over an eBGP session (except with BGP Next-Hop-Self).

Next week, we will look at what happens when the iBGP full mesh is *not* actually a full mesh, and why maintaining a full mesh is so important.

[SLIDE 2a-iBGP:53 — Conclusion: BGP depends on the IGP, eBGP/iBGP play different roles, the BGP decision process, hot vs. cold potato routing]

[SLIDE 2a-iBGP:54 — Reading list: CNP3 1st edition BGP section; J. Park et al., "BGP Route Reflection Revisited"; vendor documentation]

---

## Wrap-up

Tomorrow you have a lab session in the Intel room with Anthony Duran, who has already sent you a mail explaining the software you need to install — if you cannot install it on your own laptop, it will also be available on the Intel room machines. Make sure you can solve the practical setup issues tomorrow so you're ready for the labs. We will spend five or six weeks training on configuring the basic stuff to build good habits configuring routers, and after that you will do an individual project, which will be announced later once you have enough knowledge.

See you next week.
