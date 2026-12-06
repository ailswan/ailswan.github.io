---
layout: page
title: "Day 03 · From Capacity Estimation to Architecture Decisions"
permalink: /systemdesign-review/day-03/
---

[← 返回每日笔记目录]({{ "/systemdesign-review/" | relative_url }})

第 1 周 · 基础框架

## 从容量估算过渡到架构决策

完成 Capacity Estimation 后，简要说明估算结果对架构设计的影响，再过渡到 API Design。

二、你这个 Bank Account Service 例子应该怎么总结？
你已经计算出：
Capacity Estimate	数值	简短指出架构影响
Peak QPS	≈ 3K	需要考虑服务吞吐量和水平扩容
Storage	≈ 77 TB / 7 年	需要考虑交易历史的数据增长、分区和存储策略
Peak Bandwidth	≈ 15 MB/s	评估网络容量，目前没有明显证据显示带宽是主要瓶颈
Peak Concurrency	≈ 300	评估实例容量、连接池和并发处理能力

这里有两个值得注意的细节。

第一，77 TB 是交易历史的估算，不是账户查询功能本身一定需要存储的数据。 如果这道题的范围只是账户查询，而且交易记录由下游系统维护，就不必把交易存储设计作为核心问题。

第二，300 Concurrent Requests 需要假设高峰期间的平均响应时间仍为 100ms。它是平均在途请求量的估算，而不是为了满足 P99 SLO 所需的最大并发容量。

三、面试时我推荐的表达
Capacity Estimation → Architecture → API Design

"Based on these estimates, the system needs to handle around 3K peak QPS and 300 concurrent requests.

The main considerations are service scalability, concurrency handling, and long-term data growth.

I'll keep these capacity requirements in mind when designing the architecture.

For now, let's move on to the core APIs and data model."


四、什么情况下需要当场多说一点？
只有当估算结果直接改变架构方向时，才值得多解释。
情况	你可以补充的判断
100K+ Peak QPS	"We may need to consider horizontal scaling and capacity distribution."
PB-level Storage	"Data partitioning and storage lifecycle management could become important."
Very High Bandwidth	"Network capacity and content delivery may be major considerations."
Very High Concurrency	"Connection management and resource limits will need special attention."
Small QPS / Small Storage	"A relatively simple architecture may be sufficient initially."

这些都是提示性规模，而不是必须使用某种技术的固定阈值。单请求处理成本不同，相同 QPS 对系统的压力可能相差很大。
五、最简短的通用记忆模板
如果你不想记很长的英文，我建议就背这一段：
"Based on these estimates, the main architecture considerations are [Challenge 1] and [Challenge 2]. I'll address them in the high-level design. Now, let's define the core APIs and data model."

比如：
- URL Shortener → Read scalability + Storage growth
- Chat → Concurrent connections + Message throughput
- News Feed → Read scalability + Fan-out
- Search → Query latency + Index capacity
- Bank Account → Reliability + Concurrent downstream calls
最后一个 Bank Account 的 Reliability 主要来自前面确定的 NFR 和业务重要性，而不只是容量数字本身。

所以你 Day 2 的完整流程应该是：

Ask assumptions → Estimate QPS / Storage / Bandwidth → Identify 2–3 architecture considerations → Transition to API Design.

整个 Capacity Estimation 阶段控制在 3–5 分钟就可以。

哪些指标已经大到可能影响架构设计，哪些指标只需要简单提一下。

我建议你采用三档：
- Low（低）：通常不需要特殊架构，简单设计即可。
- Medium（中）：需要考虑容量规划和水平扩容，但不一定需要复杂架构。
- High（高）：值得作为 High-Level Design 或 Deep Dive 的重点。
下面这些都是面试练习用的粗略量级，不是行业统一阈值。它们假设普通 JSON API、常规云基础设施和常见数据库工作负载。实际还要结合单次请求成本、数据访问模式、部署资源和 SLO 判断。
一、最实用的容量分档参考表
指标	Low：一般简单处理	Medium：需要考虑	High：重点讨论
Peak QPS	< 1K	1K–10K	> 10K
Storage（原始数据）	< 100 GB	100 GB–10 TB	> 10 TB
Peak Bandwidth	< 100 MB/s	100 MB/s–1 GB/s	> 1 GB/s
Concurrency（在途请求）	< 100	100–1K	> 1K

这些分档只适合建立数量级直觉。例如 500 QPS 的复杂搜索可能比 20K QPS 的简单缓存查询更难处理；1 TB 的高频事务数据库也可能比 100 TB 的冷对象存储更难设计。


二、每个指标达到什么程度，需要考虑哪些架构？
指标	Low 时	Medium 时	High 时
QPS	普通 API + DB，按可用性需求部署冗余	LB、Horizontal Scaling、连接池容量规划	分布式缓存、读写扩容、分区或削峰（按瓶颈选择）
Storage	普通数据库，配置备份	索引、分区、归档、容量增长规划	Sharding、冷热分层、分布式存储（按访问模式选择）
Bandwidth	常规网络容量通常足够	压缩、CDN、网络容量规划	CDN、流量优化、多区域网络设计
Concurrency	常规请求处理模型	连接池、线程池、资源限制、扩容	异步 I/O、负载分散、背压与连接管理

注意：Low 不等于不需要 Load Balancer、备份或冗余。 这些技术也可能由 Availability、Durability 等 NFR 驱动，而不是由容量大小决定。


三、回到你的 Bank Account 例子，应该重点强调什么？
Capacity Priority Assessment
Peak QPS	3K	Medium
Storage	77 TB	High
Bandwidth	15 MB/s	Low
Concurrency	300	Medium

相对于上面的练习分档，并非真实基础设施的容量评级。
根据这组数据，我会这样判断：

第一：Storage（77 TB）

如果系统确实需要自行保存和查询 7 年的交易历史，那么这是重要的架构挑战。

需要考虑 Partitioning、Archiving、Index、Data Retention，以及未来是否需要 Sharding。

但如果交易历史由其他 Banking System 保存，而你的服务只是查询和聚合数据，那么这 77 TB 不属于你当前服务的直接存储需求，不应该成为重点。

第二：Peak QPS（3K）+ Concurrency（300）

这两个可以合在一起讨论。

3K QPS 不一定特别高，但对于需要调用多个下游 Banking API 的服务，300 个同时在途请求可能造成连接池、线程池或下游并发限制方面的压力。

你可以简短说：
"We need to ensure sufficient service capacity and concurrency handling, especially for downstream API calls."

第三：Bandwidth（15 MB/s）

15 MB/s 约为 120 Mbps。对于很多现代云环境而言，通常不算特别大的带宽，但仍取决于共享链路和实际实例配额。

在这个例子中，除非面试官特别强调网络瓶颈，否则可以简单略过。

四、还有一个更准确的判断方法：看资源使用率
单纯根据 QPS、Storage 等绝对数值，无法完全判断系统是否需要复杂架构。

例如：
同样 3K Peak QPS，不同服务能力
单实例压测吞吐	所需实例数（70% 利用率目标）
100 QPS	43
1,000 QPS	5
5,000 QPS	1

仅根据吞吐量计算的理论实例数，未加入高可用冗余与实例故障后的容量要求；70% 是示例规划目标。
所以你真正应该判断的是：
\[
Resource\ Utilization=\frac{Expected\ Load}{Available\ Capacity}
\]

例如，Peak QPS 只有 3K，但如果数据库极限只能处理 2K QPS，就已经存在容量问题。

反过来，如果系统轻松支持 20K QPS，就没有必要为了 3K QPS 强行设计复杂分片系统。
五、面试中怎样快速决定重点？
我建议使用这个简单的决策规则：
判断条件	面试处理方式
指标很小，而且不会造成明显瓶颈	简单提一下，继续
指标较大，但成熟基础设施可以轻松支持	说明容量需求，留到 HLD
指标会明显影响架构组件或数据分布	作为 HLD 重点
指标可能导致 NFR 无法达标	作为 Deep Dive 重点
业务正确性或故障影响非常严重	即使 QPS 很低，也要重点讨论

你可以背的英文
"Based on the capacity estimates, I'd focus on the areas that are most likely to influence our architecture.

In this case, storage growth and service concurrency deserve more attention, while network bandwidth appears manageable.

I'll keep these considerations in mind as we move into the API and high-level design."
 复制英文

六、最终建议你怎么背？
你的 System Design Capacity Estimation 可以形成两层记忆：

第一层：看数值量级。
- Peak QPS 超过 10K：开始重点关注吞吐量扩展。
- Storage 超过 10 TB：开始重点关注数据增长和访问模式。
- Bandwidth 超过 1 GB/s：开始重点关注网络容量与流量分发。
- Concurrency 超过 1K：开始重点关注并发处理资源。
第二层：看业务特点和 SLO。

这些阈值不是自动触发架构选择的规则。例如一个金融交易系统，即使只有 100 QPS，也可能需要非常严格的正确性、持久性和灾难恢复能力。

最终面试判断公式：

Priority = Scale × Complexity × Business Impact

这是一个思考模型，不是实际的数学公式。

也就是说，你先看规模，再看每次操作有多复杂，最后看这个指标是否会影响核心业务或 NFR。

对于 45 分钟的 System Design 面试，你完成 Capacity Estimation 后，只需要选出 1–2 个真正值得强调的架构挑战，用 20–30 秒总结，然后进入 API Design。
我建议你不要背很多不同句子，而是掌握一个通用结构：

Estimates → Key Challenges → API Design
一、最推荐背诵的通用模板
Universal Transition Script · 15–20 秒

"Based on these estimates, the main architectural considerations are [Challenge 1] and [Challenge 2].

I'll address these in the high-level design.

For now, let's define the core APIs and their request and response structures."
 复制模板

这个模板有三个作用：
1. 让面试官知道你理解计算结果的意义。
2. 表明你知道哪些问题需要留到 HLD 解决。
3. 自然引入 API Design，不会突然切换话题。
二、六道常见系统设计题的过渡句
System	Challenge 1	Challenge 2
URL Shortener	Read scalability	Storage growth
News Feed	Feed distribution	Read scalability
Chat System	Concurrent connections	Message throughput
Search System	Query performance	Index scalability
Payment System	Transaction throughput	Reliable transaction processing
Bank Account Service	Concurrent downstream calls	Data growth（如果自己存储历史）

下面三段尤其值得练习。
例子 1：URL Shortener
"Based on these estimates, the system is read-heavy, so the main considerations are read scalability and long-term storage growth.

I'll address these in the high-level design.

For now, let's define the core APIs for creating and resolving short URLs."
 复制

例子 2：Bank Account Service
"Based on these estimates, we're expecting around 3K peak QPS and roughly 300 concurrent requests.

The main considerations are service scalability and downstream concurrency management.

I'll address these in the high-level design. For now, let's define the core account APIs."
 复制

例子 3：Chat System
"Based on these estimates, the system needs to handle a large number of concurrent connections and messages.

The main challenges are connection scalability and reliable message delivery.

I'll address these in the architecture. Next, let's define the messaging APIs and real-time communication interface."
 复制

注意 Chat 的 reliable message delivery 主要来自前面定义的 NFR，不是仅通过容量估算就能推导出来的。这样把容量挑战与 NFR 联系起来，表达会更完整。
三、交互练习：自己组织过渡句
你可以选择一道题，根据给出的估算数据，说出关键挑战，再练习英文过渡。
Capacity → API Transition Practice
Interview Drill

选择面试题URL Shortener

Capacity Estimation Results

Peak Read QPS ≈ 35K；5-year storage ≈ 9 TB

1. 选择两个最值得强调的架构挑战
[ ] Read scalability
[ ] Storage growth
[ ] Real-time messaging
[ ] Payment correctness

2. 自己写一段 15–20 秒的英文过渡


查看参考答案提交英文点评 

四、面试时怎样说得更像 Senior Engineer？
我建议你练习三种长度，而不是记忆三十种表达。
场景	英文表达	什么时候用
极简版（5 秒）	"With these estimates in mind, let's move on to the API design."	时间紧张，规模简单
标准版（15 秒）	"The main considerations are read scalability and storage growth. I'll address those in the architecture. Next, let's define the core APIs."	大多数题目
进阶版（25 秒）	"Our estimates indicate a read-heavy workload with significant peak traffic. I'll focus on efficient reads and scalability in the high-level design. Before that, let's define the APIs and their access patterns."	需要体现估算如何影响架构

最终建议你只背标准版，并掌握替换关键词的能力。

记忆结构就是：

Based on these estimates → Main considerations → Address in HLD → Define APIs

这样不管遇到 URL Shortener、Chat System、Payment System 还是 Banking API，你都能自然衔接，而不是每次都重新组织整段英文。
