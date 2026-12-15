---
date: '2026-12-14T23:25:39-08:00'
draft: false
categories:
  - 网络
title: 'Ordered Chaos 阅读笔记'
---

>本笔记是对 Tommaso Bonato 等的论文《Ordered Chaos: Towards Adaptive Multipath Load Balancing with Precise Fast Loss Detection》（[arXiv:2610.41707](https://arxiv.org/abs/2610.41707)，2026）的学习整理。原文以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可发布，文中算法取自原文。文字内容包含我自己的整理与思考。

## 解决的问题

在数据中心中，A主机与B主机通信，有多个路径。如果每一个流内部的所有包都走同一条路径，不同流依据哈希可能选择不同路径，那么同一个流内部的包到达的顺序是有序的，可以利用这种有序做快速的丢包检测，但是这往往不能够实现良好的多路径负载均衡。而如果是随机的包喷洒，则会导致到达无序，因此无法依据到达的顺序快速地判定丢包。其他丢包检测方式，例如packet trimming，仅仅可以检测出由于congestion导致的交换机丢包，而不能检测出链路上包传输错误或者非交换机拥塞造成的丢包。本文提出了一种平衡，把一条通信的流分成子流，每个子流内部到达是有序的，从而可以在实现快速的丢包检测的同时，实现细粒度的负载均衡。

还有一点就是这种机制是在通信两端的节点实现的，所以中间的交换机等通信网络可以复用原本的基础设施。

## RSS(Reactive Subflow Spraying)

- 每一个subflow中的packet的序号是一个等差数列，就是packet序号模subflow的数量等于subflow的序号的packet，放到这个subflow。这样每一个subflow中的packet的规律是可以预测的，从而便于快速检测丢包。
- 会定期给当前状况最差的subflow重新换一条路径

然后下面是RSS发送方算法的伪代码，摘录自原论文。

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

首先看UpdateEv(sid)，这里sid就是subflow id,这个函数决定的是一个subflow想要换EV的时候换成什么值。然后看这里的第一个if分支，它的意思是说，取这个subflow的下一个packet sequence number,然后取它的低16位。这样得到的ev可以方便地让接收端知道这个是哪个subflow上面的，然后也可以在一定范围内从低16位推出完整的packet sequence number,知道这条子流在新路径上的这一段（section）是从哪个 PSN 开始的，从而用于丢包检测。

然后看OnAck(ack)这函数，是收到ack之后，统计每一个subflow的rtt,然后每隔固定的一段时间它就选择最差的一条subflow并且调用UpdateEv(sid)来给它更换路径。

OnPacketSchedule(seqNo) 它是用于选择一个packet是属于哪一个subflow，并返回这个subflow对应的ev。

值得注意的一点是，这里nextRerouteTime在计算的时候加了一个随机抖动。如果不加这个随机抖动，那么如果说有同时有多个flow(每个flow又包含各自的subflow)，那么完全可能，在最拥塞的路径上，几个flow的subflow同时移走，然后这个路径空闲了，几个flow的subflow又都移动回来，造成振荡。这样不能充分保持链路的利用率，也不能达到一种稳定与平衡。

## PFLD(Precise Fast Loss Detection)

- 同一个subflow里面，包一旦没有按照顺序过来，接收端就可以知道丢包了，从而让发送端重传。从实现的细节角度讲，按照上一节所述的EV编码方式，可以从EV中分析出来这个包属于哪一个subflow,以及，按照这个EV走的路径的第一个包，从而确认在这个路径上是否有丢包。这样改变路径的传输过程就不会产生问题。关键还是这里的编码方式设计得比较巧妙，这样子接收端要存储的状态只需要存bitmap就好了(就是对于每一个包用二进制位表示是否收到)，从而更加节省内存。
- 上述机制在一些边界情况下会有问题
  - 一个subflow的最后一个包如果丢包了，不能被上述机制快速发现
    - 在每条subflow最后一个包发完后，再发一个header-only tail probe,并且这个probe带上了最后一个包的psn，从而接收方如果没有接收到之前那个数据包可以发NACK。
  - 如果一个subflow上连续多个包都丢了，那么难以被快速发现
    - 当某条子流上连续多个包都丢了之后，接收端不会快速回NACK，需要等到触发超时重传，这样丢包发现就会比较慢。改进方式为，定期发一个header-only的probe，由于这个probe比较小，不容易被丢包，同时同一个subflow之间两个包之间可能要隔一段时间才发，等到下一个包传过去让接收端回复之前包的NACK要挺久的，而定期发一个probe有助于缩短这个丢包被发现的等待时长。
  - 重传的包如果丢了，也不能通过上述机制解决
    - 也用一个probe保护，用于及时发现重传包的丢失。
- 还可以专门给probe packets 留headroom buffer，这样可以减小probe packets的丢包概率
  - 不过这个需要交换机支持

## 问题

- Fixed Path在表1中说它占据网卡的内存空间是#Paths × 32b ePSN + 512b bitmap，这里为什么不可以直接从512b bitmap上面读取，似乎这里不需要ePSN?
