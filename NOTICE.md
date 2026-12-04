# 上游归属与许可

核查日期：2026-12-04。本项目新增代码采用仓库根目录的 MIT License。当前实现仅参考公开格式与设计思想，没有复制下列项目的源码、测试数据或许可证文本；上游能力与本项目新增能力分开陈述。

| 上游项目 | 核对的 commit | 许可证 | 复用方式 | 本作品新增或调整 |
|---|---|---|---|---|
| [markmap/markmap](https://github.com/markmap/markmap) | `f5c2f161f2ad1d02da48a5fedfe3a0fc0cf9e772` | MIT | 参考确定性 ID 的输入组成，以及中英混排文本换行思路；未复制 TypeScript，不作为运行依赖 | 使用 Python 标准库独立实现 SHA-256 截断 ID、证据锚点校验、语义边校验及静态 SVG 布局 |
| [freeplane/freeplane](https://github.com/freeplane/freeplane) | `77663a3df99b460e41a8fdc2669c820d9424f9e9` | GPL-2.0-or-later（根许可证 GPL-2.0，源文件头部含 or-later） | 仅参考 `.mm` 的公开 XML 元素与属性写法；未复制 Java 源码，不分发 FreePlane | 独立生成节点 `ID`、富文本证据、`arrowlink DESTINATION`、OPML、Markdown 和 SVG，并增加契约校验 |
| [adxsoft/OPMLtoMM](https://github.com/adxsoft/OPMLtoMM) | `f72c2d8b982fc207753aa1529bc462a4d0d8090d` | 根 LICENSE 为 GPL-2.0，Python 文件头为 MIT 式许可，证据冲突 | 不复制、不改写、不作为依赖；只参考其“固定输入与期望输出”的测试组织方式 | 使用独立 Python 3 实现，保留 Unicode，显式输入输出路径，并增加中文、ID、证据和关系测试 |

详细源码与测试证据、格式差距及同输入优化对照见 `docs/upstream-survey.md` 和 `docs/validation.md`。

## 原则

1. 若后续复制 MIT 项目代码，须保留其版权与许可文本；若引入 GPL 代码，须先重新评估本仓库整体许可，不把不兼容代码混入当前 MIT 实现。
2. 上游能力不计为本项目新增能力；本项目新增范围限于证据约束、确定性交付、契约校验与无依赖预览。
3. 公开论文自测材料与提交 Skill 分离；公开论文仍归原作者或出版方所有，仅在本地测试中保留必要短引文。
