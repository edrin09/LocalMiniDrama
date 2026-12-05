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
| [`GitHub推广方案.md`](GitHub推广方案.md) | **传播唯一口径**：定位、人群、证据资产、渠道、节奏、指标、风险，以及与 BOKI 旧方案的取舍依据 |
| [`promotion/README.md`](promotion/README.md) | 分发执行包：门面粘贴清单、收录与渠道文案、90 秒实录脚本、发布前检查 |
| [`promotion/01-第30个镜头-掘金.md`](promotion/01-第30个镜头-掘金.md) | 选题 #1 成品稿（可直发掘金） |

## 改口径的顺序

1. 先改 `GitHub推广方案.md`（定位 / 话术 / 证据数字）
2. 再同步 `README.md`
3. 再同步 `docs/index.html` 与 `docs/social-preview.html`
4. 最后按需同步 `docs/promotion/` 下的渠道文案

对外数字只能来自方案 §3.1「现在就能指回代码的事实」；新数字先补表，再写进文案。§3.3 的禁用表述清单是硬约束。
