```原文
SA WG2 Meeting #177	S2-2610984
12 - 16 October 2026, Prague, Czech	  												was S2-26010309
Source: 	ZTE, Deutsche Telekom, ETRI, CATT, LG Electronics
Title:	[KI#4 bullet 1, interim conclusion] Interim conclusion for KI#4 bullet 1
Document for: 	Approval
Agenda item:	20.6.4
Work Item:	FS_6G_ARC
Abstract of the contribution:.

1.	Analysis and proposals
This paper is the merged paper from the following input contributions.
20.6.4	S2-2610309
P-CR	Approval	23.801-01: [KI#4 bullet 1, interim conclusion] Interim conclusion for KI#4 bullet 1	ZTE	Rel-20	FS_6G_ARC	Baseline for Bullet#1
20.6.4	S2-2609372
P-CR	Approval	23.801-01: [KI#4, bullet#1, Conclusion] Interim conclusion for bullet1, KI#4	CATT	Rel-20	FS_6G_ARC	Merge into S2-2610309
20.6.4	S2-2609529
P-CR	Approval	23.801-01: [KI#4, Bullet#1, conclusions]: Interim conclusions for Bullet #1	Nokia, Ericsson	Rel-20	FS_6G_ARC	Merge into S2-2610309
20.6.4	S2-2609694
P-CR	Approval	23.801-01: [KI#4, bullet#1,2, Conclusion] Interim conclusion for bullet#1,2, KI#4	China Mobile	Rel-20	FS_6G_ARC	Merge Bullet #1 related parts into S2-2610309

Merge Bullet #2 related parts into S2-2610268
20.6.4	S2-2609977
P-CR	Approval	23.801-01: [KI#4, Bullet #1, Conclusion] Interim Agreements update for bullet #1	LG Electronics	Rel-20	FS_6G_ARC	Merge into S2-2610309
20.6.4	S2-2610176
P-CR	Approval	23.801-01: [KI#4, Bullet 1, Conclusion] Interim conclusions for bullet 1	ETRI	Rel-20	FS_6G_ARC	Merge into S2-2610309
20.6.4	S2-2610271
P-CR	Approval	23.801-01: [KI#4, bullet#1, Conclusion] Interim conclusion for bullet#1 KI#4	Huawei, HiSilicon	Rel-20	FS_6G_ARC	Merge into S2-2610309

The following issues are addressed based on the above input paper.
1.1 Protocol for interaction between 6G SMF and 6G UPF
There are 3 options proposed by input paper:
Option 1: PDU Session level control uses PFCP, Node level interaction uses SBI. This is proposed in ZTE paper
Option 2: Full SBI. This is proposed in CATT paper
Option 3: Full PFCP. This is proposed in Nokia/Ericsson paper.
There are also other proposals to add EN and defer the decision.
Proposal 1: Discuss which option can be captured as interim conclusion in the TR. 


1.2 Capability awareness:
The capabilities and services supported by the 6G UPF can be stored in the NRF, or can be exchanged over the 6G N4 interface. This part are discussed in both CATT paper and LG Electronic paper. 
Proposal 2: Discuss whether to capture the both options as interim conclusion in the TR. 

1.3 Other proposals for function split between 6G SM and 6G UP
There are several different proposals to further update the function split, for example in Nokia/Ericsson paper, China Mobile paper, ETRI paper and Huawei paper. 
Proposal 3: Discuss whether to capture these new bullets as interim conclusion in the TR. 


2.	Text proposal
It is proposed to agree the following changes vs. TR 23.801-01:
* * * First Change * * * *
7.1.4	Agreed Principles for KI#4
6GC shall support CP and UP functional split. The following aspects shall be supported for normative work.
Bullet #1: Enhance CP-UP functional split and interaction for better multi-vendor interoperability
Function split between 6G SM and 6G UP:
1.	The CP-UP functional split is maintained in 6G system: a 6G control plane function (6G SM) performs session-management decision making and selects and controls one or more 6G UP functions; the 6G UP function performs packet detection, forwarding, QoS enforcement and usage reporting.
2.	Unnecessary options in CP-UP functional split are removed to simplify CP-UP interactions and multivendor interoperability:
-	6G SMF buffering is not supported in 6GS (according to clause 5.8.2.19 of TS 23.501 [2], SMF buffering is optional in 5GS, whereas UPF buffering is mandatory).
-	6G SMF constructing the End Marker packets in 6GS is not supported (according to clause 5.8.2.9 of TS 23.501 [2], "… constructing of end marker packets can either be done in the SMF or in the UPF.").
3.	The rule-based mechanism (packet detection, forwarding action, QoS enforcement and usage reporting rules) is used as the baseline information model for 6G CP-UP interaction, independently of the protocol chosen for the interface, with enhancements if needed.
Editor’s Note: the above bullet 3 will be coordinated with CT4 WG
4.	For a given PDU Session, one 6G UPF can only be controlled by one 6G SMF/6G SMF Set.

Protocol for interface between 6G SMF and 6G UPF:

Capability awareness:
1.	The capabilities and services supported by a 6G UPF are part of the NF profile of the 6G UPF registered in the 6G NRF, and the 6G SMF becomes aware of them as part of 6G UPF discovery and selection.
2.	The capabilities and services supported by the 6G UPF may be exchanged over the interface with the 6G SMF.

* * * End of Change * * * *
```
以下按原文顺序逐段翻译，保留文档编号、技术缩写和条目结构。文中的“interim conclusion”统一译为“暂定结论”，“Editor’s Note（EN）”译为“编者注”。

---

## 文档信息

**SA WG2 第177次会议**  
**文档编号：** S2-2610984  
**会议时间：** 2026年10月12日至16日  
**会议地点：** 捷克，布拉格  
**原文档编号：** S2-26010309

**来源：** 中兴通讯、德国电信、ETRI、CATT、LG Electronics  
**标题：** [KI#4 第1项，暂定结论] KI#4 第1项的暂定结论  
**文档用途：** 供批准  
**议程项目：** 20.6.4  
**工作项目：** FS_6G_ARC  
**提案摘要：**（原文未提供内容）

## 1. 分析与提议

本文由以下输入提案合并而成。

| 议程项目 | 文档编号 | 类型／用途 | 标题 | 来源 | 版本／工作项目 | 合并安排 |
|---|---|---|---|---|---|---|
| 20.6.4 | S2-2610309 | P-CR／供批准 | 23.801-01：[KI#4 第1项，暂定结论] KI#4 第1项的暂定结论 | 中兴通讯 | Rel-20／FS_6G_ARC | 作为第1项的基准文稿 |
| 20.6.4 | S2-2609372 | P-CR／供批准 | 23.801-01：[KI#4，第1项，结论] KI#4 第1项的暂定结论 | CATT | Rel-20／FS_6G_ARC | 合并至 S2-2610309 |
| 20.6.4 | S2-2609529 | P-CR／供批准 | 23.801-01：[KI#4，第1项，结论] 第1项的暂定结论 | 诺基亚、爱立信 | Rel-20／FS_6G_ARC | 合并至 S2-2610309 |
| 20.6.4 | S2-2609694 | P-CR／供批准 | 23.801-01：[KI#4，第1、2项，结论] KI#4 第1、2项的暂定结论 | 中国移动 | Rel-20／FS_6G_ARC | 将第1项相关内容合并至 S2-2610309；将第2项相关内容合并至 S2-2610268 |
| 20.6.4 | S2-2609977 | P-CR／供批准 | 23.801-01：[KI#4，第1项，结论] 第1项暂定共识的更新 | LG Electronics | Rel-20／FS_6G_ARC | 合并至 S2-2610309 |
| 20.6.4 | S2-2610176 | P-CR／供批准 | 23.801-01：[KI#4，第1项，结论] 第1项的暂定结论 | ETRI | Rel-20／FS_6G_ARC | 合并至 S2-2610309 |
| 20.6.4 | S2-2610271 | P-CR／供批准 | 23.801-01：[KI#4，第1项，结论] KI#4 第1项的暂定结论 | 华为、海思 | Rel-20／FS_6G_ARC | 合并至 S2-2610309 |

基于上述输入提案，本文讨论以下问题。

### 1.1 6G SMF 与 6G UPF 之间交互所使用的协议

输入提案提出了以下三种选项：

**选项1：** PDU会话级控制使用PFCP，节点级交互使用SBI。该选项由中兴通讯的提案提出。

**选项2：** 全部使用SBI。该选项由CATT的提案提出。

**选项3：** 全部使用PFCP。该选项由诺基亚／爱立信的提案提出。

此外，还有提案建议添加编者注（EN），并推迟作出决定。

**提议1：** 讨论可将哪个选项作为暂定结论纳入TR。

### 1.2 能力感知

6G UPF支持的能力和服务可以存储在NRF中，也可以通过6G N4接口进行交换。CATT和LG Electronics的提案均讨论了这部分内容。

**提议2：** 讨论是否将这两种选项均作为暂定结论纳入TR。

### 1.3 关于6G SM与6G UP之间功能划分的其他提议

有若干不同的提议建议进一步更新功能划分，例如诺基亚／爱立信、中国移动、ETRI和华为提案中的相关建议。

**提议3：** 讨论是否将这些新增条目作为暂定结论纳入TR。

## 2. 文本提案

建议同意对TR 23.801-01作出以下修改：

* * * 第一处修改 * * *

### 7.1.4 KI#4 已达成一致的原则

6G核心网（6GC）应支持控制面（CP）与用户面（UP）的功能分离。后续规范性工作应支持以下方面。

**第1项：增强CP-UP功能划分与交互，以更好地支持多厂商互操作。**

#### 6G SM与6G UP之间的功能划分

**1.** 6G系统保留CP-UP功能分离：6G控制面功能（6G SM）负责会话管理决策，并选择和控制一个或多个6G UP功能；6G UP功能负责报文检测、转发、QoS执行和用量报告。

**2.** 移除CP-UP功能划分中不必要的可选项，以简化CP-UP交互和多厂商互操作：

- 6G系统（6GS）不支持由6G SMF进行缓冲。（根据TS 23.501 [2]第5.8.2.19节，在5G系统（5GS）中，SMF缓冲为可选功能，而UPF缓冲为必选功能。）
- 6GS不支持由6G SMF构造结束标记（End Marker）报文。（根据TS 23.501 [2]第5.8.2.9节，“……结束标记报文既可以由SMF构造，也可以由UPF构造。”）

**3.** 采用基于规则的机制（报文检测规则、转发动作规则、QoS执行规则和用量报告规则）作为6G CP-UP交互的基准信息模型，该模型独立于为此接口选择的协议，并可根据需要进行增强。

**编者注：** 上述第3条将与CT4工作组协调。

**4.** 对于一个给定的PDU会话，一个6G UPF只能由一个6G SMF／6G SMF集合（6G SMF Set）控制。

#### 6G SMF与6G UPF之间接口所使用的协议

（原文此处仅有标题，未提供具体内容。）

#### 能力感知

**1.** 6G UPF支持的能力和服务，是该6G UPF在6G NRF中注册的NF配置文件（NF profile）的一部分；6G SMF在进行6G UPF发现和选择的过程中获知这些能力和服务。

**2.** 6G UPF支持的能力和服务可以通过其与6G SMF之间的接口进行交换。

* * * 修改结束 * * *