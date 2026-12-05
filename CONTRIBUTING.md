# 参与共建

这个项目是一个人写出来的，所以最缺的不是功能，是**别人踩过的坑**。以下三种贡献按价值排序。

## 1. 踩坑记录（最有价值）

某个模型在某类镜头上必崩、某句提示词写法能救回来、某个 ffmpeg 参数在 Windows 上不认——把这些写下来，比提十个功能建议有用。

请在 [issue](https://github.com/edrin09/LocalMiniDrama/issues/new/choose) 里带上：

- 剧本片段（可脱敏）+ 分镜参数（人数/景别/时长/方言）
- 崩掉的首帧 + 对应的角色立绘
- 你改了什么、结果变成什么样

## 2. 接一个新 Provider

模型不止一家，接一家新的不用动上层业务。三个文件：

1. **实现接口** —— `backend/src/ai/provider.types.ts` 里的 `AIProvider`：
   `name` / `type` / `supports()` / `isReady()` / `generate()` / `queryStatus()`，有异步任务的平台再加 `cancel()`。
   参考 `agnes.provider.ts`（文本+图像+视频）与 `edge-tts.provider.ts`（同步 TTS）。
2. **注册** —— `backend/src/ai/ai-provider.factory.ts` 的 `build()` 里 `this.register(new YourProvider(cfg))`。
   注意 `isReady()`：返回 false 时上层会走模拟降级，不报错。**不要为了「看起来能用」让它永远返回 true。**
3. **配置** —— 同上文件补一个 `readYourConfig()`，优先级固定为「界面配置 > `.env` > 代码默认值」，与现有两处保持一致。

鉴权失败请抛 `ProviderAuthError`（会熔断，防盗刷），网络/限流抛 `ProviderTransientError`（会退避重试）。这两类不能混。

## 3. 提示词模板

一致性策略集中在 `backend/src/ai/prompt.service.ts`。改这里之前请先读文件头部的注释——里面写了每个约束为什么存在（例如「之前把服饰词剔除导致蓝马甲变灰盔甲」）。

改提示词的 PR 必须带**前后对比**：同一组角色、同一句话，改前改后各生成 3 镜首帧。

---

## 开发环境

```bash
# 后端（默认 5679）
cd backend && npm install
DATABASE_URL="file:../../data/lmd.db" npx prisma db push
npm run start:dev

# 前端（默认 3013，/api 代理到 5679）
cd frontend && npm install && npm run dev
```

- Prisma CLI 不读上级目录的 `.env`，所以 `db push` 要显式带 `DATABASE_URL`。
- 改 schema 后跑 `npx prisma generate`，否则类型不会更新。
- 前端 Tailwind **必须保持 `preflight: false`**，否则会重置 Element Plus 的按钮与表单样式。

## 提交前

```bash
cd backend && npm run build
cd frontend && npm run build
```

涉及生成链路的改动，请真实跑过至少 3 镜，并在 PR 描述里贴结果。

## 红线

- **不要提交** `.env`、`data/`、任何 API Key、任何真实客户素材。PR 模板里有勾选项，请如实勾。
- **不要在文档里写没有验证过的能力**。README 的「边界与已知问题」是刻意写丑的：未完成的就标「规划中」，做不到的就写「做不到」。新增宣传性表述前，先看 `docs/GitHub推广方案.md` §3.3 的禁用清单。
- **不要贬低其他工具**。对比可以，点名攻击不行。

## 提交信息

沿用现有风格（Conventional Commits，中文描述）：

```
feat(storyboard): 支持单镜绑定多个道具
fix(ffmpeg): Windows 下绝对路径被 Git Bash 改写
docs(readme): 补充一致性边界说明
refactor(script): 拆出分镜体检规则为纯函数
```

## 响应

Issue 尽量 24 小时内回。回不了会给一个明确的时间点，不会让它静置。做不到就说做不到。
