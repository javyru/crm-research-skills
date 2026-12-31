# CRM 与客户研究

9 个可单独安装的 Codex 技能，覆盖客户访谈、竞争分析、会员机制、数据口径、营销执行与项目交付。复杂项目可以先用 `$crm-router` 判断需要哪些技能。问题单一时，直接指定下面的技能即可。

## 按问题选技能

| 要解决的问题 | 技能 | 预期产出 |
| --- | --- | --- |
| 会员改版涉及数据、权益和系统，先做什么？ | [crm-router](skills/crm-router/SKILL.md) | 梳理业务问题、所需证据和工作顺序 |
| 顾客为什么没有完成第二次购买？ | [customer-research](skills/customer-research/SKILL.md) | 归纳访谈和评论，区分顾客原话、解释与待验证假设 |
| 竞品权益有哪些限制，能否应用到本地市场？ | [competitor-profiling](skills/competitor-profiling/SKILL.md) | 附日期与出处的竞品档案，标明比较条件 |
| 如何定义复购率，缺少哪些字段？ | [crm-data](skills/crm-data/SKILL.md) | 指标定义、字段映射与数据需求 |
| 如何识别跨渠道客户，分群后采取哪些动作？ | [data-insight](skills/data-insight/SKILL.md) | 身份匹配、触达许可、分群与运营建议 |
| 会员等级和权益能否带来有利润的复购？ | [loyalty-design](skills/loyalty-design/SKILL.md) | 等级、权益成本、履约约束与试点方案 |
| 自动化旅程需要哪些数据和系统能力？ | [martech-enablement](skills/martech-enablement/SKILL.md) | 触发条件、能力缺口与技术依赖 |
| 客户口述与报表不一致，汇报采用哪个口径？ | [crm-governance](skills/crm-governance/SKILL.md) | 区分证据、判断和待确认事项，说明对决策的影响 |
| 如何把分析交给管理层或执行团队？ | [crm-output](skills/crm-output/SKILL.md) | 按受众组织报告、演示或表格，并核对数据与版式 |

## 使用示例

**诊断首购后的流失**

> $crm-data 以首购月分组，比较首购后 90 天内的二购率。单列观察期尚未满 90 天的人群，说明退款和跨渠道订单的处理方式。缺少必要字段时给出最小数据需求。

**设计会员权益试点**

> $crm-router 结合访谈摘要、订单明细和现行权益规则，判断哪些首购客适合试行服务型权益。请区分访谈线索与可量化证据，列出成本、门店容量和系统限制，并设计能衡量增量复购与利润的试点。

## 安装

在有仓库读取权限的电脑上克隆仓库。每个技能的安装单位是 `skills/` 下的完整子目录，需保留其中的模板、参考资料与评测文件。

```sh
git clone https://github.com/javyru/crm-research-skills.git
cd crm-research-skills
```

在仓库根目录打开 PowerShell，运行以下命令。默认安装全部 9 项，跳过已存在的目录。只需部分技能时，可将 `$selected` 设为指定名称的数组，例如 `@('crm-data', 'loyalty-design')`。

```powershell
$destination = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME 'skills' } else { Join-Path $HOME '.codex/skills' }
New-Item -ItemType Directory -Path $destination -Force | Out-Null
$selected = (Get-ChildItem -LiteralPath './skills' -Directory).Name
foreach ($name in $selected) {
    $target = Join-Path $destination $name
    if (Test-Path -LiteralPath $target) {
        Write-Output "已跳过已有目录 $name"
        continue
    }
    Copy-Item -LiteralPath (Join-Path './skills' $name) -Destination $target -Recurse -ErrorAction Stop
    Write-Output "已安装 $name"
}
```

重新启动 Codex，在新会话里输入 `$crm-router` 或某个技能名进行检查。文档、表格、演示制作依赖所在环境的文件工具。外部研究需要相应的数据访问权限，缺少连接时可使用已提供的材料并注明覆盖范围。

## 模板与评测

- [CRM 服务导航](skills/crm-router/templates/service-catalog.md) 和 [分析指南](skills/crm-router/references/crm.md) 说明如何组合使用技能。
- [数据字典](skills/crm-data/templates/data-dictionary.template.md) 和 [数据需求清单](skills/crm-data/templates/data-requirements.template.md) 分别用于已有数据和待补数据。
- [项目简报](skills/crm-output/templates/engagement-brief.template.md) 和 [写作规范](skills/crm-output/templates/writing-style.template.md) 可按项目裁剪，模板中的数据仅作示例。
- [客户研究 13 例](skills/customer-research/evals/evals.json) 和 [竞品研究 7 例](skills/competitor-profiling/evals/evals.json) 含示例输入、预期输出与检查项。可选取一例运行技能，逐项对照结果。

## 来源

7 个 CRM 技能整理自个人 Codex 技能库。仓库副本将本机路径改为相对链接，补充了研究技能的导航，并移除了模板中的项目标识。

`customer-research`（2.0.9）与 `competitor-profiling`（2.1.9）来自 [Corey Haines 的 Marketing Skills](https://github.com/coreyhaines31/marketingskills)，保留安装时的英文原文与配套文件。[原项目 MIT 许可](licenses/marketingskills-LICENSE.txt) 适用于这两个技能。
