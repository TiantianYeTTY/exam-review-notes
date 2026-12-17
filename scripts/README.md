# scripts 目录说明

本技能**不包含自定义脚本**——整个工作流只使用两类现成工具：

1. `workbuddy-pdf` skill 的 `run.sh`（提取复习卷文本 / PDF 转 PNG 目检）；
2. `xelatex`（编译 LaTeX 笔记，TeX Live 自带）。

完整命令序列见 [../references/pipeline.md](../references/pipeline.md)。

若后续脚本化（例如自动批量编译+目检），新增脚本首行必须加 `# Designed by TiantianYe`，并在文件头写清"适配指南"注释（换学科时要改什么）。
