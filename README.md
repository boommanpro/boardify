<p align="center">
  <img src=".github/logo.svg" width="96" alt="boardify logo">
</p>
<h1 align="center">boardify</h1>
<p align="center">
  一句话，让 AI Agent 把数据看板 / 大屏做成<strong>可验证、可交付、可维护</strong>的工程。<br>
  面向 Claude Code、Trae、Cursor 等 Agent 的看板构建技能（Agent Skill）。
</p>
<p align="center">
  <a href="https://boommanpro.github.io/boardify/"><img src="https://img.shields.io/badge/demo-GitHub%20Pages-green" alt="Live Demo"></a>
  <a href="https://github.com/boommanpro/boardify/actions/workflows/ci.yml"><img src="https://github.com/boommanpro/boardify/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/node.js-%E2%89%A5%2022.12-brightgreen?logo=nodedotjs" alt="Node.js ≥ 22.12"></a>
  <a href="https://github.com/boommanpro/boardify"><img src="https://img.shields.io/github/stars/boommanpro/boardify?style=social" alt="GitHub Stars"></a>
</p>

<p align="center">
  <a href="https://boommanpro.github.io/boardify/ecommerce/"><img src=".github/screenshots/ecommerce.webp" alt="电商单屏经营大盘（Web 看板）" width="49.5%"></a>
  <a href="https://boommanpro.github.io/boardify/agriculture/"><img src=".github/screenshots/agriculture.webp" alt="全国农业数据大屏（16:9 定屏）" width="49.5%"></a>
</p>
<p align="center"><sub>左：Web 看板（电商单屏经营大盘）· 右：16:9 数据大屏（全国农业总览）· 画面均为演示数据</sub></p>

<p align="center">
  <a href="#它是什么">它是什么</a> ·
  <a href="#在线演示">在线演示</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#内置能力">内置能力</a> ·
  <a href="#常见问题">常见问题</a>
</p>

---

## 它是什么

boardify 是一个给 AI Agent 用的 **Agent Skill**。装到你的 Agent（Claude Code、Trae、Cursor 等）之后，只需说一句“帮我做一个经营看板 / 指挥大屏”，Agent 就会按一套固定的工程规范把它做出来——不是一段只能截图的 demo 代码，而是一个**能运行、有测试、经过真实浏览器验证、可以直接接真实数据**的 React 工程。

- **技术栈**：React + Vite + TypeScript + shadcn/ui（Tailwind CSS）+ ECharts
- **两种形态**：响应式 Web 看板（亮暗可切换）与 16:9 定屏数据大屏
- **数据**：默认使用明确标注的模拟数据，不冒充真实数据；接真实接口只需替换数据层

## 在线演示

5 个示例全部由 boardify 技能从同一套起始工程生成，在线地址：<https://boommanpro.github.io/boardify/>。

| 示例 | 预览 | 看点 |
| --- | --- | --- |
| **[电商单屏经营大盘](https://boommanpro.github.io/boardify/ecommerce/)**<br>Web 看板 | <a href="https://boommanpro.github.io/boardify/ecommerce/"><img src=".github/screenshots/ecommerce.webp" width="300" alt="电商单屏经营大盘"></a> | 省市区地图逐级下钻；适配 2560 / 1920 / 1366 三种分辨率 |
| **[运维监控看板](https://boommanpro.github.io/boardify/ops-monitor/)**<br>Web 看板 · amber | <a href="https://boommanpro.github.io/boardify/ops-monitor/"><img src=".github/screenshots/ops-monitor.webp" width="300" alt="运维监控看板"></a> | 15 秒自动刷新（可暂停）、P50 / P95 延迟、错误热力、分级告警 |
| **[销售增长分析看板](https://boommanpro.github.io/boardify/sales-growth/)**<br>Web 看板 · violet | <a href="https://boommanpro.github.io/boardify/sales-growth/"><img src=".github/screenshots/sales-growth.webp" width="300" alt="销售增长分析看板"></a> | 转化漏斗、留存矩阵、用户分层气泡、客群与周期联动筛选 |
| **[全国农业数据大屏](https://boommanpro.github.io/boardify/agriculture/)**<br>16:9 大屏 | <a href="https://boommanpro.github.io/boardify/agriculture/"><img src=".github/screenshots/agriculture.webp" width="300" alt="全国农业数据大屏"></a> | 省 → 市 → 区县逐级下钻、滚轮缩放平移、指标联动切换 |
| **[营销活动指挥大屏](https://boommanpro.github.io/boardify/command-center/)**<br>16:9 大屏 · midnight | <a href="https://boommanpro.github.io/boardify/command-center/"><img src=".github/screenshots/command-center.webp" width="300" alt="营销活动指挥大屏"></a> | 走秒时钟、30 秒数据版本推进、合成地图下钻、六维画像雷达 |

完整示例工程与验证证据维护在 [`examples` 分支](https://github.com/boommanpro/boardify/tree/examples)。

## 为什么需要 boardify

直接让 AI“写个看板”，最常见的几种翻车方式，boardify 都用硬性规则挡住了：

| 直接让 AI 写 | boardify 的做法 |
| --- | --- |
| 构建成功就算“做完了”，一打开白屏、图表空白、地图 404 | **强制验证**：14 项交付门禁，必须在真实浏览器里点一遍、手算核对数据、检查控制台，没走完不许说“完成” |
| 图表运行时从外网拉地图，内网或网络波动就空白 | **地图本地化**：地图资源冻结在工程内，运行时零外网依赖，无需地图 Key |
| 凭“记忆”编行政区代码和城市坐标，错一位数字地图就乱 | **内置权威表**：34 个省级 adcode、城市坐标只准来自内置表或 GeoJSON 属性 |
| 中国地图缺台湾、少南海诸岛 | **版图完整性**：含台湾、含南海诸岛，不裁剪、不过滤 |
| 多套组件库混用，样式打架 | **统一 UI**：只用 shadcn/ui + Tailwind，颜色全部来自语义令牌 |
| 图表实例散落各处，切换页面后内存泄漏、拉伸后不重绘 | **统一图表封装**：尺寸监听、事件解绑、销毁一次处理好 |
| 演示数据和真实数据混在一起，接接口时整页重写 | **数据层抽离**：`data/source.ts` 是全站唯一数据出口，模拟与真实数据同构可切换 |

## 快速开始

### 1. 安装到你的 Agent

需要 Node.js 22.12 或更高版本。在任意目录执行，按提示选择 Agent 和安装范围（项目级或全局）：

```sh
npx skills add boommanpro/boardify
```

免交互写法（全局安装到 Claude Code）：

```sh
npx skills add boommanpro/boardify -g -a claude-code -y
```

> [`skills`](https://github.com/vercel-labs/skills) 是 Vercel Labs 维护的 Agent Skills 安装工具，支持 Claude Code、Cursor、Codex、OpenCode、Trae、Qoder 等数十种 Agent。

也可以手动安装：克隆本仓库，把 [`skills/boardify/`](skills/boardify/) 整个目录复制到 Agent 的 skills 目录（`SKILL.md` 须位于该目录顶层）：

| Agent | 项目级 | 全局 |
| --- | --- | --- |
| Claude Code | `<项目>/.claude/skills/boardify/` | `~/.claude/skills/boardify/` |
| Trae / Trae CN | `<项目>/.trae/skills/boardify/` | `~/.trae/skills/boardify/`、`~/.trae-cn/skills/boardify/` |
| Cursor、Codex、OpenCode、Qoder 等 | `<项目>/.agents/skills/boardify/` | `~/.agents/skills/boardify/` |

boardify 遵循 [Agent Skills](https://agentskills.io) 开放规范，任何支持该规范的 Agent 都可以使用。

### 2. 对 Agent 说出你的需求

```text
用 boardify 做一个电商经营看板：GMV、订单量、转化率，近 30 天趋势，
按省份分布并支持地图下钻，可按日期筛选，亮暗模式可切换。

用 boardify 做一个运维监控大屏，投到指挥中心 1920×1080 的屏幕上，
每 15 秒自动刷新，展示可用率、P95 延迟和分级告警。

用 boardify 做一个销售增长分析看板：转化漏斗、新客留存、用户分层。
```

Agent 会先确认阻塞项（数据来源、指标口径、目标分辨率、是否需要地图等），然后才开始动手。

### 3. 拿到一个可交付的工程

| 你会得到 | 说明 |
| --- | --- |
| 可运行的工程源码 | `npm run dev` 启动开发，`npm run build` 产出可部署的静态文件 |
| 三份交付文档 | 需求记录、验收记录、交付清单，逐项关联证据 |
| 真实的验证结论 | 哪些通过、哪些失败、哪些受阻以及解除条件——不会把“构建成功”包装成“验收通过” |
| 可切换的数据层 | 把 `data/source.ts` 里的模拟数据换成真实接口，页面无需重写 |

## 内置能力

### 六大场景配方

说出场景关键词，Agent 自动按对应配方组装组件、图表和配色；字段一律替换为你的业务口径。

| 场景 | 你可能会说 | 形态 | 推荐配色 |
| --- | --- | --- | --- |
| 经营运营看板 | 看板、总览、经营分析 | 响应式 Web | green |
| 指挥大屏 | 大屏、指挥中心、投屏、值守 | 16:9 定屏 | midnight |
| 运维监控 | 监控、告警、值班、SLO | 响应式 + 自动刷新 | amber / midnight |
| 销售增长分析 | 转化、留存、漏斗、增长 | 响应式 Web | violet |
| 物流地域分析 | 物流、流向、网点、调度 | 响应式 + 地图 | blue |
| 人力财务分析 | 人力、成本、预算、编制 | 表格密集型 | neutral / blue |

### 八套明暗配色

| 配色 | 适合的场景 |
| --- | --- |
| green（默认） | 自然、可信：运营、农业、公共事务 |
| blue | 稳健、企业级：政务、金融、集团经营 |
| amber | 警觉、能量：工业、能源、监控告警 |
| violet | 科技、创新：互联网产品、增长分析 |
| neutral | 中性灰：高数据密度场景 |
| teal | 清爽、疗愈：医疗、健康、公共卫生 |
| rose | 活力、亲和：零售、消费、营销活动 |
| midnight | 深空蓝 + 青色点缀：数据大屏、指挥中心（深色为主） |

在 `index.html` 改一个 `data-palette` 即可整站换色，界面与图表自动联动；亮暗模式运行时切换，用户偏好可持久化。

### 看板组件与图表

- **组件**：PageHeader、FilterBar、KpiCard（迷你趋势 / 目标进度）、ChartCard（含可展开数据表）、DataTable、StatusBlock、Sparkline、RegionMap，以及大屏专用的 ScreenFrame / Panel
- **图表工厂**（11 个）：趋势、排行、占比、堆叠柱、热力、散点、雷达、漏斗、仪表盘、地图打点、飞线——统一封装，自带选型矩阵与故障速查
- **交互**：筛选联动、自动刷新（可暂停）、多级下钻、面包屑返回、失败重试

### 中国地图

- 全国 → 省 → 市 → 区县逐级下钻，按需加载
- 地图 GeoJSON 本地化，运行时不访问任何外网地图服务
- 内置 DataV GeoAtlas 实测事实、34 个省级 adcode 权威表与城市坐标参考表，防止模型编造
- 中国地图必须完整：含台湾、含南海诸岛

## 工作流程

Agent 被触发后固定按五步执行：

1. **确认需求** — 只问阻塞项；交付形态、数据来源、指标口径、分辨率、地图范围、验收标准写进需求记录
2. **建立工程** — 从起始工程初始化，不覆盖已有目录
3. **实现图表和地图** — 用 option 工厂和统一图表容器，不散写
4. **强制验证** — lint / 测试 / 构建 / 生产预览，再用真实浏览器检查可见图表、点击、键盘、主题、视口、下钻和控制台
5. **交付** — 验收记录 + 交付清单；只有全部适用门禁通过才会写“已完成并验证”

## 直接使用模板

起始工程可以脱离 Agent 单独使用，自带示例数据、合成地图（非真实行政区）、单元测试与真实浏览器回归脚本：

```sh
git clone https://github.com/boommanpro/boardify.git
cd boardify/skills/boardify
node scripts/init.mjs /absolute/path/to/dashboard   # 复制起始工程到新目录
cd /absolute/path/to/dashboard && npm ci && npm run dev
```

需要真实中国地图时，用 `scripts/fetch-maps.mjs` 把地图下载到工程本地；使用前请先确认地图授权（见[地图合规](skills/boardify/references/china-maps.md)）。

## 常见问题

**支持哪些 Agent？**
所有支持 [Agent Skills](https://agentskills.io) 规范的 Agent：Claude Code、Cursor、Codex、OpenCode、Trae、Qoder 等。

**需要地图 Key 或联网吗？**
不需要地图 Key。地图资源在工程内本地加载，运行时零外网依赖；只有用 `fetch-maps.mjs` 下载地图资源时需要联网。

**数据是真的吗？怎么接真实数据？**
默认全部是可辨识的模拟数据，并在界面上标注。接真实数据时替换 `data/source.ts`——它是全站唯一的数据出口，模拟与真实数据同构，页面不用重写。

**为什么 Agent 有时说“受阻”而不是“完成”？**
这是设计如此。14 项验证门禁中任何一项缺少证据，交付状态就保持“受阻”并列出解除条件，而不是把没验证的东西说成已完成。

**可以商用吗？**
代码与文档基于 MIT 许可。地图数据来自阿里云 DataV.GeoAtlas，不随仓库分发，仅供学习交流；商用前需自行取得授权并完成地图合规审核。

**适合做什么，不适合做什么？**
适合数据看板、驾驶舱、大屏、地图下钻类需求；不适合单张静态图表或后端服务开发。

## 文档

| 文档 | 内容 |
| --- | --- |
| [SKILL.md](skills/boardify/SKILL.md) | 技能入口：流程、固定边界、硬性规则 |
| [references/](skills/boardify/references/) | 需求契约、工程规范、设计系统、ECharts、中国地图、交付验证 |
| [场景配方](skills/boardify/references/scenarios.md) | 六大场景的组件 × 图表 × 配色组合约定 |
| [China Maps 规范](skills/boardify/references/china-maps.md) | 地图来源、许可门禁与防乱答事实表 |
| [examples 分支](https://github.com/boommanpro/boardify/tree/examples) | 5 个完整示例工程及其验证证据 |
| [贡献指南](CONTRIBUTING.md) | 本地开发、改动规范、如何新增场景 / 配色 / 图表工厂 |

发现问题请提 [Issue](https://github.com/boommanpro/boardify/issues)，安全问题见 [SECURITY.md](SECURITY.md)。想要新的场景配方、图表工厂或配色，欢迎提[场景需求](https://github.com/boommanpro/boardify/issues/new?template=feature_request.yml)。

## Star History

如果 boardify 帮到了你，欢迎点个 ⭐ Star，这是持续更新的最大动力。

<a href="https://star-history.com/#boommanpro/boardify&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=boommanpro/boardify&type=Date&theme=dark">
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=boommanpro/boardify&type=Date">
  </picture>
</a>

## 许可

文档与代码基于 [MIT](LICENSE) 分发。地图与示例数据源自阿里云 DataV.GeoAtlas，不在 MIT 许可范围内：不随仓库分发，仅供学习交流，未取得商用与再分发许可，详见 [NOTICE](NOTICE) 与 [地图合规](skills/boardify/references/china-maps.md)。
