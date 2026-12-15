---
date: '2026-12-14T23:25:39-08:00'
draft: false
categories:
  - Networking
title: 'Ordered Chaos Reading Notes'
---

>These notes are my study write-up of the paper "Ordered Chaos: Towards Adaptive Multipath Load Balancing with Precise Fast Loss Detection" by Tommaso Bonato et al. ([arXiv:2610.41707](https://arxiv.org/abs/2610.41707), 2026). The original paper is released under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license; the algorithm in these notes are taken from the original paper. The text includes my own summary and thoughts.

## The Problem It Solves

In a datacenter, there are multiple paths between host A and host B. If all packets within a flow take the same path, while different flows may be hashed onto different paths, then the packets within a flow arrive in order. This ordering can be used for fast loss detection, but this approach usually cannot achieve good multipath load balancing. If packets are sprayed randomly instead, they arrive out of order, so the receiver can no longer use the arrival order to quickly decide that a packet was lost. Other loss-detection methods, such as packet trimming, can only detect drops at switches caused by congestion; they cannot detect losses caused by transmission errors on a link or by anything other than switch congestion. This paper proposes a middle ground: it splits a flow into subflows, and packets within each subflow arrive in order. This gives fast loss detection and fine-grained load balancing at the same time.

Another point is that the mechanism is implemented at the two end hosts of the communication, so the switches and the rest of the network in between can reuse the existing infrastructure.

## RSS (Reactive Subflow Spraying)

- The packet sequence numbers in each subflow form an arithmetic progression: a packet is placed into a subflow when its sequence number modulo the number of subflows equals the index of that subflow. This makes the pattern of packets in each subflow predictable, which makes fast loss detection easier.
- Periodically, the subflow that is currently performing worst is moved to a new path.

Below is the pseudocode of the RSS sender algorithm, excerpted from the original paper.

```tex
Require: σ: number of RSS subflows; N = log₂(σ)
 1: procedure UpdateEv(sid)
 2:     if PSN-based PFLD is enabled then
 3:         ev[sid] ← low16(nextPsn(sid))
 4:     else
 5:         ev[sid] ← (rand() ≪ N) + sid
 6:     end if
 7: end procedure
 8: procedure OnAck(ack)
 9:     sid ← getSubflowId(ack)
10:     rttSum[sid] ← rttSum[sid] + ack.rtt
11:     samples[sid] ← samples[sid] + 1   ▷ RTT samples this interval
12:     if now ≥ nextRerouteTime then
13:         nextRerouteTime ← now + τ + randomJitter()
14:         active ← { i | samples[i] > 0 }
15:         if active ≠ ∅ then
16:             sid ← worstMeanRtt(rttSum, samples, active)
17:             UpdateEv(sid)
18:         end if
19:         reset(rttSum, samples)
20:     end if
21: end procedure

22: procedure OnPacketSchedule(seqNo)
23:     return ev[seqNo mod σ]    ▷ Round-robin subflow selection
24: end procedure
```

First, look at UpdateEv(sid). Here sid is the subflow id, and this function decides what value a subflow's EV is changed to when the subflow wants a new EV. Now look at the first if branch: it takes the next packet sequence number of this subflow and keeps its low 16 bits. An EV obtained this way lets the receiver easily tell which subflow the packet is on. Within a certain range, the receiver can also recover the full packet sequence number from the low 16 bits, so it knows at which PSN this segment of the subflow on the new path (a section) starts. This is then used for loss detection.

Next, look at OnAck(ack). After an ACK is received, it collects the RTT of each subflow, and at fixed intervals it picks the worst subflow and calls UpdateEv(sid) to move it to a new path.

OnPacketSchedule(seqNo) decides which subflow a packet belongs to and returns the EV of that subflow.

One thing worth noting is that a random jitter is added when nextRerouteTime is computed. Without this jitter, if several flows exist at the same time (each flow containing its own subflows), it is entirely possible that the subflows of several flows all move away from the most congested path at once, the path then becomes idle, and the subflows of those flows all move back again, causing oscillation. In that case link utilization cannot be kept high, and the system cannot reach a stable, balanced state.

## PFLD (Precise Fast Loss Detection)

- Within a subflow, as soon as packets do not arrive in order, the receiver knows that a packet was lost and asks the sender to retransmit. In terms of implementation details, with the EV encoding described in the previous section, the receiver can work out from the EV which subflow a packet belongs to, as well as the first packet sent along the path of this EV, and from these it can determine whether a packet was lost on this path. As a result, changing paths during transmission causes no problems. The key is that the encoding is cleverly designed: the only state the receiver has to store is a bitmap (one bit per packet indicating whether it has been received), which saves memory.
- The mechanism above has problems in some corner cases:
  - If the last packet of a subflow is lost, the mechanism above cannot detect it quickly.
    - After the last packet of each subflow is sent, the sender sends one more header-only tail probe, and this probe carries the PSN of the last packet. If the receiver has not received that data packet, it can send a NACK.
  - If several consecutive packets on a subflow are lost, the loss is hard to detect quickly.
    - When several consecutive packets on a subflow are lost, the receiver does not send a NACK quickly, and recovery has to wait for a retransmission timeout, so the loss is detected slowly. The improvement is to periodically send a header-only probe. Because the probe is small, it is unlikely to be dropped. In addition, two packets on the same subflow may be sent some time apart, so waiting for the next packet to arrive before the receiver NACKs the earlier packets takes a long time; sending a probe periodically shortens the wait before the loss is detected.
  - If a retransmitted packet is lost, the mechanism above cannot handle that either.
    - It is also protected by a probe, which is used to detect the loss of the retransmitted packet in time.
- A headroom buffer can also be reserved specifically for probe packets, which lowers the probability that probe packets are dropped.
  - This requires switch support, though.

## Questions

- Table 1 says that the NIC memory used by Fixed Path is #Paths × 32b ePSN + 512b bitmap. Why can't the expected PSN be read directly from the 512b bitmap? It seems the ePSN is not needed here.

---

*This post was translated from the Chinese original by Claude.*
