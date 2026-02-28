# TCP: Built From First Principles

## Start From Zero: What Problem Are We Actually Solving?

IP just gave you a way to deliver packets to the right machine. But IP is:

- **Unreliable** — packets can be dropped silently
- **Unordered** — packet 3 can arrive before packet 1
- **Unaware of processes** — delivers to a machine, not an application
- **Stateless** — every packet is independent, no concept of a "conversation"

Now your application wants to send a 5MB file. You call `send(data)` and you want the other side to receive exactly those 5MB, in order, without corruption, regardless of what the network does in between.

IP cannot give you that. So what do you build?

---

## Derive TCP by Asking: "What Can Go Wrong?"

Let's build TCP from scratch by solving each failure mode one at a time.

---

### Problem 1: How Does the Right Application Get the Data?

Your machine has one IP address. But 50 applications are running simultaneously — browser, Slack, Spotify, SSH. IP delivers a packet to your machine. Then what?

**Solution: Port numbers.**

A port is a 16-bit number (0–65535) that identifies a specific process/socket on a machine.

```
Full address of a process = IP + Port
  192.168.1.10:54321  ← your browser tab's socket
  142.250.80.46:443   ← Google's HTTPS server

This 4-tuple uniquely identifies a connection:
  (src_ip, src_port, dst_ip, dst_port)
  (192.168.1.10, 54321, 142.250.80.46, 443)

Two different browser tabs to the same server:
  (192.168.1.10, 54321, 142.250.80.46, 443)  ← Tab 1
  (192.168.1.10, 54322, 142.250.80.46, 443)  ← Tab 2
  Different src_port → completely separate connections
```

The OS maintains a table: when a TCP segment arrives, look up the 4-tuple, find the right socket, deliver data there.

**Well-known ports:**

```
80   → HTTP
443  → HTTPS / WebSocket (WSS)
22   → SSH
25   → SMTP
53   → DNS (UDP usually)
3306 → MySQL
5432 → PostgreSQL
```

Ports 0–1023 are "privileged" — only root/admin can bind to them. Your browser's source port is a random ephemeral number (49152–65535) assigned by the OS.

**First principle extracted:** _You need port numbers to demultiplex incoming packets to the right application._

---

### Problem 2: IP Drops Packets. How Do You Detect Loss?

IP gives no delivery guarantee. A router's queue overflows — packet dropped. Silently. No notification.

**Solution: Acknowledgements (ACKs).**

The receiver sends back a confirmation for every chunk of data received. If the sender doesn't get a confirmation within some time — it resends.

```
Sender → [data] → Receiver
Sender ←  [ACK] ← Receiver   "got it"

If no ACK arrives within timeout:
Sender → [data] → Receiver    (resend)
```

But this raises a new problem: what exactly is being acknowledged? You need to identify every byte.

---

### Problem 3: How Do You Identify What Was Received?

You're sending 1MB of data. It gets split into ~700 segments. They can arrive out of order. How does the receiver say "I got bytes 1–1460 but not 1461–2920"?

**Solution: Sequence numbers.**

TCP numbers every byte in the stream, not every segment.

```
Data stream: "Hello World How Are You"
             ↓
Byte 1:  H
Byte 2:  e
Byte 3:  l
...
```

Every TCP segment carries:

- **SEQ number**: the byte offset of the first byte in this segment
- **ACK number**: "I have received all bytes up to this number, send me the next one"

```
Segment 1:  SEQ=1000,    carries bytes 1000–2459  (1460 bytes)
Segment 2:  SEQ=2460,    carries bytes 2460–3919
Segment 3:  SEQ=3920,    carries bytes 3920–5379

Receiver got segments 1 and 3 but not 2:
ACK: ACK=2460   "I have up to 2459, missing 2460 onward"
Sender knows: retransmit from byte 2460
```

**Why does TCP start at a random sequence number, not 0?**

If you always started at 0:

```
Connection 1 closes (but old packets still in flight somewhere)
Connection 2 opens immediately (same 4-tuple, same ports)
Old delayed packet from Connection 1 arrives
→ Receiver thinks it's valid data for Connection 2
→ Data corruption
```

Starting at a random **ISN (Initial Sequence Number)** makes it astronomically unlikely that old packets from a dead connection contaminate a new one.

**First principle extracted:** _Sequence numbers turn an unreliable packet network into a reliable ordered byte stream — by giving every byte a unique identity._

---

### Problem 4: Establishing Shared State — The 3-Way Handshake

Before data flows, both sides need to agree on:

- Each other's starting sequence numbers
- Each other's capabilities (window size, options)
- That both sides are actually ready

Why can't you just send data immediately?

```
PROBLEM with sending immediately:
  Client sends data with SEQ=1000
  Server doesn't know if SEQ=1000 is the start or middle of a stream
  Server doesn't know client's ISN
  Server can't send data back without client knowing server's ISN
```

You need a mutual exchange of ISNs. This requires exactly 3 messages:

```
Step 1 — Client sends SYN:
  SYN, SEQ=1000 (client's ISN), ACK=0
  "I want to connect. My sequence numbers start at 1000."

Step 2 — Server sends SYN-ACK:
  SYN, SEQ=5000 (server's ISN), ACK=1001
  "OK. My sequence numbers start at 5000.
   I got your byte 1000, expecting 1001 next."

Step 3 — Client sends ACK:
  ACK=5001
  "Got your byte 5000, expecting 5001 next.
   Connection established."
```

Why 3 and not 2? Because you need both directions confirmed:

```
After Step 1: Server knows client can send         ✓
              Client doesn't know if server got it  ✗

After Step 2: Server knows client can send         ✓
              Client knows server can send+receive  ✓
              Server doesn't know if client got it  ✗

After Step 3: Both sides know both directions work ✓ ✓
              Connection established
```

A 2-way handshake would leave the server uncertain. A 4-way handshake adds nothing new. 3 is the minimum.

**State machine during handshake:**

```
Client states:          Server states:
CLOSED                  LISTEN (waiting for SYN)
  ↓ send SYN
SYN_SENT                  ↓ receive SYN, send SYN-ACK
  ↓ receive SYN-ACK      SYN_RECEIVED
  ↓ send ACK               ↓ receive ACK
ESTABLISHED             ESTABLISHED
```

**First principle extracted:** _The 3-way handshake is the minimum message exchange to synchronize sequence numbers in both directions and confirm bidirectional reachability._

---

### Problem 5: What If the Receiver is Slower Than the Sender?

Your server can send at 1Gbps. The receiver's application reads data at 100Mbps. If the sender just blasts data, the receiver's buffer overflows and has to drop packets — which TCP then retransmits — which makes things worse.

**Solution: Flow Control via Sliding Window.**

The receiver tells the sender exactly how much buffer space it has available. The sender never sends more than that amount without receiving an ACK.

```
Receiver buffer: 65535 bytes

Receiver → Sender: "Window = 65535"
(this is in every ACK)

Sender can have up to 65535 bytes "in flight"
(sent but not yet acknowledged)
```

This is the **sliding window** in action:

```
Sequence space:
[1000────────────────────────────────────────────────────]

Sent & ACK'd  | Sent, not ACK'd |  Can send  | Cannot send yet
[1000──1460)  | [1460──────2920) | [2920─4380)| [4380──────────)
              ←── window (2920 bytes) ──────→

When ACK arrives for 1460:
Window slides forward:

[1000──2920)  |                 | [2920─5380)| ...
Acknowledged  | (empty, nothing | Can send   |
              |  in flight)     | more now   |
```

**Window shrinking — when the receiver is overwhelmed:**

```
Application reads slowly, buffer fills up:
  Receiver's window: 65535 → 32000 → 8000 → 0

Window=0 means: "Stop sending. I have no buffer space."
Sender pauses completely.

When application reads data, buffer drains:
  Window: 0 → 16000 → 65535
  Receiver sends "Window Update": "You can send again"
```

**First principle extracted:** _Flow control prevents a fast sender from overwhelming a slow receiver — purely through protocol, no external coordination needed._

---

### Problem 6: What If the Network Itself Is Overwhelmed?

Flow control handles receiver capacity. But what about the network between them? Routers have finite buffers. If too many senders send too much data, router queues fill up — **congestion**. Packets get dropped. Everyone retransmits. More congestion. Collapse.

This actually happened in 1986. The internet slowed to 1/1000th of its capacity. Van Jacobson fixed it by adding **congestion control** to TCP.

The insight: **TCP infers network congestion from packet loss.** If a packet was dropped, it means a router somewhere was overwhelmed.

TCP uses this signal to back off — reducing how much it sends until the network recovers.

**The Congestion Window (cwnd):**

Alongside the receiver's flow-control window, TCP maintains its own `cwnd` — how much it _thinks_ the network can handle. The actual sending limit is:

```
bytes_in_flight ≤ min(receiver_window, cwnd)
```

**Slow Start — TCP warms up carefully:**

```
Connection opens. cwnd = 1 MSS (Maximum Segment Size, ~1460 bytes)

Round 1: send 1 segment → ACK arrives → cwnd = 2
Round 2: send 2 segments → 2 ACKs arrive → cwnd = 4
Round 3: send 4 segments → 4 ACKs arrive → cwnd = 8
...

cwnd doubles every RTT (exponential growth)
This continues until:
  a) cwnd reaches ssthresh (slow start threshold)
  b) or a packet is lost
```

Confusingly named "Slow Start" — it's actually _exponential_ growth, but starts small. The "slow" refers to starting with 1 segment instead of flooding immediately.

**Congestion Avoidance — linear growth after threshold:**

```
Once cwnd > ssthresh:
  cwnd increases by 1 MSS per RTT (linear, not exponential)
  "Additive Increase" — probing carefully for more bandwidth
```

**Packet loss detected — Multiplicative Decrease:**

```
Loss detected (timeout or 3 duplicate ACKs):
  ssthresh = cwnd / 2      (remember where trouble started)
  cwnd = 1 (timeout) or cwnd/2 (3 dup ACKs)
  
  Start over — slow start up to ssthresh, then linear growth
```

This is **AIMD — Additive Increase, Multiplicative Decrease:**

```
Bandwidth over time:
cwnd
 │      /\        /\      /\
 │     /  \      /  \    /  \
 │    /    \    /    \  /    \
 │   /      \  /      \/      \...
 │  /        \/
 └────────────────────────────── time
      grow fast → loss → halve → grow again

The "sawtooth" pattern of TCP throughput
```

**Why multiplicative decrease?**

If you only decreased by a fixed amount, heavy senders would still dominate. Halving means: whether you were sending 100MB/s or 1GB/s, you back off proportionally. All flows converge to fair shares.

**First principle extracted:** _Congestion control is TCP inferring network state from packet loss and self-regulating — no router needs to tell TCP to slow down; TCP figures it out from dropped packets._

---

### Problem 7: Detecting Loss — Timeouts vs Duplicate ACKs

TCP has two ways to detect a lost packet:

**Method 1: Retransmission Timeout (RTO)**

```
Sender sends segment, starts timer
Timer = ~2× RTT (Round Trip Time, measured dynamically)

If ACK doesn't arrive before timer fires:
  → Packet lost → retransmit
  → cwnd = 1 (brutal reset, slow start again)

Problem: waiting for timeout is SLOW
  If RTT = 100ms, RTO ≈ 200ms of waiting
  During which you send nothing
```

**Method 2: 3 Duplicate ACKs (Fast Retransmit)**

```
Receiver receives:  seg 1, seg 2, seg 4 (seg 3 missing)
Receiver sends:     ACK 3, ACK 3, ACK 3  (repeat: "still waiting for 3")

Sender receives 3 ACKs all saying ACK=3:
  → Clearly segment 3 was lost (later segments arrived, so network is fine)
  → Retransmit segment 3 IMMEDIATELY without waiting for timeout
  → cwnd = cwnd/2 (less severe than timeout, network is partially working)
```

3 duplicate ACKs is much faster than timeout — the sender retransmits in one RTT instead of waiting 200ms+ for timeout.

```
TIMELINE COMPARISON:

With timeout:
t=0:    Send seg 3
t=100:  Timeout fires
t=100:  Retransmit seg 3
t=200:  ACK arrives
→ 200ms wasted

With fast retransmit:
t=0:    Send seg 3
t=10:   Seg 4 arrives at receiver → dup ACK sent
t=20:   Seg 5 arrives at receiver → dup ACK sent
t=30:   Seg 6 arrives at receiver → dup ACK sent
t=30:   Sender gets 3rd dup ACK → retransmit immediately
t=130:  ACK arrives
→ 170ms saved
```

---

### Problem 8: Tearing Down the Connection Cleanly

You can't just stop sending. The other side needs to know you're done. But TCP is full-duplex — both sides send independently. Either side can finish sending independently.

**The 4-Way Handshake (FIN):**

```
Client done sending:
  Client → FIN → Server      "I'm done sending"
  Client ← ACK ← Server      "Got it"

  (Server may still have data to send — half-close state)
  
Server done sending:
  Client ← FIN ← Server      "I'm done sending too"
  Client → ACK → Server      "Got it"

Connection fully closed
```

Why 4-way instead of 3-way? Because FIN only closes one _direction_. After Client sends FIN, Server can still send data. Only when Server sends its own FIN is that direction closed. Two independent half-closes = 4 messages.

**TIME_WAIT state — the silent 2-minute wait:**

After the final ACK, the active closer enters `TIME_WAIT` for `2 × MSL` (Maximum Segment Lifetime, ~60 seconds). This prevents:

```
Scenario without TIME_WAIT:
  Connection closes
  New connection opens immediately (same 4-tuple)
  Old delayed FIN from dead connection arrives
  → New connection is killed by ghost packet

TIME_WAIT ensures:
  All packets from old connection expire before new one starts
  The final ACK (which might be lost) can be retransmitted if server resends FIN
```

This is why servers under high connection load hit `TIME_WAIT` exhaustion — 60 seconds × many connections per second fills up the socket table.

---

## The Full TCP Segment Structure

Everything above maps directly to header fields:

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
├─────────────────────────────┬─────────────────────────────────────┤
│      Source Port (16)       │       Destination Port (16)         │
├─────────────────────────────────────────────────────────────────-─┤
│                     Sequence Number (32)                           │
├────────────────────────────────────────────────────────────────────┤
│                  Acknowledgment Number (32)                        │
├───────┬────────┬─┬─┬─┬─┬─┬─┬─┬─┬────────────────────────────────┤
│ Data  │Reserved│C│E│U│A│P│R│S│F│        Window Size (16)         │
│Offset │        │W│C│R│C│S│S│Y│I│                                  │
│  (4)  │        │R│E│G│K│H│T│N│N│                                  │
├───────┴────────┴─┴─┴─┴─┴─┴─┴─┴─┴──────────────┬─────────────────┤
│           Checksum (16)                         │  Urgent (16)    │
├─────────────────────────────────────────────────┴─────────────────┤
│                    Options (variable)                              │
├────────────────────────────────────────────────────────────────────┤
│                    Data (variable)                                 │
└────────────────────────────────────────────────────────────────────┘

Key flags:
SYN  → synchronize sequence numbers (connection open)
ACK  → acknowledgment number is valid
FIN  → sender is done sending (connection close)
RST  → abort connection immediately (something went wrong)
PSH  → push data to application immediately (don't buffer)
```

Every concept we derived maps to a field:

- Ports → process demultiplexing
- Sequence number → ordering + loss detection
- ACK number → acknowledgement
- Window size → flow control
- SYN/FIN/RST → connection state machine
- Checksum → corruption detection

---

## The Complete TCP State Machine

```
                        CLOSED
                          │
               (passive)  │  (active)
               listen()   │  connect()
                  ↓       │       ↓
               LISTEN     │    SYN_SENT
                  │       │       │
         SYN rcvd │       │       │ SYN+ACK rcvd
                  ↓       │       ↓
            SYN_RCVD ─────┘   ESTABLISHED
                  │               │
         ACK rcvd │               │ close() / FIN sent
                  ↓               ↓
            ESTABLISHED      FIN_WAIT_1
                  │               │
           close()│          ACK  │
                  ↓         rcvd  ↓
             CLOSE_WAIT     FIN_WAIT_2
                  │               │
         FIN sent │    FIN rcvd   │
                  ↓               ↓
            LAST_ACK         TIME_WAIT
                  │          (2×MSL)
         ACK rcvd │               │
                  ↓               ↓
               CLOSED          CLOSED
```

Every TCP connection on your machine is in one of these states right now. Run `ss -tan` in a terminal to see them all live.

---

## The RTT Measurement: How TCP Adapts to Any Network

TCP needs to know when to trigger a retransmission timeout. Too short → retransmit unnecessarily. Too long → wait too long after real loss.

TCP continuously measures Round Trip Time and adapts:

```
Measured RTT sample: time from sending SEQ=X to receiving ACK=X+1

But RTT varies (jitter). Use exponential moving average:

SRTT = (1 - α) × SRTT + α × RTT_sample    (α = 1/8)
RTTVAR = (1 - β) × RTTVAR + β × |SRTT - RTT_sample|  (β = 1/4)

RTO = SRTT + 4 × RTTVAR

For Bengaluru → US server (RTT ~180ms):
  SRTT ≈ 180ms
  RTO ≈ 180ms + some variance buffer ≈ ~400ms

For local server (RTT ~1ms):
  SRTT ≈ 1ms
  RTO ≈ ~10ms

TCP automatically calibrates to the network — same code, different RTTs
```

When a retransmission happens, RTO **doubles** (exponential backoff):

```
Timeout → RTO = 400ms
Timeout again → RTO = 800ms
Timeout again → RTO = 1600ms
...up to 64 seconds maximum

Prevents flooding an already-dying network with retransmissions
```

---

## Everything Together: One HTTP Request

```
t=0ms     3-WAY HANDSHAKE
          Client: SYN, SEQ=1000
          Server: SYN-ACK, SEQ=5000, ACK=1001
          Client: ACK=5001
          [Connection established]

t=1ms     SLOW START BEGINS
          cwnd=1, send 1 segment (HTTP GET request, 500 bytes)
          SEQ=1001, data="GET /index.html HTTP/1.1..."

t=100ms   SERVER RESPONDS
          ACK=1501 (got 500 bytes)
          cwnd=2, server starts sending response (large HTML file)

          Server sends 2 segments:
          SEQ=5001  [bytes 0-1459 of HTML]
          SEQ=6461  [bytes 1460-2919 of HTML]

t=200ms   CLIENT ACKS
          ACK=6461 (got first segment)
          Window=65535

          cwnd=4, server sends 4 segments:
          SEQ=6461, 7921, 9381, 10841

          [Exponential growth continues...]

t=250ms   PACKET LOSS (network congestion)
          3 duplicate ACKs arrive at server: ACK=7921 × 3
          "Missing segment starting at 7921"

          Fast retransmit: resend SEQ=7921 immediately
          ssthresh = cwnd/2
          cwnd = cwnd/2
          [Linear growth resumes from here]

t=350ms   FULL RESPONSE RECEIVED
          All bytes ACK'd

t=351ms   CONNECTION TEARDOWN (if not keep-alive)
          Client: FIN
          Server: ACK
          Server: FIN
          Client: ACK
          [Client enters TIME_WAIT for 60 seconds]
```

---

## The Leaky Abstractions You'll Hit in Production

**Nagle's Algorithm — small writes get buffered:**

```
TCP buffers small writes and combines them for efficiency
You send 10 bytes → TCP waits for more data or ACK before sending
For interactive apps (SSH, games, WebSocket):
  Set TCP_NODELAY socket option to disable Nagle
  Otherwise keystroke → 200ms latency before transmission
```

**Head-of-line blocking:**

```
TCP delivers bytes in order.
If segment 5 is lost, segments 6–100 sit in receiver buffer.
Application can't read ANY of them until 5 is retransmitted.
HTTP/2 multiplexes multiple streams over one TCP connection.
One lost packet blocks ALL streams.
This is why HTTP/3 uses QUIC (UDP-based) — independent streams,
one lost packet only blocks that stream.
```

**SYN flooding (DoS attack):**

```
Attacker sends millions of SYNs with spoofed source IPs
Server allocates state for each (enters SYN_RECEIVED)
Server's connection table fills up
Legitimate connections rejected

Defense: SYN cookies — server sends SYN-ACK without allocating state
State only allocated when valid ACK returns
Proves client received the SYN-ACK (spoofed IPs can't do this)
```

---

## The One-Sentence Summary of Each Mechanism

```
Mechanism           What it solves
────────────────────────────────────────────────────────────────────
Port numbers        → Which process gets the data
Sequence numbers    → Ordering, loss detection, duplicate rejection
3-way handshake     → Synchronize state before data flows
ACKs                → Tell sender what was received
Retransmission      → Recover from dropped packets
Sliding window      → Don't overwhelm the receiver
Slow start          → Don't overwhelm the network on startup
Congestion avoidance→ Back off when network signals distress
Fast retransmit     → Detect loss quickly without waiting for timeout
4-way FIN           → Close each direction independently and cleanly
TIME_WAIT           → Prevent ghost packets from past connections
RTT measurement     → Calibrate timeout to actual network conditions
```

TCP is not one idea. It's **ten independent problems** each solved by one mechanism, all composed together into a protocol that has run the internet for 50 years — on networks its designers never imagined, at speeds billions of times faster than when it was designed, without changing its fundamental architecture.

