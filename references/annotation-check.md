# 标注校验

在绘图前从材料建立标签清单，记录轴名、单位、量级、尺度与范围、系列顺序、误差线是 SD、SEM 或 CI、图注原文、样本基数、统计比较与来源位置。显著性或样本量只有在原始结果或可核实的原始样本支持时才标注，并记录层级（技术重复、独立样本或汇总组）。有证据的文字标注可在面板 `annotations` 中用 `label,kind,source,x,y` 放置，其中前两类 `kind` 是 `significance` 和 `sample_size`。

运行 `python3 scripts/check_figure.py annotations --plan PLAN --output OUT --report REPORT`。在 `PLAN.checks.annotations.panels` 为每个面板指定 `svg_id`。用 `labels` 核对 `xlabel`、`ylabel`、`error_label`，用 `required_text` 核对所需文字，用 `legend` 对照图例顺序。可在 `axis` 声明 `xscale`、`yscale`、`xlim`、`ylim`。在 `claims` 核对 `label`、`kind`、`source`；箱线图样本数可另外指定从 0 开始的 `box_index` 和期望 `value`，直接和原始分组计数比较。无绘图映射的原生 SVG 仍可核对文本和证据定位，坐标刻度和图例映射由运行者复核。

打开实际渲染件核对刻度、单位换算、图例符号与系列、误差端点、图注和遮挡。程序检查绘图器能定位的刻度、标注盒和图例碰撞，以及 SVG 中的文字。显著性的检验方法、比较对象和结论须回看原材料。找不到证据时在结果标记缺失并解释其影响。

## 统计语义和图注

箱线图图注写明箱体是第 25 至第 75 百分位、中线是中位数，以及须、个体点和离群点的含义。Tukey 1.5 IQR 的须端是落在围栏内最远的实际观测值。围栏由 Q1 − 1.5×IQR 和 Q3 + 1.5×IQR 定义。样本数对应面板所采用的分组及观察单位。合并面板写清合并的是哪些系列，避免把总观察数看成每组重复数。错误线和统计解释写入可独立阅读的图注。见 [Matplotlib 箱线图须端定义](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.boxplot.html)。
