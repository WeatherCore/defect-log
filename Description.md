# Description

## 中文版

defect-log 是一个把「这段代码有问题」的口头判断变成可照着修的缺陷文档的 Agent Skill，覆盖 Java 与 Python，适合通读自有项目时随手登记。含金量在证据纪律：证据强制三级标注（实测/估算/推断），声称实测必须把探针源码留档到 _probes/ 目录供复现，杜绝把推演写成跑出来的结果；落笔前先核实，不成立就引用代码反驳。文档按 8 节骨架写，给 3~4 个带可粘贴代码的方案并强制含一个「不推荐但要对比」的反面方案，配 5 维对比表与分方案验证清单，写后过 12 项自检。由 SKILL.md、模板、严重度判定、Java/Python 探针规范四份参考与 8 份真实范例构成，红线是不改源码、不猜行号。

## English

defect-log is an Agent Skill that turns a passing hunch — "this code is wrong" — into a defect report you can actually fix from, covering Java and Python projects. Its weight is in evidence discipline: every claim carries an explicit tier (measured / estimated / inferred), and anything called "measured" must ship its probe source under the _probes/ directory so a second person can rerun it — no dressing up reasoning as program output. Before a word gets written the claim is verified against the real code: if it does not hold, the skill quotes the code and says so instead of writing a document, and a premise-level misunderstanding gets named as such rather than politely accommodated. Each report follows an eight-section skeleton, lands three to four paste-ready repair options that must include one deliberately unrecommended option so the reader can see why the correct one is correct, and closes with a five-dimension comparison table plus a per-option verification checklist, then passes twelve self-checks. The skill ships as SKILL.md plus four reference specs (document template, severity taxonomy, Java and Python probe guides) and eight real defect reports, under hard lines that never modify user source, never guess a line number, and always ask whether scan results should be written to disk or shown only in conversation.
