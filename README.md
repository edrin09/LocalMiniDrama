<div align="center">

# LocalMiniDrama · 本地 AI 漫剧工厂

**剧本进去，成片出来。脸不崩，画幅不乱，流水线不用人肉粘。**

剧本拆解 → 角色/场景一致性 → 分镜首尾帧 → 图生视频 → 方言配音 → ffmpeg 成片。编排、素材、成片都在你自己的机器上。

<img src="docs/badges/vue.png" alt="Vue 3.5" height="26"> <img src="docs/badges/nestjs.png" alt="NestJS 10" height="26"> <img src="docs/badges/sqlite.png" alt="Prisma + SQLite" height="26"> <img src="docs/badges/ffmpeg.png" alt="ffmpeg" height="26"> <img src="docs/badges/local-first.png" alt="Self-hosted · 素材不出本机" height="26"> <img src="docs/badges/mit.png" alt="MIT License" height="26">

`单机可跑` · `无 Redis / Docker` · `仓库不含任何 API Key`

[效果预览](#效果预览) · [核心机制](#核心机制) · [快速开始](#快速开始) · [边界与已知问题](#边界与已知问题)

</div>

---

## 它解决的是第 30 个镜头

AI 生成一个镜头很容易。生成 100 个能剪成一部戏的镜头，是另一回事：

- **第 30 镜主角换脸了** —— 提示词写得再细，模型也会漂。换脸之后只能整集重跑。
- **画幅互相打架** —— 生图 16:9、生视频 9:16、合成再硬裁一刀，人物被压扁。
- **中间全靠人肉粘** —— 下视频、抽尾帧、传首帧、对字幕、混音轨，一集 80 镜就是 80 次手工。

这个项目把这段做成了流水线：**剧本原文进去，竖屏 mp4 出来**，中间的一致性靠工程约束，不靠抽卡。

## 核心机制

| 问题 | 做法 |
| --- | --- |
| **跨镜锁脸** | 全剧共享角色（按姓名去重复用）+ **6 层视觉锚点**（面部轮廓 / 发型发色 / 五官 / 体型 / 服装与主色 / 标志物与气质）；首帧注入全部选中角色立绘，硬上限 5 张（供应商限制）；多角色逐个写锁脸与服装主色互斥约束 |
| **崩了要知道** | **生成前体检 7 条**：同框人数、一镜多说话人、参考图超预算、场景缺图、台词与时长不匹配、有动作无参考图、立绘缺失，定位到「哪一镜的哪一处」<br>**出图后质检 4 条**（VLM）：脸型发型、服装配色、串脸、文字水印。不合格会**把问题写回提示词重画一次**（最多 2 次，重画代价高于质检，所以不做更多），仍不合格才保留结果交人工 |
| **镜头之间不跳** | 尾帧直接从上一段视频抽出，作为下一镜 keyframe 首帧；镜头前进方向 / 机位 / 光线在提示词里被固定 |
| **画幅不打架** | 画幅是**项目级生成参数**，不是后期裁切参数。生图、生视频、合成共用同一份规格 |
| **中间不用手** | 后台任务 + SSE 进度，刷新不丢；抽帧、拼接、字幕、混音全部交给 ffmpeg |
| **重来不脏** | 分集 / 整剧重置会物理清理素材并按剧本原文自动重新拆解，不留悬空引用 |

## 效果预览

![分镜工作台](./docs/screenshots/03-episode-edit.png)

<p align="center"><sub><b>分镜工作台</b>：左侧分镜列表与体检结果，右侧首帧 / 尾帧 / 视频三栏预览，角色、场景、道具、方言一次绑定</sub></p>

![项目详情](./docs/screenshots/02-project-detail.png)

![资产中心](./docs/screenshots/05-assets.png)

## 核心特性

| 能力 | 说明 |
| --- | --- |
| **整剧剧本拆解** | 原文交给文本模型，输出角色 / 场景 / 道具 / 分镜结构化 JSON；前端预览确认后落库，角色按姓名去重复用 |
| **多角色 / 多道具** | 单镜可同时绑定多个角色与道具，提示词逐个写约束，不再一人一格 |
| **方言配音** | 普通话 / 陕西话 / 东北话 / 粤语 / 成都话 / 上海话，剧集 → 角色 → 分镜三级覆写 |
| **自动合成** | 规整片段、纠正 90° 旋转、拼接、烧录字幕、混对白音轨，一条命令出 mp4 |
| **后台任务 + 实时日志** | 生成接口立即返回，任务后台跑，进度走 SSE，刷新不丢 |
| **一键清空重来** | 分集 / 整剧重置会物理清理素材，并按剧本原文自动重新拆解 |

## 工作流

```mermaid
flowchart LR
  A[剧本原文] --> B[AI 拆解]
  B --> C[角色 / 场景 / 道具]
  C --> D[设定图]
  B --> E[分镜表]
  D --> F[首帧]
  E --> F
  F --> Q[首帧质检]
  Q -->|通过| G[图生视频]
  Q -->|不通过| F
  G --> H[抽尾帧接下一镜]
  H --> G
  E --> I[TTS 配音]
  G --> J[ffmpeg 合成]
  I --> J
  J --> K[成片 mp4]
```

## 快速开始

**环境要求**：Node.js ≥ 18；完整版 ffmpeg / ffprobe（需 `libx264`、`aac`、`subtitles` 滤镜）；一个可用的模型 Key（默认接 Agnes）。

```bash
git clone https://github.com/edrin09/LocalMiniDrama.git
cd LocalMiniDrama

cp .env.example .env          # 至少填 AGNES_API_KEY 与 FFMPEG_PATH

cd backend
npm install
DATABASE_URL="file:../../data/lmd.db" npx prisma db push   # 初始化表结构
npm run start:dev             # http://localhost:5679

cd ../frontend && npm install && npm run dev   # http://localhost:3013
```

Windows 用户可直接双击根目录 `run_dev.bat`，它会清端口、装依赖并同时拉起前后端。

**第一次使用**：新建项目（竖屏选 `9:16`）→ 进入分集，粘贴剧本到「剧本」页签 → AI 拆解 → 预览确认 → 生成角色/场景/道具图 → 一键生成。

> Prisma CLI 不会向上查找 `.env`，所以 `db push` 需显式带 `DATABASE_URL`；应用运行时由后端读取根目录 `.env`。

装不上、跑不通，请提 [issue](https://github.com/edrin09/LocalMiniDrama/issues) 并贴上报错与 `backend/crash.log`，不要只写「跑不起来」。

## 边界与已知问题

写清楚边界，比拍胸脯有用。以下是当前版本的真实状态：

| 项 | 现状 |
| --- | --- |
| **「本地」指什么** | 编排、数据库、角色图、首尾帧、片段、成片都在你自己的机器上。**剧本拆解、生图、生视频、配音走供应商云端**（默认 Agnes / 火山 / Edge TTS），用的是你的 Key。换成内网或本地推理服务时不用改业务代码，但本仓库**目前没有内置本地模型** |
| **一致性不是 100%** | 锚点 + 参考图 + 两级质检是**降低崩的概率**并让你快速定位重生成，不是保证不崩。5 张参考图是供应商硬上限，角色多于 4 人时必然有角色只靠文字锁定 |
| **未完成的能力** | 批量多集并行调度、背景音乐与音效轨、更多视频 Provider（可灵 / 即梦 / Runway）——都在路线图里，**尚未实现** |
| **成本** | 按供应商价目计费，本仓库不提供成本数字。跑批前先看你的账户余额与限流 |
| **已知失败模式** | 视频接口偶发 429/5xx（已退避重试）；401/402/403 会熔断防止盗刷；AI 偶发把横屏构图塞进竖屏容器，合成阶段能纠正回自然朝向，但**恢复不回 9:16 竖屏构图** |
| **生成内容合规** | 本项目只提供工具。发布生成内容时请遵守所在地区法律法规与平台规则，并按《人工智能生成合成内容标识办法》要求自行添加 AI 生成标识 |

## 技术栈

- **前端**：Vue 3 + TypeScript + Vite + Element Plus + Pinia + Tailwind（关闭 preflight 以兼容 Element Plus）
- **后端**：NestJS 10 + Prisma 5 + SQLite
- **AI**：Agnes（文本 / 图像 / 视频）、火山引擎 TTS、Edge TTS，均为可替换 Provider（`text` / `image` / `video` / `tts` 四能力统一抽象）
- **媒体**：ffmpeg / ffprobe（抽帧、转码、拼接、字幕、混音）
- **运行**：单机，无 Redis / Docker；并发控制走内存信号量

## 配置

配置集中在根目录 `.env`（不入库），完整字段见 [`.env.example`](./.env.example)。

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `AGNES_API_KEY` / `AGNES_BASE_URL` | 是 | 默认 AI 供应商凭据 |
| `FFMPEG_PATH` | 是 | 完整版 ffmpeg 路径；已在 PATH 中可留空 |
| `DATABASE_URL` | 否 | SQLite 路径，默认 `file:../../data/lmd.db` |
| `PORT` / `UPLOAD_DIR` | 否 | 后端端口与素材目录 |
| `VOLC_TTS_APP_ID` / `VOLC_TTS_TOKEN` | 否 | 火山 TTS；不填回退 Edge TTS |
| `PUBLIC_BASE_URL` | 否 | 仅当远端素材 URL 失效、需暴露本地素材时使用 |

界面「全局配置」可覆盖 AI 与调度参数，快照落在 `data/ai-config.json`，`.env` 只作启动默认。

## 目录结构

```
backend/
  prisma/schema.prisma        # Drama / Episode / Character / Scene / Prop / Storyboard
  src/ai/                     # Provider 抽象、Agnes、TTS、ffmpeg、限流、存储
  src/generate/               # 流水线调度、SSE 日志、剧本拆解、质检、合成
frontend/src/views/           # 项目 / 分集 / 剧本编辑 / 成片 / 资产中心
docs/                         # 截图、徽章、推广方案与分发素材
data/                         # SQLite + uploads（不入库）
run_dev.bat                   # Windows 一键启动
```

## 路线图

- [x] 剧本拆解 / 角色一致性 / 多角色多道具 / 首尾帧接力
- [x] TTS 配音与自动合成
- [x] 生成前体检 + 出图后质检
- [ ] 批量多集并行调度
- [ ] 背景音乐与音效轨
- [ ] 更多视频 Provider（可灵 / 即梦 / Runway）
- [ ] 无 Key 演示模式（拆解走样例，便于先看效果再配 Key）

## 参与共建

欢迎 Issue 与 PR。最有用的三种贡献：

1. **踩坑记录** —— 某个模型在某类镜头上必崩，把 prompt 与截图贴上来，比通用建议有价值。
2. **新 Provider** —— 按 `backend/src/ai/provider.types.ts` 实现接口、在工厂注册即可，不需要动上层业务。
3. **提示词模板** —— 特定题材（古装 / 都市 / 悬疑）的稳定写法。

详细约定见 [CONTRIBUTING.md](./CONTRIBUTING.md)。如果它帮你省下了几个通宵，点个 **Star** ⭐ 是最直接的支持。

> 本项目仅供学习与技术研究使用。仓库不含任何 API Key，`.env`、`data/`、构建产物均已加入 `.gitignore`。

## 许可证

基于 [MIT License](./LICENSE) 开源，可自由用于商业项目，保留版权声明即可。

---

[GitHub](https://github.com/edrin09/LocalMiniDrama) · [Gitee](https://gitee.com/edrin/LocalMiniDrama) · [问题反馈](https://github.com/edrin09/LocalMiniDrama/issues) · [推广与口径文档](./docs/GitHub推广方案.md)
