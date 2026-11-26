---
date: '2026-11-26T02:22:47-08:00'
draft: false
categories:
  - Networking
title: 'Study Notes: Ultra Ethernet''s Design Principles and Architectural Innovations'
---

> These notes are based on Torsten Hoefler et al., “Ultra Ethernet's Design Principles and Architectural Innovations” ([arXiv:2508.08906v1](https://arxiv.org/abs/2508.08906v1), 2025). The original paper is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and the figures in this post are taken from it. The text includes my own organization and reflections.

## Lessons on How to Read a Paper

- When you hit something you do not understand, mark it and keep reading. Very often the explanation comes later.
- If the abstract already tells you roughly what a paper does and you know the field well, reading it with AI is fine. For a survey-style paper like this one, with many concepts to absorb, it is better to read it yourself, annotate it and take notes. Otherwise a deep understanding is hard to reach.

## Motivation for UE

Compared with IB, Ethernet has a much broader ecosystem in data centers. RoCE lets IB run over Ethernet and uses priority flow control (PFC) to make the network lossless. This approach has the following problems:

- To be lossless, PFC needs a large headroom buffer, and it can cause congestion spreading and head-of-line blocking.
- In-order packet delivery rules out multipath load balancing.
- IB was designed to be lossless because NICs at the time had very little compute and could not handle complex logic, and handing that logic to the CPU would break RDMA's principle of not interrupting the CPU. NICs today can handle a fair amount of computation.

UE is a new-generation high-performance networking specification designed on top of Ethernet.

## Types of Networks

- The figure below classifies networks. Ultra Ethernet is optimized mainly for the backend network. Frontend and local networks already have reasonably good solutions, and the different network types have different optimization goals. So UE focuses on the backend network.

![image-20261124222316574](image-20261124222316574.png)

## Basic Concepts

**Fabric Endpoint (FEP)**: Similar to a traditional NIC. It is the logical entity that terminates the two ends of a UE transport-layer connection.

**Head-of-Line blocking**: The packet at the front of a queue cannot move for some reason, so the packets behind it cannot move either, even if the direction they are headed is clear.

**Wildcard matching**

- MPI matches messages on three key fields: Communicator, Source, Tag.
- A wildcard leaves a field unspecified for a given match, for example MPI_ANY_SOURCE and MPI_ANY_TAG.
- MPI requires that when two messages sent consecutively by the same sending process both satisfy the same receive condition, the one sent first is matched first.

**ECN (Explicit Congestion Notification)**:

In the IP header of packets passing through a queue, on packets leaving the switch at egress, the switch sets the ECN field to "congestion experienced" with some probability (in general, the longer the queue, the higher the probability). The packet is forwarded as usual and is not dropped. When the packet reaches the target, the target carries the mark back to the sender in the acknowledgment. The sender sees the mark, knows there is congestion on the path, can judge how bad it is from how many packets are ECN-marked, and adjusts its send window accordingly.

## ECMP Packet Spraying

- ECMP stands for Equal-Cost Multi-Pathing.
- The sender's EV (Entropy Value) is fed as input into a hash function, which decides which path is taken. In the absence of failures, the same EV takes the same path.
- If a UDP header is used, its source port serves as the EV. If not, the value at the same position as the UDP header's source port serves as the EV.
- Hash collisions can occur, and things get more challenging when in-order delivery is needed.

## Ultra Ethernet Profiles

There are three profiles: HPC, AI Full, AI Base.

HPC: supports wildcard tag matching.

AI Full: does not support wildcard tag matching, supports exact tag matching. Both it and AI Base support deferrable sends (defined when they come up below), which helps the NIC complete a transfer on its own.

AI Base is a subset of AI Full and also a subset of HPC.

An FEP can advertise several profiles and then negotiate which profile to use for communication.

## Ultra Ethernet Architecture

![image-20261124231513860](image-20261124231513860.png)

- The architecture diagram is above. Details follow in later sections.

## The Sublayers of the UE Transport Layer

### Transport Semantics Sublayer (SES)

#### Addressing

- The elements of an address
  - IP addresses (the Fabric Address, or FA): locate a specific FEP.
  - JobID: a job is a large-scale parallel job. It can span multiple nodes and can have several processes on one node.
  - Process identifiers: map to a specific process on this node.
  - Resource index (RI)
    - A process has several RIs, used to address specific things inside it.
- The addressing modes are shown in the figure below.

![image-20261125000256213](image-20261125000256213.png)

- Absolute addressing is used for client/server applications. These applications have no job, so the job field can be used for authentication.

#### Messaging and Matching

One RI corresponds to one receive queue. The queue holds many receive requests (entries), each with its own buffer. We need to determine which buffer a message goes into, and this is done by matching on header fields (untagged messages use the receive requests in the order they were posted). Unexpected messages (those that match no receive request) can be dropped or handled in other ways.

match bits (matching key)

- communication context
- a message tag

initiator ID (32b)

- source rank

#### Handling Large Unexpected Messages

Unexpected messages: the sender has already sent the message before the receiver has a receive request for it.

The cost of buffering an unexpected message at the receiver: it occupies receiver memory and requires one extra memory copy.

Small unexpected messages can be buffered at the receiver. For large unexpected messages buffering is expensive, so a different mechanism is needed. The paper defines a large message as one that exceeds the current send window (the size can be defined as the eager limit $S_e$).

##### HPC Rendezvous

- Small messages are simply sent.
- Large messages are sent in two steps.
  - First send a portion no larger than the eager limit, together with the address of the remaining data.
  - Then, once a receive request exists, the receiver actively reads the rest with an RMA read.
  - The sender does not know before sending whether the message will be unexpected, so all large messages are handled this way. For an expected message, though, the receiver can start the RMA read as soon as the first packet arrives, while data is still in flight, so the performance impact is not that large.

Diagram:

![image-20261125010317406](image-20261125010317406.png)

##### Deferrable Send

- An expected message is received directly, just like a normal send.
- For a small unexpected message, the receiver reads its total size from the header of a packet and can then decide to buffer the message itself.
- For a large unexpected message, the receiver first tells the sender to stop sending and buffers part of the message. When the receive request arrives, it can ask the sender to continue.
- Advantages
  - No RMA operation, so the hardware requirements are low and it suits hardware offload.
  - The size of the initial portion does not have to be fixed in advance. The amount sent always follows the current send window (in contrast to rendezvous).
  - For expected messages, the effective link bandwidth used does not drop the way it does in HPC Rendezvous, where the receiver actively reads.

![image-20261125181917756](image-20261125181917756.png)

##### Receiver Initiated

The receiver first sends one packet telling the sender how to perform the RMA write, and then the sender actively sends the data over.

![image-20261125182302897](image-20261125182302897.png)

##### Transfer Latency of the Three Schemes

- Assume the receiver buffers only the header of an unexpected message. (UE also allows storing nothing, or buffering part of the payload, but buffering payload brings one extra copy of the message.)

- With the header stored, the receiver can only send a message to the sender once the receive request has arrived. Otherwise the sender would have to wait for a timeout.

- Variable definitions
  - $\alpha$: $\frac{1}{2}RTT$
  - $\beta$: inverse bandwidth (time per byte)
  - s: message size
  - Send time: $t_s$
  - Time the receive request is posted: $t_r$

| Segment containing t_s    | Rendezvous    | Deferrable send | Receiver initiated |
| ------------------------- | ------------- | --------------- | ------------------ |
| ① t_s < t_r − α           | t_r + 2α + βs | t_r + 2α + βs   | t_r + 2α + βs      |
| ② t_r − α ≤ t_s ≤ t_r + α | t_s + α + βs  | t_s + α + βs    | t_r + 2α + βs      |
| ③ t_s > t_r + α           | t_s + α + βs  | t_s + α + βs    | t_s + α + βs       |

The times derived in this table differ from the original paper. The paper's table is below, but I do not understand it.

![image-20261125190831544](image-20261125190831544.png)

#### RMA read/write

write

- Writes directly using the full address, including destination address, Job ID, PIDonFEP, resource index, target memory key, and offset.

read

- An RMA read is the initiator asking the target for data. The request goes from the initiator to the target, and the data flows back from the target to the initiator. So in a read, the side that actually sends out large amounts of data is the target.
- Only the initiator keeps state, and it reads packet by packet. Its reads can interleave with those of other initiators, which makes things fairer among readers.

UE

- In the lossy case, traffic is split into two traffic classes, bulk data and control traffic, to protect the delivery of control traffic.
- UE can also be made lossless. In that case traffic is split into a different pair of classes to avoid deadlock.

Cause of the deadlock: an RMA read has a read request and a read response. On each endpoint's NIC the send buffer and the receive buffer are separate, but inside the send buffer and inside the receive buffer, read requests and read responses are not separated. When A and B communicate with each other, the receive queues of both A and B have a read request at the head. That read request can only be removed once its read response has been placed into the local send queue. But the send queue is full, and it cannot drain because the peer's receive queue is full. The head of the peer's receive queue is also a read request, which likewise cannot be removed from the peer's receive queue. This is the deadlock.

|                             | InfiniBand / RoCE                                            | UE lossless                                                  |
| --------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Approach                    | The target reserves slots per connection (QP) to hold read requests awaiting a response. The initiator's number of unanswered read requests must not exceed the quota. The reserved slots are a separate place, independent of the send buffer and the receive buffer. | Read requests and read responses each use their own traffic class, and each class has its own buffers. |
| Where the deadlock is broken | Requests can always be accepted                              | Responses can always be sent                                 |

Two benefits of UE's choice:

1. **Buffer overhead does not grow with the number of peers.** Traffic-class buffers are set up per port and shared by all traffic, so their number depends on the number of ports and classes. Reserved slots are set up per connection, so their number grows with the number of connections and they stay occupied even when idle.
2. **No per-connection read quota.** The initiator can issue a large number of single-packet read requests back to back and fill the link. The constraints come from rate limiting at the initiator and the congestion window at the target. How the two work together is left to each implementation.

### Transport Packet Delivery Subsystem (PDS)

- Packet Delivery Contexts (PDCs): a PDC is the set of state one FEP keeps in order to send and receive packets reliably with one peer FEP. It is created dynamically when the first packet appears and released once idle.
- Transport modes
  - Reliable Unordered Delivery (RUD)
    - An effect similar to ordering can be achieved by having the application-layer communication library set the match bits and then letting the transport layer do the matching.
    - Supports packet spraying. This is the recommended mode.
  - Reliable Ordered Delivery (ROD)
  - Unreliable Unordered Delivery (UUD)
  - Reliable Unordered Delivery for Idempotent Operations (RUDI)
    - Idempotent operations are operations where executing the same operation several times still does not change the result. The receiver then does not need to filter packets it has already received, so it does not need to keep state, which scales better.
- Communication flow

![image-20261125215215766](image-20261125215215766.png)

| Notation                                   | Meaning                                         |
| ------------------------------------------ | ----------------------------------------------- |
| TX / RX                                    | Sent / received                                 |
| PSN (packet sequence number)               | Packet sequence number                          |
| SPDCID (source packet delivery context ID) | PDC ID of the end that sends this packet        |
| DPDCID (destination ...)                   | PDC ID of the end that receives this packet     |
| ACK n                                      | Acknowledgment of the packet with sequence number n |
| CLS                                        | Close command                                   |

The PDCID 19 on the right side of the figure above is newly assigned by the target after the packet with PSN 4 and SPDCID 7 arrives.

**Processing order after a packet arrives**

1. PDS handles it first: find (or create) the PDC by PDC ID, check the PSN, record it in the bitmap, schedule an ACK.
2. Then it is handed to SES: read JobID → PIDonFEP → RI from the packet and find the queue or buffer in the target process.

Packet loss

- Loss caused by congestion
- Loss caused by transmission errors
- Loss caused by manual configuration

Fast loss detection

- The conventional approach is to retransmit after a timeout once a packet is lost. If the timeout is too small, a packet still sitting in a switch may be treated as timed out and retransmitted. If the timeout is too large, waiting time is wasted. So finding a suitable timeout is difficult. UE uses other loss detection methods.
- Packet trimming
  - The switch strips the payload from a packet it would otherwise drop and keeps forwarding the header, possibly at a higher priority. On receiving it, the receiver immediately asks the sender to retransmit.
- Out-of-order count
  - Compare the PSN of the most recently received packet with the PSN of the earliest packet not yet received. If the gap is too large, infer that loss has occurred.
- EV-based
  - Each EV corresponds to one fixed path, and on that path packets are delivered in order.
  - The sender maintains (EV, PSN) pairs. When an ACK arrives, it compares against the earliest not-yet-acknowledged PSN sent on that EV. If they do not match, a packet has been lost.

Some details

- When the target replies with ACKs, it does not have to send one ACK per packet. It can use cumulative ACK (CACK) or other forms of ACK aggregation.
- The receiver needs a bitmap to record which packets of the current PDC have arrived, in order to do the following:
  - Identify duplicate packets. A retransmission may be caused by a false inference, in which case both the original and the retransmitted packet arrive. If the target keeps no record, the same packet is processed twice, and for operations such as atomic add the result is wrong.
  - Determine message completion. Only when all packets of a message have arrived can the target report completion to the application.
  - Compute the CACK. Knowing how far the contiguous run of received packets extends requires an arrival record.
- To keep the receiver's bitmap from growing too large, a Maximum PSN Range can be added. When the sender has more packets to send, the bitmap can be reused cyclically.

### Transport Congestion Management Subsystem (CMS)

Functions of the CMS layer

- congestion control (CC)
- load balancing (LB)

Congestion Control Context (CCC)

- The state used for congestion control.
- All PDCs of the same traffic class between two FEPs can be managed by the same CCC.

The congestion control schemes

- Network Signal-based Congestion Control (NSCC)
  - Uses ECN and RTT to judge congestion. ECN needs many packets for a reasonably accurate judgment, and RTT gives slow feedback (the packet itself has to traverse the delayed stretch).
- Receiver Credit-based Congestion Control (RCCC)
  - The receiver gives credit to the sender. The sender decreases its credit when it sends and increases it when it receives credit. This lets the receiver control how many packets are in flight. It works especially well for incast traffic.
- The two schemes can coexist.
- Destination Flow Control
  - Used to reduce packet loss that is not caused by the network.
  - When the receiver is under pressure, in RCCC it lowers the rate at which it issues credit to the sender, and in NSCC the receiver sends the sender a corresponding signal to control the sender's window.

Load Balancing for RUD/RUDI traffic

- Oblivious spraying and fast loss detection can work together, as introduced earlier.
- Oblivious spraying performs worse when some path is congested by other traffic passing through it, because it still assigns paths uniformly at random. For traffic that does not need ordering, though, a set of EVs can be maintained and the EVs that perform well can be preferred for sending.
- Example EV selection mechanisms
  - Option 1: send with an EV for which an ACK has already come back, otherwise pick a new EV.
  - Option 2: maintain a bitmap over the EVs that records locally whether each EV has seen congestion. An EV recorded as congested and skipped has its mark cleared in the next round.

### Transport Security Subsystem (TSS)

- It is optional. I will read it when I need it for work later.

### Link Layer Features

- UE's biggest contribution is in the transport layer. Beyond the transport layer, UE also provides two optional link-layer features.
- Link Level Retry (LLR)
  - Frames on the same link are sent in order, and the receiver sends an ACK on receipt. If it finds frames out of order and suspects loss, the receiver sends a NACK asking the sender to retransmit. Retransmission uses simple go-back-N.
  - Retransmission on a single link is fast and cheap, which is why such a simple protocol is used.
- Credit Based Flow Control (CBFC)
  - With only LLR, what happens to a frame entering a switch is:
    1. The port receives the frame, the check passes, the link layer acknowledges it.
    2. The switch looks up the forwarding table and decides which port it leaves from.
    3. The frame is placed in the egress port's queue. If the queue is full, it is dropped here.
  - UE is also compatible with lossless operation. For use cases that need losslessness, the CBFC link layer can be enabled.
  - CBFC can be used to prevent link-layer loss caused by congestion, making the link nearly lossless. It is optimized relative to PFC.
- A lossy link layer is still a deliberate design choice of UE.
  - Losslessness can cause head-of-line blocking and can waste a large amount of buffer.
  - Compatibility with traditional Ethernet.
  - There are efficient ways of handling packet loss.

## Other Details

- NSCC and RCCC are both optimistic and start at full rate. The starting window is "a window that is at or slightly larger than the BDP". This BDP (bandwidth delay product) is first configured uniformly and then adjusted to the actual situation.
- NSCC is designed to work together with ECN-based load balancing. For light congestion indicated only by ECN and not by high delay, NSCC does not react, the reason being that load balancing should first get the chance to route around it before the aggregate rate is reduced. After an ACK carrying a congestion mark is received, that EV is not reused for at least one RTT. But when the majority of paths are congested, the signal is considered saturated, skipping congested paths is no longer effective, and the reduction is left to the aggregate window.

For more details, see the [Ultra Ethernet Specification v1.0.1](https://ultraethernet.org/wp-content/uploads/sites/20/2025/09/Updated-9.5.25-UE-Specification-1.0.1.pdf).

## My Thoughts and Open Questions

- The table in Section 3.1.3 of the paper differs from what I derived. The paper's table is below.
  - Definition in the text: expected is t_s ≥ t_r − α, unexpected is t_s < t_r − α. But the definition actually used for AI Min in the calculation below does not seem to be this one. Also, the main text calls AI Min "AI Base".
  - The times computed there also differ from the times I computed myself. My results are in the table in the notes above.

![image-20261126010508588](image-20261126010508588.png)

- When introducing ROD, the paper says: "Here, a simple protocol could send all the eager portions of rendezvous messages over a ROD channel and issue the read portion over a RUD channel". This made me wonder whether the sender could number each message, and the receiver, after receiving the initial portions, could first sort them by number and only then do the matching. The initial portion would then not need to go over ROD. But I do not know how much overhead this would add at the receiver, or whether it is worth it.

*This post was translated from the Chinese original by Claude.*
