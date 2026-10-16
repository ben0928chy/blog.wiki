```原文
3GPP TSG-WG SA2 Meeting #177				S2-2610985
Prague, CZ, 12th– 16th October, 2026	(revision of S2-xxxx)

Source:	Huawei, HiSilicon, Jio Platform, China Mobile, ZTE, Nokia, Samsung, Interdigital, Ericsson, CATT
Title:	[KI#4, bullet#2, Conclusion] Interim conclusion for bullet#2, KI#4
Document for:	Approval
Agenda item:	20.6.4
Work Item / Release:	FS_6G_ARC / Rel-20
Abstract of the document:
This paper proposes conclusion for bullet#2 of KI#4.
1. Introduction/Discussion
This paper proposes conclusion for bullet#2 of KI#4. The following papers are merged into this paper:
S2-2609694
S2-2609434
S2-2609373
S2-2609543
S2-2609765
S2-2610044
S2-2610310
S2-2609557
2. Text Proposal
It is proposed to capture the following changes vs. TR 23.801-01-090.
* * * * First change * * * *
7	Interim agreements
7.1	Agreed Principles
7.1.4	Agreed Principles for KI#4
Bullet #2: Enhance user plane flexibility (by user plane function (re)selection) for different service requirements, session continuity and mobility with consideration of user plane function capability and path performance between access network and data network.

Interim agreements for bullet#2 of KI#4 are as follows:
1.	One NF type (i.e. xUPF) performs the 6G UP function. One reference point is defined between the UP NF(s) and the 6G SM NF(s) that select and control the UP function.
Editor's note: The SM procedures and definition of xSMF is dependent on KI#1. 
NOTE X:	Whether "6G XXX" or "xXXX" or other form of designation is used for the NFs and reference Points will be determined based on architecture conclusion.
2.	The xUPF includes the following functionalities. Some or all of the xUPF functionalities may be supported in a single instance of a xUPF:
-	Anchor point for Intra-/Inter-RAT mobility (when applicable).
-	Allocation of UE IP address/prefix (if supported) in response to SMF request.
-	External PDU Session point of interconnect to Data Network.
-	Packet routing & forwarding (e.g. support of Uplink classifier to route traffic flows to an instance of a data network).
-	Packet inspection (e.g. Application detection based on service data flow template, IP or MAC filter-based packet detection functionality).
-	User Plane part of policy rule enforcement, e.g. Gating, Redirection, Traffic steering).
-	Lawful intercept (UP collection).
-	QoS handling for user plane, e.g. UL/DL rate enforcement.
-	Downlink packet buffering and downlink data notification triggering.
-	Service specific functionality (e.g.PDU set handling, MoQ relay, , CONNECT-UDP HTTP client functionality etc).
NOTE X1:	What new service specific functionality is to be supported depends on the outcome of other KIs such as e.g. KI#5 (QoS). 
Editor's note:	The above list is not complete, and additional functionality can be added.
	The user plane of a PDU session may consist of one or more xUPFs with a single xUPF interfacing 6G RAN, for example, to allow different paths for traffic of different services, to split the UP functionality for a PDU Session among different xUPF instances. It is an xSMF decision to determine how the UP functionality for a PDU Session is distributed among the xUPF(s) serving a PDU Session and xSMF provides the corresponding instructions to the xUPF(s).
	The 6G UPF performs UP processing functionality for a PDU Session by following the instructions received from xSMF. 
For a PDU Session in 6G, the following xUPF roles can be present:
-	xUPF having the interface towards RAN, detecting and forwarding traffic between RAN and anchor UPF. A single xUPF interfaces 6G RAN.
-	xUPF acting as anchor UPF supporting interface towards DN, detecting and forwarding traffic
-	xUPF acting as anchor UPF may forward traffic to another xUPF that has an interface to the DN and performs service specific treatment functionality to provide specific treatment for UE traffic. 
Editor's note: Whether and how the UPF performing service specific treatment in the last bullet is treated as a separate role is FFS
Editor’s Note: additional xUPF roles are FFS.
NOTE X2: the name of the above mentioned xUPF roles is FFS.
NOTE X3: The definition of Session Management Function for the control of xUPFs is to be discussed under KI#1.
NOTE X4: It assumed there is no chaining for xUPF supporting service specific treatment functionality in a PDU Session.
For a PDU session in 6G, a single xUPF having the interface towards RAN, anchor UPF and interface to DN, and any of the required UP functionalities is preferred to be selected, if such a xUPF cannot be selected, then separate xUPFs with different roles can be selected with a single xUPF interfacing 6G RAN.
3.	UP path (re)selection based on path performance:
-	Support path performance measurements between RAN and xUPFs and between xUPFs and the application server, e.g. incorporating transmission latency, jitter etc. The path measurement results are considered for selection of xUPFs for a 6G PDU session.
Editor’s Note: Which QoS parameters to measure are FFS.
Editor’s Note: How to maintain path performance measurement information (e.g. if a dedicated NF is needed) is FFS.
Editor’s Note: Updates due to non-3GPP access will be based on the KI#11 outcomes.
* * * * End of changes * * * *

```
以下按原文顺序逐段翻译，保留文档编号、技术缩写和条目结构。文中的“interim conclusion”统一译为“暂定结论”，“Editor’s Note（EN）”译为“编者注”。

---
以下按原文顺序逐段翻译，保留技术缩写、条目结构及编者注。“FFS（For Further Study）”统一译为“有待进一步研究”。

---

## 文档信息

**3GPP TSG-WG SA2 第177次会议**  
**文档编号：** S2-2610985  
**会议地点：** 捷克，布拉格  
**会议时间：** 2026年10月12日至16日  
**修订自：** S2-xxxx

**来源：** 华为、海思、Jio Platform、中国移动、中兴通讯、诺基亚、三星、InterDigital、爱立信、CATT  
**标题：** [KI#4，第2项，结论] KI#4 第2项的暂定结论  
**文档用途：** 供批准  
**议程项目：** 20.6.4  
**工作项目／版本：** FS_6G_ARC／Rel-20

**文档摘要：**  
本文提出KI#4第2项的结论。

## 1. 引言／讨论

本文提出KI#4第2项的结论。以下提案已合并至本文：

- S2-2609694
- S2-2609434
- S2-2609373
- S2-2609543
- S2-2609765
- S2-2610044
- S2-2610310
- S2-2609557

## 2. 文本提案

建议将以下修改纳入TR 23.801-01-090。

* * * 第一处修改 * * *

## 7 暂定共识

### 7.1 已达成一致的原则

### 7.1.4 KI#4 已达成一致的原则

**第2项：** 考虑用户面功能的能力以及接入网与数据网之间的路径性能，通过用户面功能的选择／重选，增强用户面的灵活性，以满足不同的业务需求、会话连续性和移动性要求。

KI#4第2项的暂定共识如下：

### 1. 用户面NF类型及参考点

由一种NF类型（即xUPF）执行6G UP功能。在用户面NF与选择和控制用户面功能的6G SM NF之间，定义一个参考点。

**编者注：** SM流程以及xSMF的定义取决于KI#1。

**注X：** NF和参考点采用“6G XXX”“xXXX”还是其他形式的命名，将根据架构结论确定。

### 2. xUPF的功能及角色

xUPF包含以下功能。单个xUPF实例可以支持其中部分或全部功能：

- 作为RAT内／RAT间移动性的锚点（如适用）。
- 响应SMF请求，为UE分配IP地址／前缀（如果支持）。
- 作为PDU会话与外部数据网互连的连接点。
- 报文路由与转发，例如支持上行分类器，将业务流路由至某个数据网实例。
- 报文检查，例如基于业务数据流模板的应用检测，以及基于IP或MAC过滤器的报文检测功能。
- 执行策略规则中的用户面部分，例如门控、重定向、流量引导。
- 合法监听（用户面数据采集）。
- 用户面的QoS处理，例如上行／下行速率控制。
- 下行报文缓冲及下行数据通知触发。
- 业务特定功能，例如PDU集处理、MoQ中继、CONNECT-UDP HTTP客户端功能等。

**注X1：** 需要支持哪些新的业务特定功能，取决于其他关键问题（KI）的研究结果，例如KI#5（QoS）。

**编者注：** 上述列表尚不完整，可以增加其他功能。

一个PDU会话的用户面可以由一个或多个xUPF组成，其中仅有一个xUPF与6G RAN对接。例如，这种方式可以为不同业务的流量提供不同路径，或者将一个PDU会话的用户面功能分配到不同的xUPF实例上。由xSMF决定如何在为该PDU会话提供服务的各个xUPF之间分配用户面功能，并由xSMF向这些xUPF下发相应指令。

6G UPF遵循从xSMF接收到的指令，为PDU会话执行用户面处理功能。

对于6G中的一个PDU会话，可以存在以下xUPF角色：

- **具有面向RAN接口的xUPF：** 检测并转发RAN与锚点UPF之间的流量。仅有一个xUPF与6G RAN对接。
- **充当锚点UPF的xUPF：** 支持面向数据网（DN）的接口，并进行流量检测和转发。
- 充当锚点UPF的xUPF可以将流量转发给另一个xUPF；后者具有连接DN的接口，并执行业务特定处理功能，为UE流量提供特定处理。

**编者注：** 是否以及如何将最后一项中执行业务特定处理的UPF视为一种独立角色，有待进一步研究。

**编者注：** 其他xUPF角色有待进一步研究。

**注X2：** 上述xUPF角色的名称有待进一步研究。

**注X3：** 用于控制xUPF的会话管理功能的定义，将在KI#1下讨论。

**注X4：** 假设一个PDU会话中，支持业务特定处理功能的xUPF之间不存在链式串接。

对于6G中的一个PDU会话，应优先选择一个同时具有面向RAN的接口、充当锚点UPF、具有连接DN的接口，并支持所需用户面功能的单一xUPF。如果无法选择到这样的xUPF，则可以选择承担不同角色的多个独立xUPF，但仍仅由一个xUPF与6G RAN对接。

### 3. 基于路径性能的用户面路径选择／重选

- 支持对RAN与xUPF之间，以及xUPF与应用服务器之间的路径性能进行测量，例如传输时延、抖动等。在为6G PDU会话选择xUPF时，应考虑路径测量结果。

**编者注：** 需要测量哪些QoS参数，有待进一步研究。

**编者注：** 如何维护路径性能测量信息，例如是否需要专门的NF，有待进一步研究。

**编者注：** 因非3GPP接入而需要作出的更新，将基于KI#11的研究结果。

* * * 修改结束 * * *