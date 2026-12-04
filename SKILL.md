---
name: source-bound-scientific-figures
description: 从科研任务及原始材料生成或编辑可溯源的科研图稿，检查图表、样式、标注、数据溯源及可编辑源文件和导出件。
---

# 可追溯科研制图

1. 读取 `/input/case.json`、案例 `task.md` 和所有实际材料。先按 [案例工作单与验收](references/case-workflow.md) 记录原始合同、必交文件名、输入指纹和验收条件。工作目录为 `/app/work`，交付目录为 `/app/output`。合同允许时尽早保存真实的部分结果。
2. 从原始材料提取实体、关系、数据、单位、样本口径和图面约束。先记录可以独立验证的期望与来源位置，再编写绘图规格、样式配置或原图修改指令。来源冲突按案例的证据优先级处理并留记录。
3. 根据任务选择一条或多条分支，先完成首批必交图稿。
   - **源值图表**。按 [图表检查](references/chart-check.md) 用实际 CSV、TSV 或 XLSX 生成可编辑图稿和正反向映射。
   - **证据驱动的示意图或流程图**。按 [示意图与保留式编辑](references/diagram-edit.md) 从原文提取实体和关系，先完成关键节点、连线和出处。
   - **保留式编辑**。复制原始 SVG，用源对象 ID 修改，并对照任务重放编辑，核对未指定内容与实际渲染。
4. 对照工作单运行适用的五项检查，打开真实渲染件并记录观察。定量图需要从原表回查成品上的实际柱高、误差端点、箱线统计位置及分组归属，记录适用范围。样式按目标期刊调用相应配置。修正失败项。必要材料缺失、证据冲突或执行失败时保留已完成图稿与部分结果。
5. 以案例合同填写候选 `result.json`，按 [案例工作单与验收](references/case-workflow.md) 运行 `case_delivery.py finish`。交付源文件、目标导出件、位置与版本、改动及检查记录。原始合同决定结果的字段和状态。校验结果入口中的交付文件和报告路径，确保评阅者可以访问实际成品。

## 五项检查接口

| 方向 | 子命令 | 专门参考 |
| --- | --- | --- |
| 数据图表生成 | `charts` | [图表检查](references/chart-check.md) |
| 样式调整 | `style` | [样式检查](references/style-check.md) |
| 标注校验 | `annotations` | [标注检查](references/annotation-check.md) |
| 源数据关联 | `provenance` | [溯源检查](references/provenance-check.md) |
| 可编辑源和导出 | `exports` | [导出检查](references/export-check.md) |

```sh
python3 scripts/check_figure.py all --plan /app/work/figure-checklist.json \
  --output /app/output --report /app/output/figure-checks.json
```

将 `all` 换成单个子命令可独立执行。清单含 `case_id`、输出目录内的 `svg`、可用时的 `map`、`spec`、以及 `checks` 下各方向的期望项。任务合同和实际图型决定哪些检查适用，`not_applicable_reason` 仅用于说明有依据的业务不适用。输出件检查必须执行。脚本退出码非零时读取相应方向的具体失败原因。

可从 [原始任务样例](examples/task-input/task.md) 开始，按上述流程自行提取并生成中间文件。底层绘图和校验调用见 [最小例子](examples/README.md)。依赖见 `requirements.txt`。局部 SVG 修改仅使用 Python 标准库。
