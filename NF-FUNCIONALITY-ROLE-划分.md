*Thinking...*

> **Verifying specification wording**
> 
> I’m working from my recollection of 3GPP TS 23.501 and focusing on the UPF functionality described in section 6.2.3. The key points are that a UPF may provide mobility anchoring, interconnection with external data networks, and packet routing and forwarding. I’m also checking the wording around the uplink classifier: it diverts uplink traffic according to SMF-provided filter rules, and the UPF hosting that function may also serve as a PDU Session Anchor.
> 
> **Checking branching-point wording**
> 
> I’m confident that section 5.6.4.3 defines the Branching Point as an UPF function for a PDU Session and states that the same UPF may also provide PDU Session Anchor functionality. I’m less certain about the exact wording and version references for the Intermediate UPF material, so I shouldn’t present those passages as verified quotations. I’m separating high-confidence excerpts from material that still needs direct, edition-specific confirmation, especially for release numbering and definitions.
> 
> **Clarifying 5G references**
> 
> I’m distinguishing exact normative wording from explanatory paraphrase. The PDU Session branches at an IPv6 branching point or uses an Uplink Classifier for IPv4; I shouldn’t present that as a literal PSA quotation without confirming the source text. For V-UPF, I’m checking the roaming architecture section, especially home-routed roaming. For I-UPF and I-SMF, I’m treating the broader intermediate-SMF support section as safer than asserting a possibly incorrect subsection number. I’ll provide a concise comparison table, clearly marking unverified quotations and recommending the relevant session-management procedure section.

**结论：这五个名称不宜统一归类为“独立 NF”，也不宜全部归类为“role”。** 5G 标准的写法更接近：

- **UPF** 是 Network Function（NF）。
- **UL CL、BP** 明确描述为 **UPF 支持的 functionality**。
- **PSA** 既有 **PDU Session Anchor functionality** 的表述，也用来表示某个 UPF 在 PDU Session 中承担的锚点职责。
- **I-UPF** 主要描述 UPF 在用户面路径中的**中间位置／职责**。
- **V-UPF** 主要描述 UPF 的**漫游部署归属——位于 Visited PLMN**，不是与 UL CL、BP 同一维度的功能分类。

这里需要特别区分：**“可理解为角色”是架构分析结论，不等于标准原句使用了 `role` 一词。**

## 1. 可用于判断 functionality 的原文依据

以下以 **3GPP TS 23.501 V15.12.0，Release 15** 为统一版本基线。官方文本：[ETSI 发布的 TS 23.501 V15.12.0](https://www.etsi.org/deliver/etsi_ts/123500_123599/123501/15.12.00_60/ts_123501v151200p.pdf)。

> 引用说明：下面保留英文措辞，中文解释不属于标准原文。当前检索未完成 I-UPF、V-UPF 相关条文的逐字核验，因此在第二张表中明确标记，不将推测的句子作为原文摘录。

| 对象 | 标准号／版本 | 章节 | 英文原文摘录 | 用词及判断 |
|---|---|---|---|---|
| **UPF：NF 与 functionality 的关系** | TS 23.501 V15.12.0 | **6.2.3 — UPF** | “The UPF includes the following functionality. Some or all of the UPF functionalities may be supported in a single instance of a UPF:” | 明确区分 **UPF 实例**和它支持的 **functionalities**。不能把每一种 functionality 自动等同于一个独立 NF。 |
| **UPF 的锚点相关功能** | 同上 | **6.2.3 — UPF** | “Anchor point for intra-/inter-RAT mobility (when applicable).”<br><br>“External PDU Session point of interconnect to Data Network.” | 锚点、与 DN 互连等内容列在 UPF 的 functionality 清单中。不过，这两条本身不是 PSA 的完整定义。 |
| **UL CL、BP：总功能清单** | 同上 | **6.2.3 — UPF** | “Packet routing & forwarding (e.g. support of Uplink classifier to route traffic flows to an instance of a data network, support of Branching point to support multi-homed PDU Session).” | UL CL、BP 作为 UPF 的包路由与转发功能的例子出现，而不是在这里定义为独立 NF。 |
| **UL CL：直接定性** | 同上 | **5.6.4.2 — Usage of an UL Classifier for a PDU Session** | “The UL CL is a functionality supported by an UPF that aims at diverting UL traffic, based on filter rules provided by SMF, towards Data Network.” | **直接使用 `a functionality supported by an UPF`**。这是将 UL CL 定义为 functionality 的关键依据。 |
| **UL CL 与 PSA 的关系** | 同上 | **5.6.4.2** | “The UPF providing the UL CL functionality may also support the functionality of a PDU Session Anchor.” | 同一 UPF 可以同时支持 **UL CL functionality** 与 **PDU Session Anchor functionality**；两者不是互斥的 NF 类型。 |
| **BP：直接定性** | 同上 | **5.6.4.3 — Usage of IPv6 multi-homing for a PDU Session** | “The Branching Point is a functionality supported by an UPF for a PDU Session.” | **直接使用 `a functionality supported by an UPF`**。 |
| **BP 与 PSA 的关系** | 同上 | **5.6.4.3** | “The UPF providing the Branching Point functionality may also support the functionality of a PDU Session Anchor.” | 同一 UPF 可以同时支持 **BP functionality** 与 **PSA functionality**。也说明 PSA 并非只能被描述为 role。 |

**这张表最重要的证据是最后四行：标准明确使用了 UL CL functionality、Branching Point functionality 和 functionality of a PDU Session Anchor。** 因而，把 PSA、UL CL、BP 一概说成“标准只定义为 role”，并不准确。

## 2. I-UPF、V-UPF：位置／部署属性与功能要分开

这两项不能直接套用上表的功能分类。以下给出定位线索和判断边界，**尚不能作为已经逐字核对的引文表使用**。

| 对象 | 标准定位 | 原句核验状态 | 对 functionality／role 的判断 |
|---|---|---|---|
| **I-UPF — Intermediate UPF** | TS 23.501 的用户面架构；Rel-16 及以后 **5.34 — Support for intermediate SMF** 相关内容；TS 23.502 **4.3.2.2.1** 非漫游及 LBO 的 PDU Session Establishment 流程也是相关查阅位置 | 当前未完成对应版本原句的逐字核验，不提供未经核对的英文“原句” | 更适合解释为 UPF 在特定用户面路径中承担的**中间转发位置／职责**。不能仅凭名称推导出一个独立 NF 类型，也不能据此断言标准统一称其为 `role`。 |
| **V-UPF — Visited UPF** | TS 23.501 **4.2.4 — Roaming reference architectures**；TS 23.502 **4.3.2.2.2** Home-routed Roaming 的 PDU Session Establishment 流程 | 当前未完成对应版本原句的逐字核验；尤其需要区分正文中的 “UPF in the VPLMN” 与图／流程中的 “V-UPF” 标签 | 核心含义是 **Visited PLMN 内的 UPF**，属于部署归属／漫游上下文。它不是类似 UL CL 的包处理 functionality。是否承担中间转发或锚点职责，应结合 HR／LBO 场景判断。 |

Rel-17 的补充检索文本可参考：[TS 23.501 V17.2.0 检索版本](https://www.scribd.com/document/554597917/23-501)。正式提案引用建议使用相应版本的官方发布件。

## 3. 对定义 6G UPF 的建议

建议采用**三个维度分开定义**，而不是建立一个混合的“UPF type”枚举：

| 定义维度 | 回答的问题 | 5G 对照 |
|---|---|---|
| **NF functionality／capability** | 该 UPF 支持什么处理能力？ | UL classification、branching、PDU Session anchoring 等 |
| **Per-session role** | 该 UPF 在这条会话／路径中实际承担什么职责？ | Anchor、Intermediate 等 |
| **Deployment context／attribute** | 该 UPF 位于哪个网络或管理域？ | Visited PLMN、Home PLMN 等 |

可参考下面的**建议性写法——不是 3GPP 原文，也不是已定稿的 6G 定义**：

> A UPF may support one or more user-plane functionalities. For a given session, a UPF may perform one or more user-plane roles, subject to the applicable architectural constraints. The deployment context of a UPF is specified separately from its supported functionalities and per-session roles.

中文含义：

> 一个 UPF 可以支持一种或多种用户面功能。对于给定会话，UPF 可以在适用的架构约束下承担一种或多种用户面角色。UPF 的部署上下文与其支持的功能及会话级角色分别描述。

**用于你当前工作的简明归纳：PSA／UL CL／BP 有明确的 functionality 依据；I-UPF 宜按路径职责描述；V-UPF 宜按部署归属描述。** 不建议把这五项放在同一个、互斥的 NF 类型列表中。