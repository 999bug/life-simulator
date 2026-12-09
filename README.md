<div align="center">
  <img src="docs/assets/readme/hero.svg" alt="人生模拟器 Life Simulator · 752 个事件，9 条人生路线" width="100%" />
  <br /><br />

  <a href="https://999bug.github.io/life-simulator/"><img alt="在线试玩" src="https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E8%AF%95%E7%8E%A9-999bug.github.io-f59e0b?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://react.dev/"><img alt="React 18.3" src="https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=black"></a>
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript 5.5" src="https://img.shields.io/badge/TypeScript-5.5-3178C6?style=flat-square&logo=typescript&logoColor=white"></a>
  <a href="https://vite.dev/"><img alt="Vite 5.4" src="https://img.shields.io/badge/Vite-5.4-646CFF?style=flat-square&logo=vite&logoColor=white"></a>
  <a href="https://web.dev/explore/progressive-web-apps"><img alt="PWA 离线可玩" src="https://img.shields.io/badge/PWA-Offline%20Ready-5A0FC8?style=flat-square&logo=pwa&logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square"></a>
  <a href="https://github.com/999bug/life-simulator/actions/workflows/deploy.yml"><img alt="GitHub Pages" src="https://img.shields.io/badge/Deploy-GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white"></a>
</div>

<br />

<p align="center">
  <strong>纯前端文字人生模拟游戏</strong><br />
  从 0 岁到晚年，在 752 个事件中做出选择，走完属于你的一生。
</p>

> React 18 + TypeScript + Vite + Tailwind CSS 构建；可安装为 PWA 离线游玩。可选接入 Cloudflare Workers + KV 昵称排行榜，未配置时完全静默降级。无需注册，存档默认只留在本地。

## ✨ 项目亮点

- 🎲 **752 个事件，选择有回响**：每个事件给出 2–4 个选项，改变 8 大属性，埋下命运 flag；多年后触发回响事件，结算页「因果链」串起一生。
- 🧭 **9 条人生路线**：白衣天使 / 黑道风云 / 江湖末路 / 铁窗人生 / 亡命天涯 / 创业弄潮儿 / 艺术人生 / 赛场传奇 / 铁血人生；不选路线则随机展开自由人生。
- 📖 **16 条结局 + 42 个成就**：铜 / 银 / 金三档，含 6 个隐藏成就；结局图鉴与「下一站」提示驱动收集，每 10 个成就下一世全属性 +2（封顶 +6）。
- 🔁 **多周目越玩越深**：挑战开局、真实模式、命运事件、传承加成、双命运事件、人生重开逐层解锁；家族族谱记录每一世。
- ⚡ **30 秒过完一生**：快速模拟自动随机选择；也可选精简（约 15–30 分钟）或沉浸（全部 752 个事件，1.5–3 小时）。
- 🔑 **每日 / 每周 / 种子挑战**：日期或种子决定同一局，和好友玩同一手牌，比评分、比结局。
- 📲 **PWA 离线可玩**：安装到桌面后断网也能玩，事件数据纳入 Service Worker 预缓存。
- 🎨 **70 张「阶段 × 分类」场景背景**：每个事件都有对应画面，同一话题在童年 / 青年 / 中年 / 老年呈现不同场景；场景由事件数据自动生成，新增事件即自动补齐。
- 🏆 **可选排行榜**：每日 / 每周 / 种子榜全球同榜；排行榜后端未启用时，单机体验不受影响。

## 🧭 玩法地图

| 模块 | 能力 |
| --- | --- |
| **开局与构筑** | 名字与性别 · 9 条人生路线或自由人生 · 天赋 10 选 3 + 12 点属性分配 · 人生目标 · 沉浸 / 精简节奏 · 三档打字速度 · 深空 / 墨黑主题 |
| **人生事件** | 752 个事件、每事件 2–4 个选项 · 8 大属性 · 6 种性格徽章 · 隐藏数值防按数值挑 · flag 回响 · 童年快进 · 最多 5 步后悔 |
| **结局判定** | 学历分水岭 · 职业与婚姻 · 退休（女 55 / 男 60）· 65 岁起健康衰减 · 16 条结局路线 + 分数档评价 |
| **结算报告** | 享年、死因、综合评分、成长曲线、人生大事记 · 职业 / 资产 / 关系剖面 · 人生年鉴 Markdown 导出 · 「下一站」 |
| **局外成长** | 42 个成就（铜 / 银 / 金 + 6 隐藏）· 16 条结局图鉴 · 多层多周目解锁 · 家族族谱 · 天赋传承 · 跨局生涯统计 |
| **挑战与排行** | 每日挑战（日期种子）· 每周挑战（同局 + 每周目标）· 种子挑战（好友种子码）· 可选每日 / 每周 / 种子排行榜 |
| **分享与对决** | 一键分享人生卡与种子深链 · 好友点开即「挑战 TA 的人生」· 导出 / 导入人生档案 · 结算称号与死法冷笑话 |

<details>
<summary><strong>开局与构筑</strong>：名字 · 路线 · 天赋 · 节奏</summary>

- 输入名字（可留空）、选择性别，点「开始人生」；叙述中的「你」会替换成名字。
- **🎴 天赋抽卡**：10 选 3，黑 / 蓝 / 紫 / 橙四级稀有度，部分天赋互斥；再用 12 点分配初始属性。可「跳过构筑」直接开始。
- **🧬 天赋传承**：每局可在结算页把某个天赋设为传承，下一世抽卡时置顶出现。
- **🎭 人生路线**：开局可选白衣天使 / 黑道风云 / 江湖末路 / 铁窗人生 / 亡命天涯 / 创业弄潮儿 / 艺术人生 / 赛场传奇 / 铁血人生，每条都有专属剧情与结局；自由人生则随机展开。
- **🎯 人生目标**：财富自由 / 环游世界 / 学术深耕 / 白衣天使 / 家庭美满 / 安稳一生，也可自定义最多 3 项属性目标，或「无目标，随心而活」。
- **⏱️ 节奏**：沉浸人生（全部 752 个事件，一局 1.5–3 小时）/ 精简人生（每岁精选 1–2 个，约 15–30 分钟）；首局默认精简档。
- **⌨️ 打字速度**：慢 / 中 / 快，游戏内随时切换；点击对话框直接显示全文。
- **🎨 主题**：深空蓝 / 墨黑两种全局背景。
- **🕓 更新日志**：桌面右侧边栏常驻最新更新，移动端点「🕓 v0.25.0」查看全部。
- 有存档时标题页 3 张卡片点击继续；3 个存档槽可自由切换。

</details>

<details>
<summary><strong>人生事件与选择</strong>：8 大属性 · 性格画像 · 后悔与快进</summary>

- 每个事件是一段人生叙事，下方给出 2–4 个选项；选项默认只显示前 2 个，点「更多选择」展开其余。
- 选项改变 **8 大属性**（💪健康 🧠智力 💰财富 😊幸福 👥社交 🎨魅力 🍀运气 ⚖️道德），并可能埋下 flag，多年后开出回响事件。
- **凭直觉选择**：选项不显示数值（防按数值挑）；选完后的反馈页才展示属性变化与接近上限的收益衰减提示。数值栏按年龄上限填充，变金 = 已达上限。
- **🧭 性格画像**：选项带性格徽章（🧠理性 😊感性 ⚡冒险 🏠安稳 💰利己 🤝利他）；选完即时显示变化，结算页给出三维画像、一句话人生概括与结局注脚。某些际遇只属于性格鲜明的人。
- 有些选择带代价（压力 / 焦虑 / 金钱），高收益选项往往有刺。
- **🌱 童年快进**：0–12 岁全自动播放，几秒读完童年，13 岁交还控制；快进结束弹出「你的童年」定格面板。
- **↩️ 后悔**：局内随时回退上一步或回到某岁，最多 5 步。
- **📌 关键抉择**：升学 / 结婚 / 事业等重要路口随时回看。
- **⏭ 快进**：手动局右上角可一键快进到 18 / 30 / 60 岁。
- 纯叙事事件点击「▼ 点击继续」推进。

</details>

<details>
<summary><strong>走向、结算与重玩</strong>：结局 · 年鉴 · 多周目 · 分享</summary>

- **学业分水岭**：初中 / 高中 / 高考决定学历路线（重点大学 / 普通大学 / 复读 / 职校），影响后续职业。
- **16 条结局路线**：创业者 / 行者 / 学霸 / 医者 / 铁血 / 赛场传奇 / 艺术 / 技术精英 / 匠心 / 安稳 / 铁窗 / 亡命天涯 / 黑道风云……由一生选择决定；越狱成功是「亡命天涯」，黑帮上位是「黑道风云」。
- **婚后生活**：结婚后每 4 岁有一次伴侣互动（散步 / 纪念日 / 冷战 / 生日……），相处方式影响一生轨迹。
- **退休与寿命**：女性 55 岁、男性 60 岁退休；65 岁起健康持续衰减，健康归零或超过最大寿命即去世；91–103 岁是均衡发展的高玩可达段。
- 命运无常：车祸 / 急病 / 裁员 / 家变随时可能发生。
- **结算页**：享年、死因与临终叙事、综合评分、成长曲线、人生大事记、「🧭 下一站」（提示下一条未收集的结局路线）。
- **这一生的剖面**：职业（从业年限与等级）、高考结果回顾、资产组合（投资 / 实业 / 存款）、「🤝 与身边人」（家人 / 伴侣 / 朋友的关系值）。
- **📖 人生年鉴**：一页纸终局报告（评分 + 成长曲线 + 职业资产 + 家人 + 大事记速览），可导出 Markdown。
- **16 条路线图鉴**：标题页「📖 图鉴 X/16」实时收集进度。
- **42 个成就**：铜 / 银 / 金三档，含 6 个隐藏成就；每解锁 10 个，下一世开局全属性 +2（封顶 +6）。
- **多周目解锁**：第 2 周目挑战开局（属性 -10）/ 真实模式（只显示倾向箭头）；第 3 周目命运事件（效果 ×1.5）；第 4 周目传承加成；第 5 周目双命运事件；第 6 周目人生重开（携半身属性重新投胎）。
- **家族族谱**：每一生都入谱，下一代继承上一世的际遇（职业 / 学历线影响童年事件）。
- **🔗 分享与对决**：一键分享人生总结卡（深链直达同一局）；好友点开即「挑战 TA 的人生」，结算页直接判胜负；支持导出 / 导入好友人生档案。
- **🏅 人生称号 + 死法冷笑话**：结算页按结局 / 财富 / 性格生成 meme 化称号，五种死法各配一句幽默注脚。

</details>

## 🖥️ 界面预览

<p align="center">
  <img src="docs/assets/readme/title-screen.png" alt="标题页：名字、性别、节奏、开局入口与更新日志" width="49%" />
  <img src="docs/assets/readme/gameplay.png" alt="对局页：场景、状态栏、事件叙述与性格徽章选项" width="49%" />
</p>
<p align="center"><sub>标题页 · 开局入口 / 对局页 · 属性、场景与选择</sub></p>

## 🧱 技术栈

| 层 | 选型 |
| --- | --- |
| 前端 | React 18.3 · TypeScript 5.5+ · Vite 5.4 · Tailwind CSS 3.4 |
| 动画 | Framer Motion 11 |
| 状态 | React Context + useReducer；`useGame` 负责线性播放循环与节奏档位 |
| 存档 | `localStorage`：3 个存档槽 · 存档 v2 · 生涯 / 成就 / 族谱 |
| 音频 | Web Audio API 实时合成音效与阶段 BGM，无外部音频资源 |
| PWA | vite-plugin-pwa（`injectManifest`）· 手写 Service Worker · 离线预缓存 |
| 构建 | vite-plugin-singlefile：`dist/index.html` 单文件 + 独立 `events.json` |
| 可选后端 | Cloudflare Workers + KV：昵称排行榜、CORS、去重与限流 |
| 部署 | GitHub Pages · GitHub Actions（测试门禁） |

排行榜后端独立部署，详见 [server/README.md](server/README.md)；不配置 `VITE_API_BASE` 时前端完全静默降级。

## 🏗️ 架构

```mermaid
flowchart LR
  SRC["script/chiled.json<br/>752 个事件源"] -->|npm run build:events| DATA["public/events.json"]
  DATA --> ENGINE["src/engine<br/>属性 · 寿命 · 结局 · 成就 · 族谱"]
  ENGINE --> GAME["src/hooks/useGame<br/>游戏循环 · 节奏档位 · 存档 v2"]
  GAME --> UI["src/components<br/>标题 · 对局 · 结算 · 图鉴 · 族谱"]
  UI --> SAVE[("localStorage<br/>3 存档槽 · 生涯 · 成就")]
  UI --> SHARE["分享卡片 · 种子深链<br/>档案导入导出"]
  UI -.->|配置 VITE_API_BASE 后启用| WORKER["Cloudflare Worker<br/>/api/score · /api/leaderboard"]
  WORKER --> KV[("Cloudflare KV<br/>Top 100 · 限流")]
  UI --> SW["PWA Service Worker<br/>离线预缓存"]
```

## 🚀 快速开始

### 在线游玩

**<https://999bug.github.io/life-simulator/>** — GitHub Pages，手机 / 电脑浏览器直接打开。

### 安装为 PWA

Chrome / Edge 打开后点「📲 添加到主屏幕」，安装后可像 App 一样离线游玩。

### 本地开发

需要 Node.js 20+：

```bash
npm install
npm run dev      # http://localhost:5173
```

### 构建与预览

```bash
npm run build    # tsc + Vite 生产构建
npm run preview  # 本地预览构建产物
```

> 注意：`dist/` 构建产物须经 HTTP 访问（`npm run preview` 或部署上线）。直接双击打开 `index.html`（`file://` 协议）会被浏览器禁止读取数据文件，无法游玩。

## 🎮 游戏数据与工具

事件数据源在 `script/chiled.json`（752 个事件，snake_case 原始格式），修改后运行 `npm run build:events` 生成引擎使用的 `public/events.json`。**请勿手改生成文件。**

| 命令 | 作用 |
| --- | --- |
| `npm run dev` | 启动开发服务器（Vite 热更新，端口 5173） |
| `npm run build` | 生产构建：单文件 `dist/index.html` + 独立 `dist/events.json` + PWA Service Worker |
| `npm run preview` | 预览生产构建产物 |
| `npm run build:events` | 从 `script/chiled.json` 重新生成 `public/events.json` |
| `npm run gen:scenes` | 按事件数据生成「阶段 × 分类」场景背景 |
| `npm test` | 数据工具 + 引擎测试（225 个用例） |
| `npm run test:ui` | UI 组件测试（Vitest，121 个用例） |
| `node script/stats.mjs` | 事件数据看板（密度 / 分类 / flag 配对 / 空缺报告） |
| `node --experimental-strip-types script/sim-balance.ts 500` | 500 局平衡审计（属性归零率 / 享年 / 结局分布） |

<details>
<summary><strong>事件数据约定</strong>：ID · effects · conditions · fragments</summary>

- 事件 id：2 位数字后缀为原始主线事件（一字不改）；4 位数字后缀为模拟事件（可新增 / 精选删除 / 效果钳位）。
- `effects` 属性键需在 `script/convert-events.mjs` 的 `ATTR_MAP` 内，未映射键会转换报错。
- `conditions` 不满足时整事件跳过；同一岁多个事件按种子洗牌后的顺序连续触发。
- 新增事件片段放 `script/fragments/`，运行 `node script/merge-fragments.mjs` 合并；脚本幂等，含转换 fail-fast、每岁密度、flag 配对三重校验。
- 当前数据含 6 个性格专属事件（`pers_0001`–`pers_0006`）、10 个牢狱事件（`prison_0034`–`prison_0045`）、3 个彩蛋事件（`egg_0001`–`egg_0003`），另有 23 个事件带 `persona` 人物标注。

</details>

## 📁 项目结构

```text
life-simulator/
├─ src/
│  ├─ engine/      # 纯函数：属性 / 寿命 / 结局 / 成就 / 事件洗牌 / 族谱
│  ├─ components/  # 标题 / 对局 / 结算 / 图鉴 / 族谱 / 分享卡等 React 组件
│  ├─ hooks/       # useGame：游戏循环 · 节奏档位 · 存档 v2
│  ├─ utils/       # Web Audio 音效与 BGM · 埋点 · 传记 / 年鉴导出 · 分享
│  ├─ data/        # 更新日志
│  └─ types/       # 共享类型
├─ public/         # events.json · 场景背景 · PWA 图标
├─ script/         # 数据转换 / 精选 / 合并 / 钳位 / 统计 / 平衡审计 + fragments
├─ server/         # 可选 Cloudflare Workers + KV 排行榜
├─ docs/           # 设计文档与历史计划
└─ .github/        # GitHub Pages 自动部署
```

更多开发细节见 [CLAUDE.md](CLAUDE.md)。

## 🧪 测试

```bash
npm test         # 数据工具 + 引擎测试：225 个用例
npm run test:ui  # UI 组件测试：121 个用例（Vitest）
```

`npm test` 使用 Node `node:test`，覆盖事件转换、统计、存档、成就、结局、家庭、天赋、周目等；`npm run test:ui` 覆盖组件交互。CI 在部署前会跑完这两套测试再构建。

## 🚢 发布

推送 `master` 分支即自动触发 [Deploy to GitHub Pages](.github/workflows/deploy.yml)：先跑 `npm test` 与 `npx vitest run`，通过后再构建并部署到 GitHub Pages。`public/events.json` 已入库，构建时无需重新生成。

发版时同步更新本 README 的玩法 / 事件数 / 测试数与 `src/data/changelog.ts`，然后打 tag，并在 GitHub 基于该 tag 创建 Release：

```bash
git tag v0.25.0         # 版本号递增
git push origin v0.25.0
```

当前版本：**0.25.0**。

## 🔒 隐私

- 无需账号、无广告、无第三方分析或追踪 Cookie。
- 存档槽、成就、统计、族谱、主题、挑战记录等写入浏览器 `localStorage`，默认不离开设备。
- 仅在你主动参与每日 / 每周 / 种子挑战且后端已启用时，昵称、成绩、年龄、结局与精简结算摘要会上报到公开排行榜；匿名设备 ID 只用于去重和限流，IP 仅临时用于限流。
- 可随时清除站点数据删除本地记录。

完整说明见 [PRIVACY.md](PRIVACY.md)。

## 📄 License

[MIT](LICENSE) © 2026 999bug

---

<p align="center">
  如果这场人生让你想再活一次，欢迎点一个 ⭐ Star。
</p>
