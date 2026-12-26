<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg">
    <img src=".github/logo.svg" width="120" alt="boardify logo">
  </picture>
</p>
<h1 align="center">boardify</h1>
<p align="center">
  一句话，让 AI Agent 交付<strong>可验证</strong>的数据看板与大屏。<br>
  面向 Claude Code、Cursor、Trae 等 Agent 的看板构建技能（Agent Skill）。
</p>
<p align="center">
  <a href="https://boommanpro.github.io/boardify/"><img src="https://img.shields.io/badge/demo-GitHub%20Pages-green" alt="Live Demo"></a>
  <a href="https://github.com/boommanpro/boardify/actions/workflows/ci.yml"><img src="https://github.com/boommanpro/boardify/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://github.com/boommanpro/boardify"><img src="https://img.shields.io/github/stars/boommanpro/boardify?style=social" alt="GitHub Stars"></a>
</p>

<p align="center">
  <a href="https://boommanpro.github.io/boardify/ecommerce/"><img src=".github/screenshots/ecommerce.webp" alt="电商单屏经营大盘（Web 看板）" width="49.5%"></a>
  <a href="https://boommanpro.github.io/boardify/agriculture/"><img src=".github/screenshots/agriculture.webp" alt="全国农业数据大屏（16:9 定屏）" width="49.5%"></a>
</p>
<p align="center"><sub>左：Web 看板 · 右：16:9 数据大屏 · 画面均为演示数据</sub></p>

## 它是什么

boardify 是一个 Agent Skill。装到你的 Agent（Claude Code、Cursor、Trae 等）之后，说一句“做一个经营看板”，Agent 会交付一个 React + Vite + ECharts 工程：能运行、有测试、在真实浏览器里逐项验证过，把 `data/source.ts` 里的模拟数据换成真实接口即可接入。

适合数据看板、驾驶舱、大屏和地图下钻类需求；不适合单张静态图表或后端服务。

## 在线演示

5 个示例全部由 boardify 从同一套起始工程生成，在线地址：<https://boommanpro.github.io/boardify/>。

| 示例 | 形态 | 看点 |
| --- | --- | --- |
| [电商单屏经营大盘](https://boommanpro.github.io/boardify/ecommerce/) | Web 看板 | 省市区地图逐级下钻，适配 2560 / 1920 / 1366 |
| [运维监控看板](https://boommanpro.github.io/boardify/ops-monitor/) | Web 看板 | 15 秒自动刷新、P50 / P95 延迟、分级告警 |
| [销售增长分析看板](https://boommanpro.github.io/boardify/sales-growth/) | Web 看板 | 转化漏斗、留存矩阵、用户分层气泡 |
| [全国农业数据大屏](https://boommanpro.github.io/boardify/agriculture/) | 16:9 大屏 | 省 → 市 → 区县下钻，滚轮缩放平移 |
| [营销活动指挥大屏](https://boommanpro.github.io/boardify/command-center/) | 16:9 大屏 | 走秒时钟、数据版本推进、六维画像雷达 |

完整示例工程与验证证据见 [`examples` 分支](https://github.com/boommanpro/boardify/tree/examples)。

## 快速开始

需要 Node.js 22.12 或更高版本。在任意目录执行，按提示选择 Agent 和安装范围：

```sh
npx skills add boommanpro/boardify
```

然后对 Agent 说出需求：

```text
用 boardify 做一个电商经营看板：GMV、订单量、转化率，近 30 天趋势，
按省份分布并支持地图下钻，可按日期筛选，亮暗模式可切换。
```

Agent 会先确认阻塞项（数据来源、指标口径、目标分辨率、是否需要地图），再动手。你最终会拿到：

- **可运行的工程源码**：`npm run dev` 启动开发，`npm run build` 产出可部署的静态文件
- **三份交付文档**：需求记录、验收记录、交付清单，逐项关联证据
- **如实的验证结论**：哪些通过、失败或受阻——不把“构建成功”包装成“验收通过”
- **可切换的数据层**：模拟与真实数据同构，接入真实接口时页面无需重写

[`skills`](https://github.com/vercel-labs/skills) 是 Vercel Labs 维护的 Agent Skills 安装工具。也可以手动把 [`skills/boardify/`](skills/boardify/) 复制到 Agent 的 skills 目录（如 `~/.claude/skills/`、`~/.agents/skills/`）。

## 内置能力

直接让 AI 写看板，最常见的翻车是构建通过却白屏、图表空白、地图 404。boardify 用硬性规则把这些挡在前面：

- **强制验证**：14 项交付门禁，必须在真实浏览器里点一遍、核对数据、检查控制台，没走完不许说“完成”
- **地图本地化**：中国地图资源冻结在工程内，运行时零外网依赖、无需 Key；省 → 市 → 区县逐级下钻，版图完整（含台湾、南海诸岛）
- **不编造**：行政区代码与城市坐标只准来自内置权威表或 GeoJSON 属性；模拟数据明确标注，不冒充真实数据
- **统一工程**：只用 shadcn/ui + Tailwind，颜色全部来自语义令牌；11 个图表工厂走统一封装，10 个看板组件开箱即用
- **场景配方与八套配色**：经营看板、指挥大屏、运维监控、销售增长、物流地域、人力财务六大配方，改一个 `data-palette` 即可整站换色，亮暗模式运行时切换

Agent 被触发后固定按五步执行：确认需求 → 建立工程 → 实现图表与地图 → 强制验证 → 交付。

## 不用 Agent，直接用模板

起始工程可以脱离 Agent 单独使用，自带示例数据、合成地图（非真实行政区）、单元测试与真实浏览器回归脚本：

```sh
git clone https://github.com/boommanpro/boardify.git
cd boardify/skills/boardify
node scripts/init.mjs /absolute/path/to/dashboard   # 复制起始工程到新目录
cd /absolute/path/to/dashboard && npm ci && npm run dev
```

需要真实中国地图时，用 `scripts/fetch-maps.mjs` 把地图下载到工程本地；使用前请先确认[地图授权](skills/boardify/references/china-maps.md)。

## 常见问题

**支持哪些 Agent？**
所有支持 [Agent Skills](https://agentskills.io) 规范的 Agent：Claude Code、Cursor、Codex、OpenCode、Trae、Qoder 等。

**需要地图 Key 或联网吗？**
不需要地图 Key。地图在工程内本地加载，运行时零外网依赖；只有用 `fetch-maps.mjs` 下载地图资源时需要联网。

**数据是真的吗？**
默认全部是可辨识的模拟数据，并在界面上标注。接真实数据时替换 `data/source.ts`——它是全站唯一的数据出口。

**可以商用吗？**
代码与文档基于 MIT 许可，可商用。地图数据不随仓库分发，商用前需自行取得授权并完成地图合规审核，详见 [NOTICE](NOTICE)。

## 参与与支持

想新增场景配方、图表工厂或配色，见[贡献指南](CONTRIBUTING.md)；发现问题请提 [Issue](https://github.com/boommanpro/boardify/issues)，安全问题见 [SECURITY.md](SECURITY.md)。更多细节：[SKILL.md](skills/boardify/SKILL.md) · [场景配方](skills/boardify/references/scenarios.md) · [交付验证规范](skills/boardify/references/delivery-validation.md)。

## Star History

如果 boardify 帮到了你，欢迎点个 ⭐ Star，这是持续更新的最大动力。

<a href="https://star-history.com/#boommanpro/boardify&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=boommanpro/boardify&type=Date&theme=dark">
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=boommanpro/boardify&type=Date">
  </picture>
</a>

## 许可

文档与代码基于 [MIT](LICENSE) 分发。地图与示例数据源自阿里云 DataV.GeoAtlas，不在 MIT 许可范围内，详见 [NOTICE](NOTICE) 与[地图合规](skills/boardify/references/china-maps.md)。
