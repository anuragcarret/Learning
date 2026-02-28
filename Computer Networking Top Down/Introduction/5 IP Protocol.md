# IP Routing: Step 2 — Explained From First Principles

## The Core Problem Routing Solves

You have a packet at `192.168.1.10` that needs to reach `142.250.80.46` (Google).

Between them: millions of routers, thousands of networks, no central controller. Nobody has a complete map. Yet the packet finds its way in ~20ms.

How?

---

## The Key Insight: Routing is Like Asking Locals for Directions

No single person knows how to get from your house in Bengaluru to a specific street in Tokyo. But:

- A local knows: "go to the highway"
- The highway toll booth knows: "take exit 47 toward the airport"
- The airport knows: "board flight to Tokyo"
- Tokyo locals take over from there

**Every node makes one local decision. The packet navigates globally through chained local decisions.**

This is exactly how IP routing works.

---

## What a Routing Table Actually Is

Every router (and your laptop) has a routing table. It's just a list of rules:

```
"If destination IP matches this prefix → send out this interface toward this next-hop"
```

Your laptop's routing table right now (conceptually):

```
Destination         Subnet Mask       Next Hop          Interface
─────────────────────────────────────────────────────────────────
192.168.1.0         /24 (255.255.255.0)  — (direct)     eth0      ← your LAN
0.0.0.0             /0  (0.0.0.0)        192.168.1.1    eth0      ← everything else → router
127.0.0.0           /8                   — (loopback)   lo
```

The `0.0.0.0/0` entry is the **default route** — "if nothing else matches, send to my router (192.168.1.1)." This is the exit ramp out of your local network.

### Longest Prefix Match — The One Rule That Makes Routing Work

When multiple rules could match, routers pick the **most specific one** (longest matching prefix).

```
Packet destined for: 192.168.1.45

Rule 1: 0.0.0.0/0      → matches (0 bits match)
Rule 2: 192.168.0.0/16 → matches (16 bits match)
Rule 3: 192.168.1.0/24 → matches (24 bits match)  ← WINNER

Most specific = longest prefix = this wins
```

This is how routers can have billions of routes but always make an unambiguous decision: pick the most specific match.

---

## Concrete Example: Your Laptop → Google (142.250.80.46)

Let's trace every hop with real routing decisions.

### The Setup

```
Your Laptop          Home Router       ISP Router        Google's Router     Google Server
192.168.1.10    →   192.168.1.1   →   203.0.113.1   →   142.250.80.1    →   142.250.80.46
                    (also has           (also has
                    203.0.113.2)        72.14.192.1)
```

---

### Hop 0: Your Laptop Makes the First Decision

Your browser wants to reach `142.250.80.46`.

Your laptop checks its routing table:

```
Is 142.250.80.46 in my LAN (192.168.1.0/24)?
  → 142.250.80.46 in range 192.168.1.0–192.168.1.255?
  → NO

Does any specific route match?
  → NO

Default route: send to 192.168.1.1 (my home router)
```

Your laptop doesn't know how to reach Google. It just knows: _"send it to the gateway, it'll figure it out."_

Your laptop then wraps the IP packet in an Ethernet frame:

```
IP packet:
  Src IP:  192.168.1.10
  Dst IP:  142.250.80.46     ← NEVER changes the entire journey
  TTL:     64
  Payload: [TCP segment with HTTP data]

Ethernet frame (for this hop only):
  Src MAC: your laptop's MAC
  Dst MAC: home router's MAC  ← ARP was used to find this
```

**Key:** IP destination is Google's IP. Ethernet destination is the router's MAC. These are two different layers solving two different problems.

---

### Hop 1: Home Router

The home router receives the Ethernet frame. It:

1. Strips the Ethernet frame (Layer 2 job done)
2. Reads the IP header: destination = `142.250.80.46`
3. Decrements TTL: 64 → 63
4. Checks its routing table:

```
Home router's routing table:
  192.168.1.0/24   → direct (LAN interface)
  0.0.0.0/0        → 203.0.113.1 (ISP's router)  ← default route

142.250.80.46 doesn't match 192.168.1.0/24
Default route matches → send to 203.0.113.1 (ISP)
```

Router builds a **new** Ethernet frame for the next hop:

```
IP packet: UNCHANGED (same src/dst IP, TTL is now 63)

New Ethernet frame:
  Src MAC: home router's WAN MAC
  Dst MAC: ISP router's MAC
```

The IP packet is identical. The Ethernet frame is completely new.

---

### Hop 2: ISP Router (the real routing begins)

ISP routers don't use default routes for everything — they have **actual routing tables** with hundreds of thousands of entries learned via BGP (Border Gateway Protocol).

```
ISP router's routing table (simplified):
  192.168.0.0/16    → [internal]
  142.250.0.0/15    → next-hop: 72.14.192.1 (Google's peering point)
  172.217.0.0/16    → next-hop: 72.14.192.1
  ...hundreds of thousands more entries...
  0.0.0.0/0         → [upstream provider]

142.250.80.46 matches 142.250.0.0/15 (15 bits)
→ Send toward 72.14.192.1 (Google's network edge)
```

TTL: 63 → 62. New Ethernet frame built. IP unchanged.

**How did the ISP know that `142.250.0.0/15` is reachable via Google?**

BGP — Google's routers _advertised_ this prefix to ISPs: _"I own 142.250.0.0/15, send those packets to me."_ ISPs believe them and install that route. This is how the internet's routing table gets built — not by any central authority, but by autonomous systems announcing their address space to their neighbors.

---

### Hop 3–N: Transit Routers (the middle of the internet)

There may be 5–15 more hops through backbone routers. Each one:

```
Receive frame → strip Ethernet → read IP destination
→ longest prefix match in routing table
→ decrement TTL
→ build new Ethernet frame for next hop
→ transmit
```

None of them look at:

- TCP port numbers
- HTTP content
- Whether this is part of a session or a new connection
- What came before this packet

**Each packet is completely self-contained.** A router that sees packet #1 of your HTTP request has no idea packet #2 is coming. It just forwards based on destination IP.

---

### Final Hop: Google's Edge Router

```
Google's routing table:
  142.250.80.0/24  → direct (this is OUR subnet)

142.250.80.46 is in 142.250.80.0/24
→ Direct delivery, find MAC via ARP
→ Deliver to server at 142.250.80.46
```

The server finally receives the IP packet, passes it up through TCP → HTTP → your request is served.

---

## The TTL Mechanism: Preventing Routing Loops

What if two routers have misconfigured tables and point at each other?

```
Router A: "142.250.80.46? → send to Router B"
Router B: "142.250.80.46? → send to Router A"
```

Without TTL, the packet bounces forever. With TTL:

```
TTL starts at 64 (Linux default) or 128 (Windows default)

Each router: TTL = TTL - 1

If TTL reaches 0:
  Router DISCARDS the packet
  Sends ICMP "Time Exceeded" message back to source
  → This is how traceroute works
```

### Traceroute Exploits TTL to Map the Path

```
traceroute google.com

Send packet with TTL=1  → Router 1 drops it → "Time Exceeded" from 192.168.1.1
Send packet with TTL=2  → Router 2 drops it → "Time Exceeded" from 203.0.113.1
Send packet with TTL=3  → Router 3 drops it → "Time Exceeded" from 72.14.192.1
...
Send packet with TTL=N  → Reaches Google   → Response from 142.250.80.46
```

You've just mapped every hop between you and Google — by deliberately triggering TTL exhaustion at each router in sequence.

---

## Why Packets Can Take Different Paths

```
Your request = 3 TCP segments = 3 IP packets

Packet 1: goes via Frankfurt → New York → Google
Packet 2: goes via London   → New York → Google
Packet 3: goes via Frankfurt → Chicago  → Google
```

This happens because:

- Routers make independent decisions per packet
- BGP routes can change between packets (link goes down, cost changes)
- Load balancers at routers split traffic across equal-cost paths (ECMP)
- No packet knows about any other packet

**TCP doesn't care.** Sequence numbers let TCP reorder them when they arrive. This is the genius of separating routing (IP's job) from ordering (TCP's job).

---

## The Routing Table Is Not Static: How Routes Are Learned

### Within a network (IGP — Internal Gateway Protocols)

```
OSPF / IS-IS:
  Every router floods its link costs to all other routers
  Each router independently computes the shortest path (Dijkstra's algorithm)
  Result: every router has a consistent view of the entire internal network

  Router A knows: "to reach subnet X, cost via B=5, via C=8 → use B"
```

### Between networks (EGP — BGP)

```
BGP (Border Gateway Protocol):
  Google announces: "I own 142.250.0.0/15, reach me via this AS path"
  Comcast hears it, installs the route, re-announces to its peers
  Your ISP hears it from Comcast, installs the route

  This is called "route propagation" — takes seconds to minutes
  When Google adds a new subnet, the whole internet learns it via BGP
```

The internet's routing table has ~950,000 IPv4 prefixes today. Every major router holds all of them in memory (the "full BGP table") and does longest-prefix-match lookups in hardware at line rate (millions of packets/second).

---

## The Three Facts That Make Routing Scalable

**1. Hierarchical addressing enables aggregation**

```
Instead of advertising:
  142.250.80.0/24
  142.250.81.0/24
  142.250.82.0/24
  ... (256 routes)

Google advertises ONE route:
  142.250.0.0/15  ← covers all of them

Every router in the world has 1 entry instead of 256.
This is called "route aggregation" or "supernetting."
```

**2. No router needs to know the full path**

A router in Germany doesn't know the route from New York to Google. It just knows the next hop toward Google. The next router figures out the hop after that. Globally optimal paths emerge from locally optimal decisions.

**3. Failure is handled locally**

```
A link goes down between Chicago and New York:
  Routers detect it (link state change)
  OSPF/BGP reconverges in seconds
  New routes bypass the failed link
  
The endpoints (your laptop, Google's server) never know this happened
TCP might see slightly higher latency for a second
Then everything continues normally
```

---

## What IP Deliberately Does NOT Do

This is as important as what it does:

```
IP does NOT:              Because:
───────────────────────────────────────────────────────────
Track connections         Routers would need state → can't scale
Guarantee delivery        Retry logic at endpoints is cheaper
Guarantee ordering        Reordering at endpoints (TCP's job)
Check payload content     Privacy, speed, neutrality
Reserve bandwidth         Best-effort keeps routers simple
Know about ports          That's above IP's abstraction boundary
```

Every one of these "failures" is a deliberate design choice. Pushing complexity to the edges keeps the core network simple, fast, and evolvable.

---

## The Complete Mental Model

```
ROUTING IN ONE SENTENCE:
"Each router makes one local decision — longest prefix match →
 forward to next hop — completely unaware of what came before
 or after, until the packet reaches the machine that owns the
 destination IP."

THE INVARIANT:
  Src IP and Dst IP: never change across the entire journey
  TTL: decremented at every hop
  Ethernet frame: rebuilt completely at every hop
  TCP/HTTP content: never touched by any router
```

That's the entire system. Billions of packets per second, across millions of routers, coordinated by nothing more than a routing table lookup and a longest-prefix-match rule at each hop.