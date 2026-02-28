
# How Large Data Travels: OS Level + UDP vs TCP

## Start From Zero: The Fundamental Mismatch

Here's the tension that needs resolving:

```
Your application thinks in:        "Send this 5MB HTML page"
                                    one logical chunk

Physical network thinks in:        "I can move ~1460 bytes at a time"
                                    tiny fixed-size chunks

Someone has to bridge this gap.
That someone is the OS kernel.
```

This isn't a TCP problem. It isn't even a networking problem. It's a **systems design problem** — how do you make a constrained physical reality invisible to the application above it?

---

## Why Does a Size Limit Exist At All?

Before solving it, understand _why_ packets have a size limit.

### The MTU (Maximum Transmission Unit)

Every physical medium has a maximum frame size it can carry:

```
Ethernet:          1500 bytes  (set in 1980, based on collision detection timing)
Wi-Fi (802.11):    2304 bytes  (but usually limited to 1500 for Ethernet compat)
Fiber (jumbo):     9000 bytes  (jumbo frames, data centers)
PPPoE (DSL):       1492 bytes  (8 bytes eaten by PPPoE header)
```

**Why 1500 bytes for Ethernet specifically?**

In 1980, Ethernet used CSMA/CD — if two devices transmitted simultaneously, they'd detect a collision and retry. For collision detection to work, a frame had to be on the wire long enough that any sender could detect another sender's signal before finishing. At 10Mbps on a 500m cable, this meant a minimum frame size. The maximum was set at 1500 bytes as a balance between:

```
Too small → lots of overhead (header/data ratio bad)
Too large → one bad bit corrupts a large chunk, more retransmission cost
            also one sender monopolizes the wire for too long
1500 bytes → sweet spot for 1980s hardware
```

We're stuck with 1500 bytes in 2024 because changing it would break compatibility across billions of devices.

### The MSS (Maximum Segment Size)

If MTU is 1500 bytes (Ethernet limit), and IP header takes 20 bytes, TCP header takes 20 bytes:

```
MTU:              1500 bytes
- IP header:       -20 bytes
- TCP header:      -20 bytes
─────────────────────────────
MSS:              1460 bytes   ← maximum TCP payload per segment
```

So TCP can carry at most **1460 bytes of actual application data** per segment. Your 5MB response needs:

```
5,000,000 bytes ÷ 1460 bytes/segment = ~3,425 segments
```

3,425 separate IP packets, each independently routed, potentially taking different paths, arriving out of order — reassembled perfectly on the other side. Here's how.

---

## The OS Kernel: The Bridge Between Application and Network

This is the part nobody explains clearly. Your application doesn't touch the network directly. The kernel mediates everything.

### The Memory Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     USER SPACE                              │
│                                                             │
│   Your Application (nginx, Chrome, Python script)          │
│   Works with:  large buffers, file descriptors, strings     │
│   Memory:      virtual addresses, malloc'd heap             │
│                                                             │
├─────────────────────── syscall boundary ────────────────────┤
│                                                             │
│                    KERNEL SPACE                             │
│                                                             │
│   Socket layer     → protocol-independent interface         │
│   TCP/IP stack     → segmentation, reassembly, state        │
│   Network driver   → hardware-specific transmission         │
│   NIC (hardware)   → actual DMA, signal transmission        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

Application code **cannot** directly access network hardware. It makes system calls. The kernel handles everything below the syscall boundary.

### What Happens When nginx Calls `send()`

```c
// nginx has built the HTTP response in memory
char *response = "HTTP/1.1 200 OK\r\n...5MB of HTML...";
int bytes = 5_000_000;

// This ONE call crosses the syscall boundary
send(socket_fd, response, bytes, 0);
```

From the application's view: one call, one buffer, done.

From the kernel's view: enormous amount of work begins.

---

## The Journey Through the Kernel: Step by Step

### Step 1: Syscall Entry — Crossing Into Kernel Space

```
Application calls send()
CPU switches from user mode → kernel mode
  (privilege level change, different memory map)

Kernel receives:
  - socket file descriptor (which connection is this?)
  - pointer to data buffer (where is the data?)
  - length (how many bytes?)
```

### Step 2: Socket Send Buffer — The First Queue

The kernel doesn't immediately transmit. It copies data into the **socket send buffer** (also called `sk_buff` in Linux):

```
Application's memory:
[──────────────5MB of HTML──────────────]
        ↓  kernel copies
Socket send buffer (kernel memory):
[──────────────5MB of HTML──────────────]
  ↑ sk_buff_head                sk_buff_tail ↑

Default send buffer size: 87,380 bytes (tunable via SO_SNDBUF)
```

**Why copy?** The application might modify or free its buffer immediately after `send()` returns. The kernel needs its own copy to retransmit if packets are lost.

**What if the send buffer is full?**

```
Application is sending faster than network can drain the buffer:
  send() blocks (suspends the thread)
  OR returns EAGAIN if socket is non-blocking

Application resumes when buffer drains enough
This is how backpressure propagates up to the application
```

The `send()` call returns as soon as data is in the kernel buffer — **not** when it's delivered to the other side. This is a critical distinction.

### Step 3: TCP Segmentation Engine

Now the TCP layer takes over. It reads from the send buffer and cuts it into MSS-sized chunks:

```
Send buffer contains 5,000,000 bytes
TCP's current state:
  cwnd = 10 MSS (congestion window, can have 10 segments in flight)
  receiver_window = 65535 bytes (receiver said so in last ACK)
  
Effective window = min(cwnd × MSS, receiver_window)
               = min(14600, 65535) = 14600 bytes

TCP can send up to 14600 bytes right now (10 segments)

Segment 1: bytes[0:1460]    SEQ=1001
Segment 2: bytes[1460:2920] SEQ=2461
...
Segment 10: bytes[13140:14600] SEQ=14141

TCP stops here. Waits for ACKs before sending more.
```

For each segment, TCP builds a header:

```
TCP Header construction (20 bytes):
  Src port:  443
  Dst port:  54321
  SEQ:       1001        ← position of this chunk in the byte stream
  ACK:       8001        ← confirming we received client's bytes up to 8000
  Flags:     ACK, PSH    ← PSH tells receiver: give to app immediately
  Window:    65535        ← our receive buffer availability
  Checksum:  [computed over header + data]
```

### Step 4: IP Layer — Adding Routing Information

Each TCP segment gets wrapped in an IP packet:

```
IP Header construction (20 bytes):
  Version:   4 (IPv4)
  IHL:       5 (header length in 32-bit words)
  TOS:       0 (type of service / DSCP for QoS)
  Length:    1500 (20 IP + 20 TCP + 1460 data)
  ID:        47291 (for fragment reassembly if needed)
  Flags:     DF (Don't Fragment — we want PMTUD to work)
  TTL:       64
  Protocol:  6 (TCP)
  Src IP:    142.250.80.46
  Dst IP:    192.168.1.10
  Checksum:  [computed]
```

**The DF (Don't Fragment) flag:**

With DF set, if a router encounters a link with a smaller MTU, instead of fragmenting, it drops the packet and sends back an ICMP "Fragmentation Needed" message. TCP uses this for Path MTU Discovery — shrinking its MSS to fit the smallest link on the path.

### Step 5: The sk_buff — Linux's Core Data Structure

In Linux, every packet in flight is represented by a `sk_buff` (socket buffer) structure. Understanding this is key to understanding zero-copy and performance:

```c
struct sk_buff {
    // Pointers into a shared memory region
    unsigned char *head;     // start of allocated buffer
    unsigned char *data;     // start of actual packet data
    unsigned char *tail;     // end of packet data
    unsigned char *end;      // end of allocated buffer
    
    // Metadata
    __u32 len;               // total length of data
    __u16 protocol;          // Ethernet type (IP=0x0800)
    struct net_device *dev;  // which NIC to use
    
    // Headers (pointers into the buffer, not copies)
    struct tcphdr *th;       // TCP header pointer
    struct iphdr  *iph;      // IP header pointer
    struct ethhdr *mac;      // Ethernet header pointer
}
```

**The clever part — headers are prepended, not copied:**

```
Buffer in memory:
[   head   ][eth header][ip header][tcp header][   data   ][   end   ]
             ↑mac        ↑iph       ↑th         ↑data

Each layer adds its header by moving the `data` pointer LEFT
and writing into the space before it.
No copying of the payload. Just pointer manipulation.

Layer 5 (App):              [   payload   ]
Layer 4 (TCP):    [tcp hdr ][   payload   ]
Layer 3 (IP):  [ip hdr][tcp hdr][payload ]
Layer 2 (ETH):[eth][ip hdr][tcp hdr][data]
```

This is why Linux networking is fast — the payload bytes are never copied as headers are added. Only the headers are written into pre-allocated space.

### Step 6: NIC Driver and DMA

The IP packet is ready. Now it needs to physically leave the machine.

```
Kernel calls driver:  dev_queue_xmit(skb)
Driver places sk_buff pointer into TX ring buffer:

TX Ring Buffer (circular queue in memory):
[skb_ptr_1][skb_ptr_2][skb_ptr_3][────empty────]
 ↑ NIC reading here              ↑ kernel writing here

NIC uses DMA (Direct Memory Access):
  NIC reads sk_buff directly from RAM
  WITHOUT involving the CPU
  CPU is free to do other work

NIC transmits:
  Converts bytes → electrical/radio/optical signals
  Adds Ethernet preamble, CRC
  Puts bits on wire
```

**DMA is critical for performance.** Without it, the CPU would have to copy every byte to the NIC manually — saturating the CPU just for networking. With DMA, the NIC fetches data directly from RAM, CPU is involved only to set up the transfer.

### Step 7: On the Receiving Side — Reassembly

The server sent 3,425 segments. Your browser receives them. Here's what the kernel does:

```
NIC receives frame → DMA into kernel memory → interrupt CPU

Interrupt handler runs:
  Ethernet layer: check CRC, strip header, identify protocol (IP)
  IP layer: check checksum, verify dst IP = mine, identify protocol (TCP)
  TCP layer: 
    check checksum
    look up (src_ip, src_port, dst_ip, dst_port) → find socket
    check SEQ number: is this the next expected byte?
```

**The receive buffer and reordering:**

```
TCP Receive Buffer (per socket):
  A byte-indexed buffer, indexed by sequence number

Segment arrives with SEQ=44201 (we expected SEQ=42741):
  Out of order! Store it in buffer at position 44201
  Don't deliver to application yet
  Send duplicate ACK: "still waiting for 42741"

Segment arrives with SEQ=42741:
  In order! Copy to position 42741
  Now buffer is contiguous from 42741 to 45660
  Deliver all of it to application
  Send ACK: 45661
```

The application calls `recv()` and gets data from this buffer:

```
recv(socket_fd, buffer, 4096, 0)
  → kernel copies 4096 bytes from socket recv buffer to app buffer
  → returns 4096 (bytes read)

Application calls recv() again and again until all 5MB consumed
```

**The application never sees segments.** It just reads a continuous stream of bytes. The segmentation and reassembly is completely invisible.

---

## The Complete OS-Level Picture

```
SERVER SIDE                              CLIENT SIDE
────────────────                         ────────────────
nginx: send(fd, 5MB, ...)                app: recv(fd, buf, 4096)
  │                                            ↑
  ↓                                            │
Socket send buffer                       Socket recv buffer
[─────────5MB──────]                     [ACK'd & in-order bytes]
  │                                            ↑
  ↓                                            │
TCP segmentation                         TCP reassembly
5MB → 3425 segments                      segments → byte stream
  │                                            ↑
  ↓                                            │
IP packetization                         IP delivery
add src/dst IP headers                   verify, strip headers
  │                                            ↑
  ↓                                            │
Ethernet framing                         Ethernet reception
add src/dst MAC                          verify CRC, strip frame
  │                                            ↑
  ↓                                            │
DMA → NIC → wire ─────────────────────► NIC → DMA → interrupt
```

From nginx's perspective: one `send()` call. From Chrome's perspective: many `recv()` calls reading a stream. Everything in between: invisible kernel machinery.

---

## UDP: What Happens When You Remove All of That

Now that you deeply understand what TCP does, UDP is easy to understand — **it's TCP with every mechanism removed.**

### What UDP Keeps

```
UDP Header (8 bytes — vs TCP's 20):
  ┌─────────────────────┬───────────────────────┐
  │   Source Port (16)  │  Destination Port (16) │
  ├─────────────────────┼───────────────────────┤
  │     Length (16)     │     Checksum (16)      │
  └─────────────────────┴───────────────────────┘
  
That's it. 4 fields. 8 bytes. Done.
```

UDP keeps only:

- **Port numbers** — still need process demultiplexing
- **Checksum** — detect corruption (optional in IPv4, mandatory in IPv6)
- **Length** — how big is this datagram

### What UDP Removes and Why Each Removal Matters

**No connection establishment:**

```
TCP: 3-way handshake before any data → 1.5× RTT overhead
     (100ms RTT = 150ms before first byte of data)

UDP: send immediately
     (100ms RTT = first byte arrives in 100ms)

For DNS: you want a hostname resolved in <50ms
  TCP: SYN → SYN-ACK → ACK → query → response = 4 round trips
  UDP: query → response = 1 round trip
  UDP is literally 4× faster for one-shot queries
```

**No sequence numbers:**

```
UDP datagrams arrive in whatever order they arrive.
Application receives them in arrival order — which may differ from send order.

If you send: [frame 1][frame 2][frame 3] in a video stream
You might receive: [frame 2][frame 1][frame 3]

Application must handle this — or not care (old frames just get dropped)
```

**No retransmission:**

```
UDP datagram lost → gone forever
Nobody retransmits it
No duplicate ACK logic
No timeout detection

For live video: retransmitting a 100ms-old video frame is USELESS
  by the time it arrives, we've already moved on
  better to just show a glitch and continue
  
For DNS: if query is lost, application retries at its own pace
  (DNS clients retry after ~500ms, try different servers)
```

**No flow control:**

```
TCP: receiver's window prevents sender from overwhelming receiver
UDP: sender can send at any speed, any volume

Consequence: UDP can congest the network without backing off
  This is why UDP-based apps must implement their own rate control
  (QUIC does this; raw video streamers often don't)
  
Also consequence: UDP can saturate your bandwidth instantly
  BitTorrent, DDoS amplification attacks use UDP exactly for this
```

**No congestion control:**

```
TCP: detects network congestion (dropped packets) → backs off
     All TCP flows share bandwidth "fairly" via AIMD

UDP: sends at constant rate regardless of network state
     During congestion: UDP flows keep sending, TCP flows back off
     UDP "wins" bandwidth at expense of TCP connections
     
This is why UDP-based streaming can feel smooth while your
web browsing (TCP) degrades — UDP doesn't yield.
```

**No ordering guarantee:**

```
TCP: byte stream — recv() gives you bytes in exact send order
UDP: message-based — recvfrom() gives you one datagram at a time
     in whatever order it arrived
     
This is actually an advantage sometimes:
  Messages are preserved as discrete units
  No "receiver reads half a message" problem
  No head-of-line blocking
```

### UDP's Mental Model

```
TCP is like a phone call:
  Establish connection
  Speak, other side confirms they heard
  Everything arrives in order
  Call ends with proper goodbye
  Overhead: call setup, confirmation, goodbye

UDP is like shouting across a room:
  Just shout
  Maybe they heard, maybe not
  Multiple shouts may arrive in different order
  No confirmation
  Overhead: none
```

---

## When UDP Wins Over TCP: The Decision Framework

The question is never "TCP or UDP by default." The question is: **what does your application need?**

### Case 1: DNS — One Question, One Answer

```
Query:    "What is the IP for google.com?" (40 bytes)
Response: "142.250.80.46" (60 bytes)

With TCP:
  SYN → SYN-ACK → ACK → query → response → FIN = 3 RTTs minimum
  For a 1ms LAN query: 3ms overhead + actual latency

With UDP:
  query → response = 1 RTT
  If no response in 500ms: retry
  Much simpler, much faster

UDP wins: single datagram request-response where
          retrying the whole thing is cheaper than TCP handshake
```

### Case 2: Live Video / Audio (Zoom, WebRTC)

```
Sending 30fps video. Each frame = ~15KB.
Frame arrives 200ms late → it's useless (you're already 6 frames ahead)

With TCP:
  Frame 42 is lost → TCP retransmits → arrives 200ms late
  TCP holds back frames 43-60 (in order delivery) while waiting for 42
  HEAD-OF-LINE BLOCKING
  All 18 frames delayed because of one lost packet
  Video freezes for 200ms

With UDP:
  Frame 42 is lost → application just skips it
  Frames 43-60 delivered immediately
  Single glitch, no freeze
  
UDP wins: freshness > completeness
          a glitch is better than a freeze
```

### Case 3: Online Games

```
Player position update: "I am at x=452, y=891, facing north"
Sent 60 times per second (every 16ms)

With TCP:
  Position update 1 lost → TCP retransmits → takes 50ms
  TCP holds back updates 2-4 while waiting for retransmit
  Other player appears to teleport when updates finally arrive
  
With UDP:
  Position update 1 lost → update 2 arrives with newer position
  Just use update 2, it supersedes update 1
  Smooth movement, no teleporting
  
UDP wins: newer data makes older data irrelevant
          retransmitting stale game state is worse than dropping it
```

### Case 4: File Transfer / HTTP / Database Queries

```
Downloading a file: every byte matters, order matters
Missing byte 4,521,000 means corrupt file

Database query: result must be complete and correct
                a missing row = wrong answer

With UDP:
  You'd have to implement: sequence numbers, ACKs, retransmission,
  congestion control, flow control...
  You'd reinvent TCP, but worse

With TCP:
  All of that is handled, tested, optimized over 50 years

TCP wins: correctness is non-negotiable,
          TCP's overhead is worth it
```

---

## QUIC: What Happens When You Rebuild TCP on Top of UDP

This is the most important modern development — and it proves you now understand both protocols deeply.

HTTP/3 doesn't use TCP. It uses **QUIC**, which runs over UDP.

Why rebuild TCP's features on top of UDP?

```
PROBLEM WITH TCP FOR HTTP/2:
  HTTP/2 multiplexes multiple streams (images, CSS, JS) on one TCP connection
  
  TCP delivers bytes in order
  If one packet is lost:
    → TCP holds back ALL subsequent data
    → ALL streams stall (not just the one with the lost packet)
    → Head-of-line blocking at TCP level
    
  This is WORSE than HTTP/1.1 with multiple TCP connections
```

```
QUIC'S SOLUTION:
  Run over UDP (no kernel TCP head-of-line blocking)
  Implement stream multiplexing in userspace
  
  If packet carrying stream-3 data is lost:
    → Only stream-3 stalls
    → Streams 1,2,4,5 continue flowing
    → Per-stream head-of-line blocking only
    
  QUIC also implements:
  ✓ Connection establishment (0-RTT for known servers)
  ✓ Reliability (sequence numbers, ACKs)
  ✓ Congestion control
  ✓ Encryption (TLS 1.3 built in, not separate)
  
  But in userspace, not kernel — so it can be updated faster
```

```
TCP (kernel):         cannot be changed without OS update
QUIC (userspace UDP): Google/Cloudflare can update QUIC logic
                      in their servers without kernel changes
                      → faster iteration, faster improvements
```

---

## The Full Comparison

```
Feature              TCP                      UDP
─────────────────────────────────────────────────────────────────
Connection           3-way handshake          None
Delivery guarantee   Yes (retransmit)         No (fire and forget)
Ordering             Yes (seq numbers)        No (arrival order)
Flow control         Yes (window)             No
Congestion control   Yes (AIMD)               No
Header size          20 bytes                 8 bytes
Latency overhead     1.5 RTT before data      0 RTT
Data model           Byte stream              Discrete datagrams
Message boundaries   None (stream)            Preserved (each send = one recv)
Who handles errors   Kernel, automatically    Your application
Speed                Slower (more work)       Faster (less work)
CPU overhead         Higher                   Lower
Use when             Correctness required     Speed/freshness required
Examples             HTTP, SSH, SMTP, DB      DNS, video, games, QUIC
```

---

## The Mental Model That Unifies Everything

```
The kernel is a translation machine:

APPLICATION WORLD                    NETWORK WORLD
─────────────────                    ─────────────
Large buffers                        1460-byte segments
"Send this file"                     3,425 individual packets
Continuous byte stream               Discrete datagrams
"Receive all data"                   Reorder, reassemble, ACK
One blocking call                    Millions of hardware ops
File descriptors                     IP addresses + ports

TCP = full automatic translation (reliable, ordered, flow-controlled)
UDP = minimal translation (ports only, you handle the rest)

Neither is better. They serve different masters:
  TCP serves applications that need correctness.
  UDP serves applications that need speed.
  
QUIC is the insight that TCP's translation logic
doesn't have to live in the kernel —
if you control the application, you can do it yourself
on top of UDP, and do it better for your specific use case.
```

The 5MB HTTP response your browser receives as a seamless stream is actually 3,425 separate packets, potentially traveling different routes across the internet, arriving out of order, some retransmitted twice — all made invisible by 8KB of kernel code that's been running reliably since 1974.