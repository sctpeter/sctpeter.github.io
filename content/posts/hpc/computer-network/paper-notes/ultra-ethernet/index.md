---
date: '2026-11-26T02:22:47-08:00'
draft: false
categories:
  - 网络
title: 'Ultra Ethernet’s Design Principles and Architectural Innovations 学习笔记'
---

> 本笔记是对 Torsten Hoefler 等的论文《Ultra Ethernet's Design Principles and Architectural Innovations》（[arXiv:2508.08906v1](https://arxiv.org/abs/2508.08906v1)，2025）的学习整理。原文以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可发布，文中图片取自原文。文字内容包含我自己的整理与思考。

## 读论文方法心得

- 遇到不懂的其实可以先标记一下然后继续往下读，很多时候下面有解释
- 如果说一个文章你看到摘要就对文章做什么基本知道，并且很熟悉具体领域，确实可以用Ai读。但是对于这种综述式的，有很多概念需要去理解的文章，最好还是要自己读，自己写批注与记笔记，否则难以实现深刻的理解。

## 提出UE的动机

相比于IB，以太网在数据中心有更广泛的生态基础。RoCE可以让IB跑在以太网上，采用priority flow control (PFC)来让网络变得无损。但是，这种方案存在如下问题：

- PFC为了无损，需要的headroom buffer比较大，并且可能导致congestion spreading 还有head-of-line blocking
- 包的有序传递阻碍了多路径负载均衡的可能性
- IB设计之初采用无损是因为当时的网卡计算能力很差，处理不了复杂逻辑，而把这些逻辑交给cpu就破坏了RDMA的不打断cpu的原则。但是现在网卡已经可以处理一定的计算逻辑了。

UE是是基于以太网，设计的新一代高性能网络规范

## 网络的类型

- 下图给网络进行了分类，然后ultra ethernet主要针对backend network进行了优化。frontend与local都有较为良好的解决方案，并且不同类别网络的优化目标不同。所以UE主要针对backend network进行优化。

![image-20261124222316574](image-20261124222316574.png)

## 基础概念

**Fabric Endpoints(FEP)** : 类似于传统的网卡，相当于终止UE传输层两端连接的逻辑主体。

**队头阻塞（Head-of-Line blocking）**：队列最前面的包因为某种原因走不了，导致排在它后面的包也走不了，即使后面这些包要去的方向是畅通的。

**通配符匹配(wildcard matching)**

- MPI通过三个关键字段匹配消息，Communicator, Source, Tag
- 通配可以对某个具体的匹配不指定某字段，例如MPI_ANY_SOURCE，MPI_ANY_TAG
- MPI要求对于同一发送进程连续发出的两条消息，如果它们都满足同一个接收条件，那么先发送的消息优先匹配。

**ECN（Explicit Congestion Notification，显式拥塞通知）**：

交换机在经过这个队列的包的IP 包头里，在交换机的出口的包上，按照一定概率(一般来说，队列越长，这个概率就越大)把 ECN 字段置为"经历了拥塞"。包照常转发，不丢。包到达目标端，目标端在确认包里把这个标记带回给发送方。发送方看到标记，知道路径上有拥塞，并且可以依据标记ECN的包的数目多少来判断拥塞情况，从而调整发送窗口。

## ECMP Packet Spraying

- ECMP是Equal-Cost Multi-Pathing的意思
- 发送端的EV(Entropy Value)作为输入喂给一个哈希函数，来决定具体走哪条路径。同一个EV在没有故障的情况下会走同一条路径。
- 如果用了UDP header 它的source port被用作EV，如果不是，和UDP header的source port的同一个位置的值被用作EV
- 可能产生哈希冲突，并且在需要按照顺序传输的时候，更具有挑战性

## Ultra Ethernet Profiles

分为三种profile: HPC, AI Full, AI Base

HPC: 支持wildcard tag matching

AI Full:不支持wildcard tag matching，支持exact tag matching。和AI Base都支持deferrable sends(下文提及时会定义),从而对网卡独立完成传输有帮助。

AI Base既是AI Full的子集，也是HPC的子集。

FEP可以通告多个profile然后协商使用哪个profile进行通信。

## Ultra Ethernet Architecture

![image-20261124231513860](image-20261124231513860.png)

- 结构图如上，具体细节会在后面介绍

## UE传输层子层的介绍

### Transport Semantics Sublayer (SES)

#### addressing

- 寻址的几个要素
  - IP addresses (the Fabric Address, or FA)：去定位具体的FEP
  - JobID: 一个job是一个大规模的并行的作业，他可以跨越不同节点，在一个节点上可以有多个进程。
  - process identifiers: 对应到这个节点上的具体进程
  - resource index(RI)
    - 一个进程内多个RI，用于寻址特定内容
- 寻址模式的分类见下图

![image-20261125000256213](image-20261125000256213.png)

- Absolute addressing用于服务端，客户端应用，这类应用没有job,所以job字段可以用于认证。

#### Messaging and Matching

一个 RI 对应一个接收队列，队列里排着很多接收请求（entry），每个请求各带一块缓冲区。我们需要确定具体放到哪个缓冲区中，需要用包头字段匹配(不带标签的消息按接收请求登记的先后顺序使用)。非预期消息(没有匹配到接收请求)可以丢弃或者用其他方式处理

match bits(matching key)

- communication context
- a message tag.

initiator ID (32b)

- source rank

#### Handling Large Unexpected Messages

非预期信息(Unexpected Messages): 接收方还没有接收请求的时候，发送方就已经把消息发送过来了。

非预期信息在接收方暂存的代价：占用接收方内存，以及需要多一次内存拷贝。

对于小的非预期消息，可以在接收方暂存。但是大的非预期消息，暂存的代价会比较大，所以需要一个不同的机制。文中把大消息定义为超过当前发送窗口的消息(大小可以定义为eager limit$S_e$)。

##### HPC Rendezvous

- 小消息直接发了
- 大消息发送分两步
  - 先发送一段不超过eager limit大小的消息，还有剩下的数据地址
  - 然后接收方在有接收请求的情况下，用RMA read去主动读取这些消息。
  - 由于发送方在发送之前不知道是否会是unexpected，所以大消息一律这么做。不过，对于expected消息，第一个packet到的时候，接收端就可以开始调用RMA read了，此时还有传过来的消息在途，所以对性能的影响没那么大。

示意图如下：

![image-20261125010317406](image-20261125010317406.png)

##### Deferrable Send

- 对于预期消息，就像普通发送一样直接接收
- 对于小的非预期消息，接收方在一个packet的header中读取它的总大小后，可以决定自行缓存这个非预期消息
- 对于大的非预期消息，接收方先通知发送方停止发送，并暂存部分消息。等接收请求来了以后，可以请发送方继续发送。
- 优点
  - 没有RMA操作，所以对硬件要求不高，适合hardware offload
  - 不需要预先定下开头部分的大小，发送量始终跟随当前发送窗口（对比 rendezvous）
  - 对于预期消息，不会像HPC Rendezvous那样接收端主动去读导致利用的有效链路带宽下降。

![image-20261125181917756](image-20261125181917756.png)



##### Receiver Initiated

接收方先发一个包告诉发送方如何进行RMA write,然后发送方主动把包发过去。

![image-20261125182302897](image-20261125182302897.png)

##### 三种方式的传输延迟计算

- 假设接收方仅仅会暂存非预期消息的header。(UE也允许什么都不存，或者暂存部分payload,但是暂存payload的还会带来额外的一次消息复制)

- 存储header以后，接收请求到了才可以向发送方发去消息，否则发送方会超时等

- 变量定义
  - $\alpha$ : $\frac{1}{2}RTT$
  - $\beta$: inverse bandwidth(time per byte)
  - s: 消息大小
  - 发送时间：$t_s$
  - 接收请求发出的时间: $t_r$

| t_s 所在的段              | Rendezvous    | Deferrable send | Receiver initiated |
| ------------------------- | ------------- | --------------- | ------------------ |
| ① t_s < t_r − α           | t_r + 2α + βs | t_r + 2α + βs   | t_r + 2α + βs      |
| ② t_r − α ≤ t_s ≤ t_r + α | t_s + α + βs  | t_s + α + βs    | t_r + 2α + βs      |
| ③ t_s > t_r + α           | t_s + α + βs  | t_s + α + βs    | t_s + α + βs       |

然后这个表格上推导的时间与原论文不同，原论文表格如下但是我并不理解。

![image-20261125190831544](image-20261125190831544.png)

#### RMA read/write

write

- 直接用完整的地址去写，包括destination address , Job ID, PIDonFEP, resource index, target memory key, offset

read

- RMA read 是发起端（initiator）向目标端（target）要数据。请求从发起端发到目标端，数据从目标端流回发起端。所以在读操作中，真正往外发大量数据的是目标端。
- 只有发起端保存状态，然后逐包地去读，可以和其他发起端交叉地去读，这样在reader之间显得更加公平。

UE

- 在有损状况下分为bulk data还有control  traffic这两个流量类别，来保障控制流量的传输
- UE也可以做成无损。此时把流量类别分成另外两种避免死锁。

死锁原因：RMA read有读请求与读答复，然后每一个端点的网卡上发送的缓冲区与接收的缓冲区是分开的，但是发送与接收缓冲区内部的读请求与读答复是不分开的。当A与B互相通信时，A与B的接收队列中，都有读请求在最前面，然后这个读请求需要读答复放到各自的发送队列中才可以被拿去，但是此时发送队列满了，而由于对面的接收队列满了发不出去，对面接收队列最前面也是读请求，也无法从对面接受队列中移除。导致了死锁。

|                | InfiniBand / RoCE                                            | UE lossless                                            |
| -------------- | ------------------------------------------------------------ | ------------------------------------------------------ |
| 做法           | 目标端为每条连接（QP）预留槽位，存放待答复的读请求；发起端的未答复读请求数不得超过配额。预留槽位是独立于发送缓冲区与接收缓冲区的单独的位置。 | 读请求和读答复各走一个流量类别，每个类别有独立的缓冲区 |
| 断开死锁的位置 | 请求总能被收下                                               | 答复总能发出去                                         |

UE 这样选的两个好处：

1. **缓冲开销不随对端数量增长。** 流量类别的缓冲区按端口设置，由所有流量共用，数量取决于端口数和类别数。预留槽位按连接设置，数量随连接数增长，空闲时也占着。
2. **没有每条连接的读配额。** 发起端可以连续发出大量单包读请求，把链路填满。约束来自发起端的限速和目标端的拥塞窗口，两者的配合由各实现自行处理。

### Transport Packet Delivery Subsystem (PDS)

- Packet Delivery Contexts (PDCs): 一个 PDC 是一个 FEP 为了与某一个对端 FEP 可靠地收发包而保存的一组状态；它在第一个包出现时动态建立，空闲后释放。
- 传输模式
  - Reliable Unordered Delivery (RUD)
    - 可以通过应用层通信库指定好match bits，然后再由传输层匹配的方式，实现类似有序的效果
    - 支持packet spraying，是推荐的用法
  - Reliable Ordered Delivery (ROD)
  - Unreliable Unordered Delivery (UUD)
  - Reliable Unordered Delivery for Idempotent Operations (RUDI)
    - Idempotent Operations (RUDI)是幂等操作，就是说同一个操作执行多次依旧不影响结果。这样接收方不用过滤已经收过的包，从而接收方不用保持状态，可扩展性更强。
- 通信流程

![image-20261125215215766](image-20261125215215766.png)

| 记号                                      | 含义                        |
| ----------------------------------------- | --------------------------- |
| TX / RX                                   | 发出 / 收到                 |
| PSN(package sequence number)              | 包序号                      |
| SPDCID(source packet delivery context ID) | 发这个包的那一端的 PDC 编号 |
| DPDCID(destination ...)                   | 收这个包的那一端的 PDC 编号 |
| ACK n                                     | 对包序号为 n 的包的确认     |
| CLS                                       | 关闭命令                    |

上图中右侧的PDCID的19是PSN 4 SPDCID 7的那个包到达后，Target端给新分配的。

**一个包到达后的处理顺序**

1. PDS 先处理：按 PDC ID 找到（或新建）PDC，检查 PSN，记入位图，安排 ACK。
2. 再交给 SES：读包里的 JobID → PIDonFEP → RI，找到目标进程里的队列或缓冲区。

丢包

- 拥塞造成的丢包
- 包传输错误造成的丢包
- 手动配置造成的丢包

快速丢包检测

- 常规处理办法是丢包后经过一个timeout然后重传，但是timeout设置太小可能导致在交换机中的包被当做timeout重传，timeout时间设置得太大又容易导致等待时间的浪费。所以找到一个合适的timeout时间比较困难。UE采用了其他丢包检测方式。
- packet trimming
  - 交换机把原本想要丢包的包去除payload后继续传输header，并且header传递的优先级可能更高。接收端收到后立马向发送端请求重传。
- Out-of-order count
  - 比较最近一个收到的包的PSN和最早的没有收到的包的PSN，如果差距过大就推断有丢包产生
- EV-based
  - 每一个EV对应一条固定的路径，在这个路径上包是按照顺序传输的
  - 发送端维护一个(EV,PSN)的对，然后收到ACK以后比较这个EV上发出的最早还没有被确认的PSN，如果对不上，则说明有丢包了。

一些细节

- 目标端在回复ACK的时候，不一定对每一个包一个ACK可以用cumulative ACK (CACK)或者其它ACK聚合方式等。
- 接收端需要用bitmap存储当前PDC有哪些packet是到了的，从而实现以下功能
  - 识别重复包。 重传可能是误判引起的，原包和重传包会都到达。目标端不记录的话，同一个包会被处理两次，对原子加这类操作结果就错了。
  - 判断消息完成。一条消息的所有包都到齐了，目标端才能向应用报告完成。
  - 算出 CACK。要知道连续收到了哪里，必须有到达记录。
- 为了避免接收端的bitmap过大，可以加一个Maximum PSN Range。然后当发送端需要发送的包更多时，可以循环使用bitmap

### Transport Congestion Management Subsystem (CMS)

CMS这一层的功能

- congestion control(CC)
- load balancing(LB)

Congestion Control Context (CCC)

- 用于拥塞控制的状态信息
- 两个FEP之间的同一流量类别的所有PDC都可以受到同一个CCC管理

具体的拥塞控制方式

- Network Signal-based Congestion Control (NSCC)
  - 依靠ECN与RTT来判断拥塞情况。但是ECN需要大量包来较为准确地判断，RTT则反馈比较慢(包本身也需要经过延迟的那段距离)
- Receiver Credit-based Congestion Control (RCCC)
  - 由接收端给发送端credit，发送方发送时降低自己的credit，然后收到credit时提升。这样有多少包在途可以由接收端控制。这个对incast流量特别好。
- 这两种方式可以共存
- Destination Flow Control
  - 用于减少非网络导致的丢包
  - 当接收端感到压力时，在RCCC它可以直接减小接收端发放额度的速率，在NSCC中接收端也会给发送端发送相应的信号来控制发送端的窗口。

Load Balancing for RUD/RUDI traffic

-  oblivious spraying与fast loss detection 可以一起工作。
-  oblivious spraying在某个路径有别的流量经过导致拥塞的时候，效果会变差，因为此时它还是随机均匀分配路径的。但是对于那些不需要保序的流量来说，可以维护一组EV，然后优先选择表现好的EV来发送。
- EV选择机制方式示例
  - 方式一：选择已经有回来的ACK的EV发送，不然选择一个新的EV。
  - 方式二：维护一个EV的bitmap，本地记录这个EV是否发生拥塞。记录为拥塞并且被跳过的EV在下一轮中记号会被取消。

### Transport Security Subsystem (TSS)

- 它是可选的，等我以后工作中用到再去读吧

### Link Layer Features

- UE最大的贡献是传输层的贡献。除了传输层之外，UE还提供了链路层的2个可选的功能。
- Link Level Retry (LLR)
  - 同一个链路都是按顺序发的，然后接收端收到后会给ACK。如果发现没有按照顺序怀疑丢包了，那么接收端会发NACK要求发送端重传。重传用简单的go-back-N
  - 单一链路重传速度快，代价小，所以就用了这样的比较简单的协议。
- Credit Based Flow Control (CBFC)
  - 如果只有LLR，一帧进入交换机后的经过是：
    1. 端口收到帧，校验通过，链路层确认。
    2. 交换机查转发表，决定从哪个端口出去。
    3. 把帧放进出端口的队列。队列满了，就在这里丢弃。
  - UE也兼容无损，对于需要无损的使用场景，可以启用CBFC链路层。
  - CBFC可以用于防止拥塞造成链路层丢包，使链路接近无损，它相比于PFC做了优化。
- 链路层的有损依然是UE的主动设计选择
  - 无损可能造成head-of-line blocking，可能造成大量缓冲区的浪费
  - 兼容传统以太网
  - 有一些高效地处理丢包的思路

## 其他细节

- NSCC 和 RCCC 都是乐观的，以满速起步，起始窗口是 "a window that is at or slightly larger than the BDP"，这个BDP(bandwidth delay product)是先统一配置然后依据具体情况调节的。
- NSCC 被设计成能与基于 ECN 的负载均衡配合。只有 ECN、延迟不高的轻度拥塞，NSCC 不作反应，理由是这种情况要先给负载均衡绕开的机会，再降总速率。收到带拥塞标记的 ACK 后，该 EV 至少一个 RTT 内不再使用；但多数路径都拥塞时，认为信号已饱和，跳过拥塞路径不再有效，交给总窗口去降。

更多细节见 [Ultra Ethernet Specification v1.0.1](https://ultraethernet.org/wp-content/uploads/sites/20/2025/09/Updated-9.5.25-UE-Specification-1.0.1.pdf)。

## 我的思考与疑问

- 原文中3.1.3的表格与我分析出来的不一样，原文表格如下
  - 正文的定义：expected 是 t_s ≥ t_r − α，unexpected 是 t_s < t_r − α，但是下面AI Min实际计算的定义似乎不是这样的。另外，正文里把AI Min叫做AI Base
  - 然后是这个计算出来的时间和我自己计算出来的时间也不一样。在上文笔记里的表格中写了我计算出来的结果

![image-20261126010508588](image-20261126010508588.png)

- 文章中在介绍ROD的时候提及，"Here, a simple protocol could send all the eager portions of rendezvous messages over a ROD channel and issue the read portion over a RUD channel"，然后我在思考是否可以发送方给每条消息编号，接收方收到开头部分后先按编号排好序，再去做匹配。这样开头部分就不必走 ROD。但是我不知道这样做在接收端会有多大的开销，是否值得。
