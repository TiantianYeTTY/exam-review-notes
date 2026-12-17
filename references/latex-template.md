# LaTeX 版式模板规格

> 从定稿 `notes.tex`（概率论考前速记笔记，用户认可版）提炼。新学科笔记照此骨架替换内容，版式参数不要随意改动（宽松排版是用户明确要求）。

## 一、导言区（固定照抄）

```latex
% <科目名> 考前速记笔记（宽松排版版）
% Designed by TiantianYe
\documentclass[10pt,a4paper]{ctexart}
\usepackage[margin=1.8cm,top=1.8cm,bottom=2.0cm]{geometry}
\usepackage{amsmath,amssymb}
\usepackage{booktabs}
\usepackage{tabularx}
\usepackage{array}
\usepackage{enumitem}
\usepackage[most]{tcolorbox}
\usepackage{multicol}
\usepackage{titlesec}
\usepackage{fancyhdr}

\setlist{leftmargin=1.6em}
\setlength{\parindent}{0pt}
\setlength{\parskip}{5pt}
\linespread{1.42}
```

## 二、颜色、标题与盒子（固定照抄）

```latex
\definecolor{mainblue}{RGB}{0,80,155}
\definecolor{stepbg}{RGB}{236,243,251}
\definecolor{formulabg}{RGB}{246,246,246}
\definecolor{formuframe}{RGB}{160,160,160}
\definecolor{warnbg}{RGB}{255,248,227}
\definecolor{warnframe}{RGB}{196,124,0}

\titleformat{\section}{\large\bfseries\color{mainblue}}{\thesection}{0.6em}{}
\titleformat{\subsection}{\normalsize\bfseries\color{mainblue!85!black}}{\thesubsection}{0.6em}{}
\titleformat{\subsubsection}{\small\bfseries}{\thesubsubsection}{0.5em}{}
\titlespacing{\section}{0pt}{12pt}{6pt}
\titlespacing{\subsection}{0pt}{9pt}{5pt}

% 三种盒子：steps=解题套路(蓝) / formubox=公式清单(灰) / warnbox=陷阱与提醒(黄)
\newtcolorbox{steps}[1]{breakable,enhanced,colback=stepbg,colframe=mainblue,
  fonttitle=\bfseries\small,title={#1},boxrule=0.7pt,
  left=9pt,right=9pt,top=7pt,bottom=7pt,boxsep=0pt}
\newtcolorbox{formubox}{breakable,enhanced,colback=formulabg,colframe=formuframe,
  boxrule=0.5pt,left=9pt,right=9pt,top=7pt,bottom=7pt,boxsep=0pt}
\newtcolorbox{warnbox}{breakable,enhanced,colback=warnbg,colframe=warnframe,
  boxrule=0.6pt,left=9pt,right=9pt,top=6pt,bottom=6pt,boxsep=0pt}

\newcommand{\gap}{\vspace{5pt}}   % 盒子内段落间距

\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\small\color{mainblue}<科目名> · 考前速记 · TiantianYe}
\fancyhead[R]{\small\color{mainblue}第 \thepage\ 页}
\renewcommand{\headrulewidth}{0.4pt}

\newcommand{\E}{E}
\newcommand{\D}{D}
\newcommand{\cov}{\mathrm{cov}}
\newcommand{\dd}{\,\mathrm{d}}
```

## 三、文档结构骨架

```
\begin{center}  % 标题区：大标题 + 一行说明（按题型与题号梳理/覆盖全部考点/只换数字）
\begin{warnbox} 试卷结构总览：题号↔题型映射、选择填空考点轮换规律
\section{通用工具箱（每道题都可能用，先背熟）}
  \subsection 常见分布/常用对象速查表（booktabs + tabularx，arraystretch ≥2.1）
  \subsection 基本公式清单（formubox + itemize，每条公式独立）
  \subsection 数字特征/核心运算性质
  \subsection 本学科"三大件"式核心结论（如抽样分布）
\section{单项选择题考点（题号会轮换，考点池固定）}
  每个考点一节：【…】标注常见题号；formubox 列公式；steps 写套路
\section{填空题考点（模块固定）}
  enumerate 逐模块；典型算式用子 itemize 逐条列
\section{大题逐题型套路（题号固定，只换数字）}
  每题型一节，六要素见下
\begin{warnbox} 考前最后检查清单（①②③…编号要点）
\end{document}
```

## 四、大题题型六要素写法（真实片段示例）

```latex
\subsection{大题六：参数估计——矩估计 / 最大似然估计 $\bigstar$}
\begin{warnbox}
题目只要求``矩估计''或``最大似然估计''\textbf{之一}。两种套路都要背熟，…
\end{warnbox}

\begin{steps}{B. 最大似然估计（固定四步）$\bigstar$}
\textbf{第 1 步（写似然函数）}：把每个样本值代入密度连乘
\[
L(\theta)=\prod_{i=1}^{n}f(x_i;\theta)
\]

\gap
\textbf{第 2 步（取对数）}：$\ln L(\theta)$（用对数公式把乘积拆成求和）。

\gap
\textbf{第 3 步（求导令零）}：
\[
\frac{\dd\,\ln L}{\dd\theta}=0
\]

\gap
\textbf{第 4 步（解方程）}：解出 $\hat{\theta}$，用 $\sum x_i$ 或 $\bar{x}$ 表示。
\end{steps}
```

要点：每个步骤一行引导语 + 独立公式行；步骤之间用 `\gap` 分隔；识别特征、陷阱用不同盒子区分。

## 五、完整示范的写法（逐行独立）

```latex
\begin{steps}{完整示范 1：指数分布 $f(x)=\theta e^{-\theta x},\ x>0$}
① 写似然函数：
\[
L(\theta)=\prod_{i=1}^{n}\theta e^{-\theta x_i}=\theta^{n}e^{-\theta\sum x_i}
\]
② 取对数：
\[
\ln L=n\ln\theta-\theta\sum x_i
\]
③ 求导令零：
\[
\frac{n}{\theta}-\sum x_i=0
\]
④ 解出：
\[
\hat{\theta}=\frac{n}{\sum x_i}=\frac{1}{\bar{x}}
\]
\end{steps}
```

## 六、表格写法（防断行）

```latex
\begin{formubox}
\renewcommand{\arraystretch}{2.4}
\begin{tabularx}{\textwidth}{@{}l>{\centering\arraybackslash}X>{\centering\arraybackslash}p{7.6cm}@{}}
\toprule
\textbf{估计对象} & \textbf{条件} & \textbf{置信区间} \\
\midrule
$\mu$ & $\sigma^{2}$ 已知 & $\Big(\bar{x}-z_{\alpha/2}\dfrac{\sigma}{\sqrt{n}},\ \ \bar{x}+z_{\alpha/2}\dfrac{\sigma}{\sqrt{n}}\Big)$ \\
$\mu$ & $\sigma^{2}$ 未知，用 $s$ & $\bar{x}\pm t_{\alpha/2}(n-1)\dfrac{s}{\sqrt{n}}$ \\
\bottomrule
\end{tabularx}
\end{formubox}
```

单元格公式过长时改紧凑写法（`±` 合并两端点），防止 `p{}` 列内难看断行。

## 七、列表写法

- 一级列表：`\begin{itemize}[itemsep=6pt]`（选择/填空考点逐条，条内不并排公式）；
- 嵌套列表：`itemsep=3pt` 起步；
- 填空题模块用 `\begin{enumerate}[label=\textbf{\arabic*.},itemsep=7pt]`。

## 八、环境依赖

- TeX 发行版含 `ctex`（xelatex 编译中文）、`tcolorbox[most]`、`booktabs`、`tabularx`、`enumitem`、`titlesec`、`fancyhdr`；
- macOS 检查：`kpsewhich ctexart.cls tcolorbox.sty booktabs.sty`；中文由 ctex 自动取系统字体；
- 编译命令：`/Library/TeX/texbin/xelatex`（macOS TeX Live 默认路径，其他环境 `which xelatex`）。
