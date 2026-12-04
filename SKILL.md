---
name: writing19-mindmap
description: 将中文或英文论文 PDF 转成可编辑、可预览、带稳定节点 ID 和页码级证据的 FreeMind/OPML 思维导图。适用于论文精读、章节结构梳理，以及问题—方法—结果—结论关系整理；不用于不需要导图的普通摘要、润色或文献问答。
---

# 论文证据导图

## 目标

读取实际 `case.json`、`task.md` 和论文 PDF，以章节从属为层级骨架，生成短节点导图。每个内容节点都标明 `fact`、`summary` 或 `inference`，并附来源文件、页码、章节和短引文。跨分支语义边只有在原文证据支持其方向和关系类型时才入图。

主交付为 `mindmap.mm`，同时生成 `mindmap.opml`、`mindmap.md`、`mindmap.svg`、`evidence.json` 和 `result.json`。能够使用 Pillow 时还生成 `mindmap.png`；否则保留 SVG，使用环境已有渲染工具补 PNG，或如实报告部分完成。

## 调用

以下 `<skill_dir>` 指本 Skill 的实际加载目录，不是当前工作目录。正式评测输入和输出路径按题面使用 `/input`、`/app/work`、`/app/output`；本地使用时替换为实际路径。

先初始化并提前保存部分结果：

```bash
python "<skill_dir>/scripts/mindmap.py" init \
  --case /input/case.json \
  --work /app/work \
  --output /app/output
```

该步骤读取 `case_id` 和 `output_contract`，按页抽取 `/input` 下实际 PDF，将页文本写入 `/app/work/pages/*.pages.json`，并立即写出 `/app/output/result.json`。不要把示例图或既有答案复制为正式结果。

随后阅读 `/input/task.md` 和实际页文本，在 `/app/work/graph.json` 编写图数据。字段和关系定义见 `reference/graph-schema.md`、`reference/evidence-and-format.md`。最后运行：

```bash
python "<skill_dir>/scripts/mindmap.py" build \
  --case /input/case.json \
  --graph /app/work/graph.json \
  --pages /app/work/pages \
  --output /app/output
```

最小本地示例见 `examples/README.md`。

## 内容组织

1. 先保留论文标题、摘要、研究问题、方法、主要结果、结论与局限，再补充关键实验条件。同级节点保持相近粒度，节点文字短于证据详情。
2. 层级边只表示章节或明确的父子从属，不把“支持”“导致”“对比”等语义关系伪装成层级。
3. 摘要节点也必须回指摘要原文。标题或章节节点可引用实际标题或章节名。
4. `fact` 用于原文直接陈述，`summary` 用于不改变原意的概括，`inference` 用于作者未直接说出的推断。推断节点必须另写 `rationale`，不得把推断升级为事实。
5. 跨分支边使用 `supports`、`causes`、`depends_on`、`contrasts`、`precedes`、`cites` 或 `conflicts`。引文必须同时支持连接两端、关系方向和关系类型；仅主题相关不构成连边依据。
6. 长文优先保留主线，主动裁剪次要公式、逐项表格和参考文献。预计超过约 120 个节点或预览难以阅读时，将 `pruning.applied` 设为 `true`，逐项列出 `omitted_sections` 和 `reason`，不得静默丢弃材料。

## 证据规则

- `evidence.source` 使用页文本记录中的相对路径或唯一文件名，不写作者机器的绝对路径。
- `page` 是 PDF 页序号，`section` 是实际章节或可定位的小节，`quote` 是不超过 300 字符的原文短引文。
- 引文必须逐字取自指定页；脚本仅统一 Unicode 兼容形式和空白后匹配。不要把概括当作引文，也不要为了通过校验而拼接不同页的文字。
- 双栏 PDF 若阅读顺序混乱，选择未被栏间文本打断的短引文；扫描件先用题面 OCR 工具生成同结构页文本，再校验。
- 无有效证据的节点会进入 `uncertainties`，结果为 `partial`；无有效证据的语义边不会写入导图，并单独计入 `rejected_unsupported_relationship_count`。
- 机械引文匹配不证明概括或关系在语义上成立。构建后仍须抽查问题、方法、结果、结论节点和全部跨分支边。

## 完成前检查

1. 确认 `result.json` 的 `case_id` 与输入完全一致，`contract_check.ok=true`，原 `output_contract` 的字段和类型均保留。自定义字段若含脚本无法推断的语义，按案例说明补全，不删除其他字段。
2. 检查 `status`：只有产物齐备且没有未解决不确定性时才为 `success`；材料缺失、引文未核验、PNG 缺失或裁剪说明不全时保持 `partial` 或 `failed`。
3. 检查 `metrics`：节点数、层级边数、语义边数、有效锚点数/总锚点数、`unsupported_relationship_count=0`、`mm_reopen_ok=true`。
4. 重新解析 `.mm`、OPML 和 SVG，打开实际 PNG；检查长节点、中文、关系标签和预览是否可读。
5. 打开 `evidence.json` 抽查关键节点与语义边。摘要不等于证据，文件存在不等于内容正确。
6. 保留实际耗时、失败原因、裁剪范围和人工确认项，不编造模型请求数、基准得分或软件打开状态。

## 依赖与失败处理

必需依赖为 Python 3、标准库和 `pdftotext`，运行过程不需要访问网络。Pillow 仅用于可选 PNG 渲染。若 `pdftotext` 不可用，使用题面提供的 PDF 文本工具生成 `source`、`sha256`、`pages[{page,text}]` 结构的页文本，并记录替代工具；不得伪称已运行 `pdftotext`。

材料不存在时不生成内容图，保留初始化写出的失败结果。PDF 抽取失败、材料冲突、权限不足或渲染失败分别写入 `uncertainties`。构建报错时保留已生成的部分文件和原生日志，修正实际输入后重跑；不要通过删除校验或编造证据来追求 `success`。

正式预算为 64 次模型请求、900 秒和单次回答 16384 tokens。先完成可打开的最小导图，再增加节点和关系；不要在节点润色上耗尽运行时间。
