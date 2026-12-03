# 西北农林科技大学研究生学位论文进展报告（中期）LaTeX 模板

这是在**开题报告 LaTeX 模板**基础上，仅通过修改文字得到的**中期进展报告模板**：排版样式、封面结构、示例文献、示例图片和示例表格全部保留，仅把封面与章节标题换成中期报告用语。

## 模板内容约定

- `settings/info.tex`：仅保留空白字段与填写提示；封面中英文题目、姓名、学号、导师、中期考核小组成员及日期均需自行填写。宏名 `\ReportDefenseYear/Month/Day` 沿用开题模板，表示“研究生通过中期考核日期”。
- `nwafuthesis.cls`、`settings/format.tex`、`settings/packages.tex`、`settings/degree.tex`、`settings/standard2024.tex`：封面与正文排版逻辑，原样保留；仅替换封面和页眉中的文字。
- `contents/*.tex`：六个章节对应中期报告要求的六个方面；三级标题统一为“示例三级标题 N”，二级标题为通用占位（如“研究方案一”）。
- `references.bib`：含 5 条**与任何具体课题无关**的示例文献，仅用于演示 GB/T 7714—2025 著录与引文写法；正式使用时请删除并替换为自己的文献。
- `figs/example-bar-chart.png`、`figs/example-workflow.png`：与任何具体课题无关的示例图片，用于演示插图与双语图题写法。
- 示例表格位于 `contents/04-achievements.tex`（阶段性成果汇总）、`contents/06-plan.tex`（下阶段进度、经费预算）。
- `examples/figure-table-snippets.tex.txt`：空白图表骨架，不被 `main.tex` 引用。
- 开题报告正文、研究数据、统计图及个人信息均未包含在本模板中。

## 编译

从工程根目录执行：

```bash
xelatex -interaction=nonstopmode -halt-on-error main.tex
biber main
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

也可直接运行 `bash compile.sh`（Windows 下为 `compile.bat`）。使用 XeLaTeX，不要使用 pdfLaTeX。

## 章节结构

1. `contents/01-purpose.tex`：研究目的及意义（含示例引文与示例图片）
2. `contents/02-route.tex`：技术路线（含示例流程图）
3. `contents/03-progress.tex`：论文（设计）进展情况说明
4. `contents/04-achievements.tex`：已取得的阶段性成果（含示例表格）
5. `contents/05-problems.tex`：目前存在的问题和困难
6. `contents/06-plan.tex`：下阶段研究计划及主要措施（含示例进度表与预算表）

`参考文献` 单列于正文之后。

## 示例用法速查

- 引文：`\textcite{knuth1997art}`（著者作主语）或 `\parencite{lamport1994latex}`（括号式）。
- 图片：`\includegraphics[width=0.88\textwidth]{example-bar-chart}`，配合 `\ReportBiCaption{中文图题}{English caption}` 与 `\label{}`。
- 表格：`booktabs` 的 `\toprule / \midrule / \bottomrule`，配合 `\ReportBiCaption{}` 与 `\label{}`。
- 交叉引用：如图~\ref{fig:example-bar} 所示、见表~\ref{tab:example-budget}。

模板编译出的 PDF 仅用于检查封面、目录、图表与章节排版，示例内容不代表任何实际研究结论。
