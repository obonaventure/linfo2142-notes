# Lesson 03 — Supporting Segment Routing with MPLS

Continuation of the Segment Routing lesson (slides 58–68 of `4-SR.pptx`), covering
how Segment Routing is implemented on top of MPLS forwarding.

[SLIDE 4-SR:58 — Agenda: the Segment Routing Architecture, MultiProtocol Label
Switching (MPLS), Supporting SR with MPLS]

Now that we have seen the basics of segment routing and the basics of
multiprotocol label switching, we have to see how we can support segment
routing using MPLS. This turns out to be fairly simple.

[SLIDE 4-SR:59 — Segment Routing with MPLS: principles]

The first principle is that we use a link-state routing protocol (OSPF or
ISIS) to distribute the segment IDs to all the routers in the network. All
the routers agree on what is called the **Segment Routing Global Block
(SRGB)**, which maps SIDs to MPLS labels. Once we know the SID, we convert it
into an MPLS label for the corresponding router:

```
label = SRGB_base + SID
```

On many commercial routers, the SRGB base is 16000, with the range
16000–23999, so up to 8000 routers can be supported in the network. If more
are needed, routers can be configured with a larger range — MPLS has one
million labels available, so there is plenty of space.

[SLIDE 4-SR:60 — Prefix-SID with MPLS: principle]

Each router announces a prefix SID for its loopback address in link-state
routing, and the label is again derived from the SRGB base. Each router then
installs a forwarding entry along the shortest path towards each prefix SID
that has been distributed — this is just a consequence of ordinary
shortest-path IGP computation, nothing new.

[SLIDE 4-SR:61 — Prefix SID with MPLS — example reaching router 8]

![Prefix SID with MPLS — reaching router 8](slides/4-SR-61.png)

As an example, assume we want to reach router 8. Router 8 advertises its SID
in OSPF so that all routers know the shortest path to reach it. Each router
then builds the MPLS forwarding entry needed to realize that path. Since
router 8's SID is 8 and the SRGB base is 16000, the corresponding label is
16008. On R6, the entry for label 16008 points towards R1 (via R5); when an
IP packet first enters the network (e.g. on R5), the router performs a
**push** operation, adding the MPLS label.

[SLIDE 4-SR:62 — Prefix SID with MPLS — reaching routers 6 and 3]

![Prefix SID with MPLS — reaching routers 6 and 3](slides/4-SR-62.png)

Extending the example, label 16006 (router 6) and label 16003 (router 3) can
also be realized. On router 6, the entry for 16006 is a **pop** operation,
because the packet has reached its destination (router 6 itself) and the
label can simply be removed. For 16003, equal-cost multipath (ECMP) is used:
on R6 the path to router 3 can go via R2 or via R4, and on R1 similarly via
R5 and R2 (or in one case directly), depending on topology. Segment routing
naturally supports ECMP along the shortest path.

[SLIDE 4-SR:63 — SR with MPLS and penultimate hop popping]

One refinement is needed. If router 6 receives a packet with its own label,
it is not necessarily interesting for router 6 to remove the label itself
before looking at the packet — instead, the *neighbour* router can remove
the label just before forwarding the packet to router 6. This is called
**penultimate hop popping (PHP)**: a router can request that its neighbours
pop the label before the packet reaches it, by setting one bit in the
link-state advertisement for its SID.

[SLIDE 4-SR:64 — Prefix SID with MPLS and penultimate hop popping]

![Prefix SID with MPLS and penultimate hop popping](slides/4-SR-64.png)

For example, when router 8 announces its loopback address and requests PHP,
its direct neighbours (R7 and R6) will pop the label 16008 before sending
the (now unlabeled) IP packet to router 8. This way router 8 sees the IP
packet directly, without having to process the MPLS label itself, which
makes forwarding faster.

[SLIDE 4-SR:65 — R6's FIB with penultimate hop popping]

![R6's FIB with penultimate hop popping](slides/4-SR-65.png)

It is possible to mix routers that use PHP and routers that don't — for
instance, routers with an even SID might use PHP while others don't. This
lets routers from different vendors with different preferences coexist; it's
not critical for correctness, but it does matter for forwarding performance.

[SLIDE 4-SR:66 — Adjacency SID with MPLS: principle]

We also need **adjacency SIDs**, used to force a packet to be forwarded over
a specific link (discussed previously). Each router allocates one adjacency
SID per link, outside the SRGB range, and announces it in link-state
routing — but a router only installs the forwarding entry for its *own*
adjacency SIDs, not those of other routers, since only it needs to know how
to realize that specific link. The associated FIB operation is always a
**pop**, since this information is never meant to be revealed to other
routers.

[SLIDE 4-SR:67 — R6's FIB with penultimate hop popping and adjacency SIDs]

![R6's FIB with penultimate hop popping and adjacency SIDs](slides/4-SR-67.png)

Example on R6: adjacency SIDs in the 20000 range are allocated per outgoing
link — e.g. 20001 for the link to R5, 20002 to R2, 20003 to R4, 20004 to R8.
On receiving a packet with one of these labels, the router simply forwards
it over the corresponding link and pops the label, revealing the next label
underneath (if any) to be processed by the next router on the path.

[SLIDE 4-SR:68 — Conclusion]

Segment routing is a modern realization of source routing with equal-cost
multipath support, giving a lot of flexibility — which will be explored
further when we look at combining segment routing with BGP, and later with
traffic engineering and fast reroute. MPLS makes this efficient from a
forwarding viewpoint (hardware can be optimized, and labels are short), and
it greatly simplifies the control plane compared to the LDP and RSVP-TE
protocols historically used by ISP networks: with segment routing, routers
only need to run OSPF or ISIS, and the paths with equal-cost multipath come
for free.
