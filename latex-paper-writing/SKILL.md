---
name: latex-paper-writing
description: Use when writing or formatting LaTeX academic papers in Chinese (ctexbook), particularly when adjusting figure/table sizes to fit pages, setting margins for A4, aligning text with figures one-to-one, compiling with biber references, or iterating on layout to fill pages without overflow
---

# LaTeX 学术论文排版（中文 ctexbook）

## Overview

LaTeX 中文论文排版的核心技巧，涵盖图文匹配、尺寸微调、编译修复等反复出现的模式。

## When to Use

- 使用 `ctexbook` 撰写中文论文
- 图表与正文对齐出现问题（图文分离、跨页漂移）
- 反复调整图片尺寸以填充/适配页面
- biber 参考文献编译失败
- 摘要、目录、章节标题格式调整

## 图文一对一原则

**每张图表必须紧跟前置解释段落，使用 `[H]` 定位。**

```latex
% 正确：段落 → 图表
GO富集分析（图\ref{fig:gsea}）揭示前5个最显著GO术语全部与免疫应答相关...

\begin{figure}[H]
\centering\includegraphics[width=0.65\textwidth]{03_go_dotplot.png}
\caption{GO-BP富集分析点图}\label{fig:gsea}
\end{figure}

% 正确：下一段 → 下一图表
表达热图（图\ref{fig:heatmap}）展示了...

\begin{figure}[H]
...
\end{figure}
```

错误做法：
```latex
% ❌ 错误：多段文字集中在前，多张图表堆在后面
段落A → 段落B → 段落C → 图表A → 图表B → 图表C
```

**图注/表注与图表之间不能有额外空白**：`\abovecaptionskip{3pt}` + `\belowcaptionskip{1pt}`。

## 图片尺寸微调循环

**典型迭代循环：缩小图片 → 页面溢出 → 再缩小 → 换页 → 放大其他图片填补空白。**

```latex
% 初始设置（宁可偏小）
\includegraphics[width=0.65\textwidth]{figure.png}

% 太大时加高度限制
\includegraphics[width=0.65\textwidth,height=0.28\textheight,keepaspectratio]{figure.png}

% 页面太满 → 所有图统一缩到一个标准宽度
% 页面有空 → 放大填充
```

**尺寸调整策略：**
- 热图/聚类树等 tall figures：用 `height=0.3\textheight,keepaspectratio` 限制高度
- 火山图/点图等 wide figures：用 `width=0.65\textwidth` 控制宽度
- 仪表板等超大图：用 `width=\textwidth`
- 标准宽度：`0.65\textwidth` 是多数图的安全值
- 同一节内的图尽量统一宽度

## 页面版式

```latex
\documentclass[11pt,a4paper,openany]{ctexbook}
\usepackage[top=2.5cm, bottom=2.5cm, left=3cm, right=2.5cm, headheight=14pt]{geometry}
```

| 参数 | 推荐值 | 说明 |
|------|------|------|
| 纸张 | A4 (210×297mm) | `a4paper` |
| 上下 | 2.5cm | |
| 左 | 3cm | 装订边，稍大 |
| 右 | 2.5cm | |
| 字号 | 11pt | 正文 |

## 章节标题

```latex
\ctexset{chapter={
  beforeskip={0pt},
  afterskip={18pt plus 3pt minus 3pt},
  format={\centering\heiti\Large\bfseries},
  name={,},
  number={\arabic{chapter}}
}}
```

- `format={\centering...}` — 标题居中
- `chapter/break` 默认值即为每章另起一页，**不要设置 `chapter/break={}`**（会导致标题与正文重叠）
- `beforeskip={0pt}` — 章标题顶部留白由内置 `\vspace*{50pt}` 控制，无需额外设置

## 表格缩小

```latex
\begin{table}[H]
\centering
\caption{表标题}
\scriptsize\renewcommand{\arraystretch}{0.8}
\begin{tabular}{lll}
...
\end{tabular}
\end{table}
```

- `\scriptsize`：最小可读字号
- `\arraystretch{0.8}`：压缩行高
- 表注保持正常字号（`\caption` 在 `\scriptsize` 之前）

## 正文-图表间距

```latex
\setlength{\intextsep}{8pt plus 2pt minus 1pt}   % 图表与正文间距
\setlength{\abovecaptionskip}{3pt}                 % 图注上方间距
\setlength{\belowcaptionskip}{1pt}                 % 图注下方间距
\setlength{\parskip}{2pt plus 1pt}                 % 段落间距
```

使用 `etoolbox` 在每个图表前自动加空行：

```latex
\usepackage{etoolbox}
\AtBeginEnvironment{figure}{\vspace{8pt plus 2pt minus 2pt}}
\AtBeginEnvironment{table}{\vspace{8pt plus 2pt minus 2pt}}
```

## 摘要格式

```latex
\newpage\thispagestyle{empty}
\begin{center}
{\heiti\fontsize{18}{26}\selectfont 论文题目（小二，单行居中）}
\end{center}
\vspace{1.5em}

\noindent{\heiti\bfseries 【摘要】}\quad 摘要正文...

\vspace{1em}
\noindent{\heiti\bfseries 【关键词】}\quad 关键词1、关键词2、关键词3、关键词4、关键词5、关键词6
```

- 标题：小二（18pt），居中，控制在一行
- 标签：使用【摘要】【关键词】括号格式
- 关键词：中文顿号「、」分隔，5--6个

## 参考文献编译

**最易出错环节：biber 找不到 .bib 文件。**

编译流程：
```bash
xelatex paper.tex          # 生成 .bcf
biber paper                 # 需要 .bib 在编译目录
xelatex paper.tex          # 引用编号
xelatex paper.tex          # 交叉引用
```

常见问题：
- `.bib` 相对路径在输出目录变更后失效 → 编译前 `cp references.bib` 到输出目录
- Windows MiKTeX 无法写入某些盘符 → 使用 `-output-directory=/tmp/tex_out`
- 引用显示为 raw keys（如 `hanzelmann2013gsva`）→ biber 未成功执行

编译脚本模板：
```bash
TMPDIR="/tmp/tex_out" && rm -f "$TMPDIR"/*
cp references.bib "$TMPDIR/"
xelatex -interaction=nonstopmode -output-directory="$TMPDIR" paper.tex
cd "$TMPDIR" && biber paper && cd -
xelatex -interaction=nonstopmode -output-directory="$TMPDIR" paper.tex
xelatex -interaction=nonstopmode -output-directory="$TMPDIR" paper.tex
cp "$TMPDIR/paper.pdf" ./paper.pdf
```

## 常见错误

| 错误 | 根因 | 修复 |
|------|------|------|
| 引用显示为 raw keys | biber 未运行或找不到 .bib | 确保 .bib 在输出目录 |
| 章节标题与正文重叠 | 设置了 `chapter/break={}` | 删除该设置，恢复默认 |
| 图表漂移到其他节 | 用了 `[htbp]` 而非 `[H]` | 改用 `[H]` |
| 页首章标题间距过大 | `beforeskip` 负数叠加 `\vspace*{50pt}` | `beforeskip={0pt}` |
| PDF 编译失败无错误 | MiKTeX 写盘权限问题 | 输出到 `/tmp/` |
