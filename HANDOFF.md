# 写作19复核与交接

2026-12-04

旧版可能把不存在的相对路径当成同名论文核验，遇到两个同名文件则中断。修订后，完整路径可分别定位两份论文，有歧义的简称和错误路径均无法通过核验。

60 项检查全部通过。英文论文核回 22/22，中文论文 23/23。DeepSeek-R1 再跑两遍均核回 8/8，有 7 个节点、1 条语义边和 0 条无证据入图关系。MM、OPML、SVG 解析通过，PNG 可由 Pillow 打开。

## 复跑

将 [源码包](submission-source.zip) 与 [测试包](verification-tests.zip) 解压到同一目录。准备 Python 3.11、Poppler 的 `pdftotext` 和 Pillow。如需跑公开 PDF 集成，将两篇论文分别保存为 `tests/papers/attention-is-all-you-need.pdf` 和 `tests/papers/pangu.pdf`，并用 `tests/fixtures/` 中两份论文图记录的 SHA-256 确认版本。没有本地 PDF 时，脚本会在报告中列出跳过项。 [Attention Is All You Need](https://arxiv.org/pdf/1706.03762) · [鹏程·盘古](https://hulianhutongshequ.cn/upload/tank/report/2023/202307/1/86a5a1f8b21a41ea932192c7649fef6d.pdf)

```text
python -X utf8 -B tests/run_all.py
python -X utf8 -B scripts/mindmap.py package-check --root .
```

官方 dry-run 和固定案例评分等待本版本复验。提交前复核编辑器中的实际打开效果和公开链接可达性。
