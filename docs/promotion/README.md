# 分发素材包

> 配套口径：[`../GitHub推广方案.md`](../GitHub推广方案.md)。**所有文案的边界以方案 §1.3 与 §3.3 为准**——尤其不要写「数据不出本机」「0 字节外传」「全流程本地」。
> 用法：下面每一块都是**复制即用**，不需要再改写口径。

---

## 1. 门面清单

> **2026-12-05 已用 API 完成**：description、20 个 topics、Pages、homepage。
> 以下保留为「当前生效值 + 复现步骤」，改口径时照此覆盖，不要凭记忆重写。
> 仍需人工的只有 §1.4（头像与社交预览图，GitHub 无对应 API）。

### 1.0 品牌资产（已就绪，直接上传）

| 用途 | 文件 | 规格 | 说明 |
|---|---|---|---|
| 仓库头像 / 组织头像 | `docs/logo.png` | 384×384 | 双竖屏框 + 播放三角，表示「帧接帧」；16px 下仍可辨 |
| 站点 favicon | `docs/favicon-32.png` | 32×32 | 由 logo 缩放生成 |
| iOS 添加到主屏 | `docs/apple-touch-icon.png` | 180×180 | 同上 |
| 社交预览图 | `docs/social-preview.png` | 1280×640 · 345KB | 已按新口径重出 |
| 矢量源 | `docs/logo.svg` | 96×96 viewBox | 改色 / 出片尾角标都从这里改 |

> 原来的头像是 emoji 🎬，在深色与浅色背景下表现不一致，且无法派生 favicon。现已统一为几何标记。
> 重出 PNG：`chrome --headless --force-device-scale-factor=4 --window-size=96,96 --default-background-color=00000000 --screenshot=docs/logo.png docs/logo.svg`

### 1.1 GitHub 仓库描述（线上生效值）

若要改，打开 <https://github.com/edrin09/LocalMiniDrama> → 右上 About ⚙️，或：

```bash
curl -X PATCH -H "Authorization: Bearer $GITHUB_TOKEN" \
  https://api.github.com/repos/edrin09/LocalMiniDrama \
  -d '{"description":"..."}'
```

当前生效：

```text
AI 漫剧/短剧生成流水线：剧本拆解 → 多角色一致性 → 分镜首尾帧 → 图生视频 → 方言配音 → ffmpeg 成片。跨镜锁脸、生成前体检、出图后质检。Vue3 + NestJS + SQLite，编排与素材留在本机，模型走你配的 Key。
```

> 旧描述结尾是「数据不出本机」，属 §1.3 红线表述，已于本轮删除。

英文版（同一输入框，换行后接）：

```text
Self-hosted AI short-drama pipeline: script → storyboard → character-consistent keyframes → image-to-video → dialect TTS → ffmpeg render.
```

> 描述的作用是**被搜到**，不是抒情。把「AI 短剧 / 漫剧 / 分镜 / 角色一致性」这几个词放在前 40 个字符内。

### 1.2 Topics（线上生效 20 个）

写入用专用接口（`PATCH /repos/{owner}/{repo}` **不会**更新 topics，别用错）：

```bash
curl -X PUT -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/edrin09/LocalMiniDrama/topics \
  -d '{"names":["ai","aigc","ai-video","animated-comic","character-consistency","comic-drama","content-creation","ffmpeg","image-to-video","local-first","nestjs","prisma","short-drama","sqlite","storyboard","text-to-image","text-to-video","tts","video-generation","vue3"]}'
```

当前生效（20 个）：

```text
ai  aigc  ai-video  animated-comic  character-consistency
comic-drama  content-creation  ffmpeg  image-to-video  local-first
nestjs  prisma  short-drama  sqlite  storyboard
text-to-image  text-to-video  tts  video-generation  vue3
```

取舍说明：**没有**采用 `llm` / `prompt-engineering` / `self-hosted` / `video-editing` 这类泛词——搜索结果前几页被通用项目占满，且 `llm` 会引来看「模型怎么调」而非「短剧怎么出」的人。换成 `character-consistency` / `storyboard` / `animated-comic` / `text-to-image` 四个精准长尾，正好对应方案的四个卖点。`prisma` 保留（技术栈检索），`local-first` 保留但**不再暗示完全离线**。

### 1.3 落地页与 Homepage（已上线）

**状态**：已开启 `master` + `/docs`，站点 <https://edrin09.github.io/LocalMiniDrama/>（构建 `built`，实测 HTTP 200，三张截图与 logo 均 200）。
Homepage 已从「Gitee 镜像」改为该地址——把官网指向自己的镜像属明显错误，已纠正。

复现 / 重建命令：

```bash
# 开启
curl -X POST -H "Authorization: Bearer $GITHUB_TOKEN" \
  https://api.github.com/repos/edrin09/LocalMiniDrama/pages \
  -d '{"source":{"branch":"master","path":"/docs"}}'

# 查看构建
curl -H "Authorization: Bearer $GITHUB_TOKEN" \
  https://api.github.com/repos/edrin09/LocalMiniDrama/pages/builds/latest
```

> `docs/.nojekyll` 已放置，避免 Jekyll 忽略资源。
> 推送 `master` 后自动重建，约 30–60 秒。
> Gitee 的「项目主页」也应填这个落地页地址，不要指向 Gitee 自身。**待办**。

### 1.4 社交预览图（只能网页上传）

`Settings → General → Social preview → Edit → Upload`
文件：`docs/social-preview.png`（1280×640，约 350KB，稳过 1MB 上限）

> 已重出：原图文案「数据不出本机」已改为「脸不崩，画幅不乱，素材留在本机」。

### 1.5 Gitee 对齐

- 描述同上（中文版）
- 主页链接同 §1.3 处理
- 标签：`AI` `AIGC` `短视频` `视频生成` `开源` `Vue` `NestJS`
- **不要申 GVP**：门槛 star ≥100 + 贡献者 ≥5，当前不满足（方案 §5）

### 1.6 首个 Release

当前无 tag。门面补齐后打 `v0.1.0`，正文用：

```text
首个可运行版本。

能跑通的完整链路：剧本原文 → AI 拆解（角色/场景/道具/分镜）→ 设定图 → 分镜首帧（含 VLM 质检，不合格自动重画一次）→ 图生视频 → 抽尾帧接下一镜 → 方言配音 → ffmpeg 合成竖屏 mp4。

已知边界见 README「边界与已知问题」：
- 编排、素材、成片在本机；模型调用走供应商云端，用你自己的 Key
- 一致性靠锚点 + 参考图 + 两级质检降低崩的概率，不保证不崩
- 批量并行、BGM、更多 Provider 尚未实现

安装：Node 18+、完整版 ffmpeg、模型 Key，见 README 快速开始。
```

---

## 2. 收录与自荐

| 渠道 | 状态 | 文案 |
|---|---|---|
| HelloGitHub 自荐 | 待投 | 见 §2.1 |
| 阮一峰《科技爱好者周刊》 | 待投 | 见 §2.2 |
| V2EX 分享创造 | 待投 | 见 §3.1 |
| 即刻 / X / 小红书 | 待投 | 见 §3.2 |
| Reddit r/aivideo | 素材齐后 | 见 §3.3 |
| awesome-ai-video 等清单 | 有 Release 后 | 提 PR（须本人提） |

### 2.1 HelloGitHub

```text
LocalMiniDrama：本地跑的 AI 漫剧/短剧生产线。
把「生成 100 个能剪成一部戏的镜头」这件事做成流水线：剧本原文自动拆成角色/场景/道具/分镜，
角色用 6 层视觉锚点跨集锁脸，首帧注入全部角色立绘（硬上限 5 张），
开跑前有 7 条体检规则，出图后用 VLM 按 4 条规则质检、不合格自动重画一次，
最后 ffmpeg 抽尾帧接首帧、烧字幕、混对白，一条命令出竖屏 mp4。
编排、素材、成片都在本机，模型 Key 用你自己的；MIT，可改可商用。
技术栈 Vue3 + NestJS + SQLite，单机运行，不需要 Redis/Docker。
GitHub: https://github.com/edrin09/LocalMiniDrama
```

### 2.2 周刊自荐（当期「分享」issue 下）

```text
LocalMiniDrama —— 本地部署的 AI 漫剧/短剧生产线。
一段剧本进去，一条竖屏 mp4 出来：剧本拆解 → 角色一致性 → 分镜首尾帧 → 图生视频 → 方言配音 → ffmpeg 合成。
针对 AI 短剧最痛的两件事做的工程方案：跨镜锁脸（6 层视觉锚点 + 参考图预算 + 两级质检），
以及镜头之间的首尾帧接力（尾帧从上一段视频抽出，作为下一镜首帧）。
Vue3 + NestJS + SQLite，单机可跑，MIT。
https://github.com/edrin09/LocalMiniDrama
```

---

## 3. 渠道文案

### 3.1 V2EX / 分享创造

**标题**：做了一个把 AI 短剧从剧本跑到成片的流水线，卡点都在一致性上

**正文**：

```text
做短剧内容，用 AI 生成单个镜头不难，难的是 100 个镜头能剪成一部戏。我遇到的问题按出现顺序是：

1. 第 30 镜主角换脸。提示词写得再细也拦不住，模型就是会漂。
2. 画幅打架。生图一个比例、生视频另一个比例，合成时硬裁，人物被压扁。
3. 尾帧接首帧全靠手动。下视频、ffmpeg 抽帧、再传上去，一集 80 镜就是 80 遍。

所以干脆写了个整链的工具，思路是把一致性做成工程约束而不是提示词技巧：

- 全剧共享角色，按姓名去重复用，每个角色锁 6 层视觉锚点（脸型/发型/五官/体型/服装主色/标志物）。
- 首帧生成时把该镜所有角色的立绘作为参考图注入，硬上限 5 张（供应商限制），多角色逐个写锁脸与服装主色互斥。
- 开跑前先体检：同框超过 3 人、一镜多个说话人、参考图超预算、场景缺图，先标出来再决定改不改。
- 出图后用文本模型按 4 条规则质检（脸型、服装、串脸、文字水印），不合格把问题写回提示词重画一次。
- 尾帧直接从上一段视频抽出，作为下一镜的 keyframe 首帧。

结果不是「再也不崩」，是「崩了能定位到那一镜，只重跑那一镜」。这点我想说清楚，避免预期错位。

技术栈 Vue3 + NestJS + SQLite，单机跑，不需要 Redis/Docker。MIT。
编排和素材在本机，模型调用走云端（用你自己的 Key），所以别问我「是不是完全离线」——不是。

仓库：https://github.com/edrin09/LocalMiniDrama
装起来要 Node 18+ 和完整版 ffmpeg，README 里有四条命令。跑不通直接把报错贴上来，我看到就改。
```

> V2EX 忌讳：标题带感叹号、正文先讲「我多牛」、结尾求 star。上面这版刻意把失败面写在前头。

### 3.2 即刻 / X / 小红书

**即刻（过程感）**
```text
一集 80 镜的方言短剧，以前要三天，现在半天。
不是生成变快了，是不用再手动抽帧接帧了。
第 37 镜质检没过，它自己把问题写回提示词重画了一次，我只需要看一眼。
```

**X / Twitter（英文，配 15 秒竖屏切片）**
```text
Most AI video tools generate one shot. A drama needs 100 shots that look like the same film.

Built a self-hosted pipeline: script → storyboard → character-locked keyframes → image-to-video → dialect TTS → ffmpeg.

Consistency is enforced, not prompted. MIT.
```

**小红书（对成片敏感，不对工具链敏感）**
```text
一个人做方言短剧的第 3 集，主角还是同一张脸
（配 6 镜连播视频，字幕标「同一角色，跨 6 镜」）
工具是自己写的，跑在电脑上，剧本丢进去就能出片。
```

### 3.3 Reddit r/aivideo（英文，素材齐了再发）

```text
[Open source] Self-hosted pipeline for character-consistent AI short drama

Sharing a tool I built for my own production. The problem: single-shot generators are fine,
but a 100-shot episode falls apart on identity drift.

What it does:
- Script → structured storyboard (characters / scenes / props / shots) via LLM
- 6-layer visual anchors per character, reused across episodes
- Up to 5 reference images injected per first frame (provider hard limit), with per-character
  face-lock and mutually exclusive clothing colors for multi-character shots
- Pre-flight checks (cast size, multi-speaker shots, reference budget, missing scene art)
- Post-generation VLM audit on 4 rules (face, clothing, identity bleed, text/watermark);
  failures are fed back into the prompt and re-rendered once
- Last frame of shot N becomes the first frame of shot N+1 (keyframe mode)
- Dialect TTS (6 Chinese variants), ffmpeg assembly with burned subtitles

Honest limits: not offline — model calls go to a cloud provider with your own key.
Consistency is probabilistic, the tool reduces drift and localizes rework, it doesn't eliminate it.
Batch parallelism and BGM are not implemented yet.

Vue3 + NestJS + SQLite, single machine, MIT.
```

---

## 4. 90 秒实录脚本（最高优先级缺口）

**原则**：一镜到底不剪辑不行（生成要等十几分钟），但**不许用剪辑掩盖失败**。允许的剪辑只有「等待时间加速」，且必须打字幕标明倍速。

| 时间 | 画面 | 字幕 / 旁白 |
|---|---|---|
| 0–6s | 空镜：项目列表 → 新建 9:16 项目 | 「一集 80 镜的竖屏短剧，从一段剧本开始」 |
| 6–18s | 粘贴剧本原文 → 点「AI 拆解」→ 预览弹窗滚过角色/场景/分镜 | 「拆成角色、场景、道具、分镜，确认后落库」 |
| 18–28s | 角色页：6 层锚点文本 + 立绘 | 「6 层视觉锚点，跨集复用」 |
| 28–40s | 分镜工作台：体检面板红点 → 展开「#7 四人同框，易串脸」 | 「开跑前先体检，四人同框会先警告」 |
| 40–55s | 生成首帧 → 日志出现 `首帧自动质检未通过：服装颜色…` → 自动重画 → 通过 | 「质检没过，问题写回提示词，重画一次」 |
| 55–70s | 视频生成 → 抽尾帧 → 下一镜首帧已带上尾帧 | 「尾帧直接接下一镜，不用手动搬」 |
| 70–82s | 配音：方言下拉切「陕西话」→ 试听 | 「六种方言，剧集、角色、分镜三级覆写」 |
| 82–90s | 一键成片 → mp4 播放 3 秒 | 「一条命令出片」+ 仓库地址 |

**录制注意**
- 用虚构剧本、虚构角色名；不要出现真实客户素材
- 界面里如有 Key，录制前在「全局配置」里打码或换示例值
- 日志面板是最有说服力的部分，别裁掉

---

## 5. 发布前检查（逐条过）

- [ ] 全文搜一遍：`数据不出本机` / `0 字节` / `全流程本地` / `断网` / `100%` —— 出现即改
- [ ] 所有百分比、耗时、成本数字，能指回方案 §3.1；指不回就删
- [ ] 截图与视频里无 Key、无真实人名、无客户素材
- [ ] 仓库链接、issue 链接、README 锚点可点
- [ ] 没有点名贬低任何竞品
- [ ] 路线图项标了「规划中」
