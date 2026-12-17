# 生成管线详解与质检清单

## 一、命令序列（全部真实跑通，2026-12-17）

### 1. 提取复习卷（workbuddy-pdf skill）

```bash
workdir=$(mktemp -d "/tmp/pdf-read.XXXXXX")
sh "<workbuddy-pdf skill>/scripts/run.sh" "复习卷.pdf" "$workdir/content.md" -f md -q 2>"$workdir/extract.log"
```

- 退出码 0 = 成功；先通读 `content.md` 再动笔；
- OCR 常把公式打散（如 `2 2( ) 0, α x x α fx α`），只需还原"考什么"，不抄原题，读懂即可；
- 若遇扫描页报错，改用 `-f png --dpi 150` 看页面图。

### 2. 编译笔记（xelatex，连跑两遍）

```bash
cd <笔记目录>
/Library/TeX/texbin/xelatex -interaction=nonstopmode -halt-on-error notes.tex > b1.log 2>&1
/Library/TeX/texbin/xelatex -interaction=nonstopmode -halt-on-error notes.tex > b2.log 2>&1
grep "Output written" b2.log        # 确认页数
grep -c "Overfull" notes.log        # 必须输出 0
```

### 3. 转图目检（workbuddy-pdf skill）

```bash
sh "<workbuddy-pdf skill>/scripts/run.sh" notes.pdf ./pages -f png --dpi 100 -q
```

用图片查看工具逐页打开 `pages/page-XXXX.png` 检查（见下方清单），通过后清理临时目录。

### 4. 交付

```bash
mv notes.pdf <科目名>考前速记笔记.pdf
```

`present_files` 交付 PDF，附 3-5 句结构说明。保留 `notes.tex` 供迭代。

## 二、逐页目检清单（全部通过才可交付）

- [ ] 公式无多条挤一行（错误档案 #1，重点查：解题示范、公式清单、对数/积分工具组）
- [ ] 行间距宽松，无"紧挤"观感
- [ ] 表格单元格无难看断行（错误档案 #4）
- [ ] tcolorbox 盒子跨页时标题/边框正常（`breakable` 已开启仍需目检长盒子）
- [ ] 页眉含「· TiantianYe」，页码正确
- [ ] 全文无原题混入，只有考点/公式/套路
- [ ] 中文无乱码（ctex + xelatex 正常即可）
- [ ] 目录页数与实际内容一致，最后一页以检查清单收尾

## 三、常见坑

1. **`grep -c "Overfull"` 非 0**：多为表格/长公式溢出，先改紧凑写法，不要加 `\-` 手工断字糊弄。
2. **宏包缺失**：`kpsewhich ctexart.cls tcolorbox.sty booktabs.sty` 逐一确认；macOS TeX Live 2025 齐全，Linux 需 `texlive-lang-chinese` 等包。
3. **`\dd`、`\cov` 等自定义命令**在导言区定义一次即可；别与宏包命令重名。
4. **中文引号**：LaTeX 源里用 `` `` `` 与 `''`（如 ``跑通'' ），不要贴中文全角引号进源文件再排版（ctex 能排，但视觉不一致）。
5. **迭代修改后**必须重跑两遍编译 + 目检受影响页，不能只编译一遍就交。
6. **`-halt-on-error`** 让第一处报错即停，方便定位；报错看 `b1.log` 末尾的行号提示。
7. **workbuddy-pdf 提取结果不完整/乱序**时，换 `-f md-plain`（版面归组）再试；仍不行按页转 PNG 人工读。
