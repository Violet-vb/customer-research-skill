---
name: customer-research
description: 深度客户调研与销售突破规划。Use when Codex needs to research a company or target account, produce a sales-oriented account report, produce a business and strategy report, compare the two perspectives, map the customer's internal collaboration chain and upstream/downstream ecosystem, identify pain points and management challenges, prepare role-specific discovery questions before customer meetings, or support account planning and stakeholder mapping. Trigger on requests such as “做客户调研”“写客户报告”“梳理经营挑战”“梳理协作链条”“梳理上下游”“找销售切入点”“准备客户拜访问题”, or English asks like “research this customer”, “prepare an account plan”, “map stakeholders”, or “draft discovery questions”.
---

# 客户调研

## 核心原则

- 先还原事实，再给判断。
- 先完成前四项核心交付，再补职位问题。
- 始终把“公开事实”“推断”“待验证”分开写。
- 明确标注时间范围，使用绝对日期。
- 遇到缺失数据时直接写“未找到可靠公开数据”，不要补猜。

## 最小流程

1. 先读 [references/research-standards.md](references/research-standards.md) 建立研究和证据规则。
2. 用户给了内部方法文档、历史方案、会议纪要或飞书材料时，优先读取。
3. 需要销售口径输出时，读取 [references/sales-method-playbook.md](references/sales-method-playbook.md)。
4. 正式写交付物前，读取 [references/output-spec.md](references/output-spec.md)。
5. 用户已经明确要见的客户对象或职位，或前四项交付已完成后需要补职位问题时，读取 [references/role-question-patterns.md](references/role-question-patterns.md)。

## 输入检查

优先确认以下信息；只有在主体不明确或会导致明显误判时，才额外追问一个简短问题。

- 客户主体全称，必要时补充地域、品牌名、上市主体或业务单元
- 这次研究的目标：销售推进、拜访准备、战略理解、竞争情报，或复合目标
- 用户给出的飞书方法文档、内部纪要、历史方案、会议记录
- 是否已有要拜访的客户对象和职位

## 交付范围判断

- 用户请求宽泛，例如“做客户调研”“写客户报告”“准备拜访材料”且没有限制范围时，默认输出完整交付包。
- 用户明确只要某一类结果时，按用户范围收缩输出，不强行补全全部交付物。
- 常见的单项请求包括：只要销售口径报告、只要经营战略报告、只要协作链条、只要上下游链条、只要切入点、只要职位问题。
- 收缩范围时，仍遵守 [references/research-standards.md](references/research-standards.md) 的证据规则，并在必要时说明未展开的部分。

## 工作流

### 1. 建立事实底座

- 使用最新公开信息；优先官方资料、监管披露、权威行业资料，再补充高可信媒体。
- 先确认公司主体、主营业务、区域布局、关键产品或服务、近期战略动作。
- 尽量覆盖这些维度：战略、业务、组织、运营、供应链、渠道、IT、财务、人力。
- 为每个关键结论补来源；重要数字尽量双重校验。
- 引用时间敏感信息时写出具体日期，不写“最近”“今年”这类相对时间。

### 2. 处理方法文档和内部材料

- 用户给了内部方法文档时，优先用当前环境里合适的文档工具读取，例如飞书环境中的 `lark-doc`。
- 如果内部方法文档可访问，优先沿用其销售结构和术语。
- 如果内部方法文档不存在、未提供或因权限失败无法读取，明确说明这一点，并改用 [references/sales-method-playbook.md](references/sales-method-playbook.md) 中的通用销售框架继续。

### 3. 先完成四项核心交付

1. 产出销售口径客户报告。
   站在销售、客户经营、账户规划视角写，目标是帮助推进客户突破，而不是单纯介绍公司。具体结构和字段以 [references/output-spec.md](references/output-spec.md) 和 [references/sales-method-playbook.md](references/sales-method-playbook.md) 为准。
2. 产出经营与战略客户报告。
   站在业务研究和经营分析视角写，不要只写销售机会。覆盖经营现状、分维度分析、内部协作链条、上下游链条和未来 12-24 个月挑战；具体结构以 [references/output-spec.md](references/output-spec.md) 为准。
3. 输出两份报告的差异。
   比较目标、受众、证据结构、关注重点和行动价值，不要只写“角度不同”；要落到业务含义和下一步动作。
4. 生成客户突破切入点文档。
   基于前面事实和差异，提出 3-5 个切入点。优先从收入、毛利、现金流、交付效率、供应链韧性、合规风险、客户体验、组织协同这类硬结果出发。

如果用户原始要求存在残缺表述，例如“请帮我罗列出”后面缺少对象，就补最有用的清单，并明确写出假设。默认优先补关键部门与关键角色、外部生态参与方、待验证问题清单。

### 4. 再补职位问题

- 如果用户一开始没有提供会见对象和职位，仅在前四项核心交付完成后，再单独问一句：`这次需要见的客户对象和职位是什么？`
- 如果用户一开始已经提供职位信息，前四项完成后直接补职位问题，不再重复追问。
- 用户回复后，为每个职位补充 3 个问题。
- 问题要贴合该职位的职责、指标、近期压力和可能的项目决策权。
- 问题模式参考 [references/role-question-patterns.md](references/role-question-patterns.md)，但不要机械照抄。
- 如果职位描述较模糊，基于常见职责做最合理假设，并明确写出假设。

## 写作要求

- 默认使用中文；只有用户明确要求时再切换语言。
- 优先用短段落和小标题，不要堆大段泛论。
- 对关键结论尽量附来源链接或来源标签。
- 对推断写明依据，例如“推断：根据 A、B、C 三项信号判断”。
- 对无法公开验证但值得追问的内容，归入“待验证问题”。
- 如果材料不够，不要停在“信息不足”；先给出已验证结论、缺口和下一步建议。
