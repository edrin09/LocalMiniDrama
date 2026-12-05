# docs 目录索引

> 本目录随仓库分发，GitHub Pages 从这里取站点文件（`Settings → Pages → master / docs`）。
> 维护规则：**同一主题只保留一份最新版本**；口径类文档改完要同步 README 与落地页。

## 对外站点

| 文件 | 作用 |
|---|---|
| `index.html` | 单页落地页（Hero / 痛点 / 机制 / 对比 / 预览 / 快速开始 / 边界）。全静态、零外部依赖 |
| `social-preview.png` | GitHub 社交预览图，1280×640，约 345KB |
| `social-preview.html` | 上图的源文件，改文案后重新渲染 |
| `logo.svg` / `logo.png` / `favicon-32.png` / `apple-touch-icon.png` | 品牌标识，仓库头像与站点图标 |
| `screenshots/` | 界面截图，README 与落地页共用 |
| `badges/` | README 徽章（仓库内置 PNG，避免 shields.io 国内加载失败） |

## 口径与推广

| 文档 | 地位 |
|---|---|
| [`OPC建盘决策与执行清单.md`](OPC建盘决策与执行清单.md) | **当前最高口径（2026-12-05 起）**：利基、主张三柱、北极星、证据阶梯、W1–W8 落地任务、材料清单、证伪触发 |
| [`GitHub推广方案.md`](GitHub推广方案.md) | 前版方案：论证过程与禁用表述红线（§3.3）出处；执行口径以 OPC 文档为准 |
| [`promotion/README.md`](promotion/README.md) | 分发执行包：门面粘贴清单、收录与渠道文案、发布前检查 |
| [`promotion/01-第30个镜头-掘金.md`](promotion/01-第30个镜头-掘金.md) | 选题 #1 成品稿（发布口径待 L1 判定：A 原发 / A′ 改写后发） |

## 改口径的顺序

1. 先改 `OPC建盘决策与执行清单.md` §3 口径卡（主张 / 北极星 / 红线）
2. 再同步 `README.md`
3. 再同步 `docs/index.html` 与 `docs/social-preview.html`
4. 最后按需同步 `docs/promotion/` 下的渠道文案

对外数字只能来自 OPC 口径卡「证据阶梯」的 L0 事实与旧方案 §3.1；发布前过 5 问红线自检（OPC 文档 §3）。
