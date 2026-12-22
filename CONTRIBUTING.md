# 贡献指南

感谢你愿意改进 boardify。本文说明在哪里改、怎么验证、提交前要满足什么。

## 仓库布局

- `main` 分支：技能本体 [`skills/boardify/`](skills/boardify/)（`SKILL.md`、`references/`、`scripts/`、`assets/starter/`）与仓库文档。
- `examples` 分支：5 个示例工程与在线演示的部署配置，push 后自动发布到 GitHub Pages。

技能本体与示例分别维护。改技能不要求同步示例，但破坏性变更（工厂签名、令牌命名、注册项）需在 PR 里说明对示例的影响。

## 本地开发

需要 Node.js 22.12 或更高版本。

```sh
cd skills/boardify
node scripts/validate.mjs     # 技能入口、Markdown 链接、模板地图资产
node scripts/verify.mjs       # 模板 lint / test / build

cd assets/starter
npm ci
npm run lint && npm test && npm run build

# 真实浏览器回归：先构建并保持预览服务运行，再另开终端执行
npx playwright install chromium
npm run preview -- --port 4173
npm run test:browser
```

## 分支与提交

- 从 `main` 拉分支，提交信息沿用 `类型: 简述`，类型取 `feat` / `fix` / `docs` / `refactor` / `chore` / `polish`。
- 一次提交只做一件事；依赖升级与锁文件变更放在同一提交。

## 改动规范

与 [`SKILL.md`](skills/boardify/SKILL.md) 的硬性规则保持一致：

- **不编造**：数据来源、指标口径、地图边界、许可、验证证据都不得臆造。文档里写“已验证”的内容必须附可复核的命令或截图；没验证的如实写“未验证”。
- **地图**：不提交任何真实行政区 GeoJSON（`**/public/maps/` 已被忽略）。涉及地图的改动在 PR 里写明来源与许可状态。
- **颜色**：组件与 option 工厂不写裸颜色字面量，新增颜色走语义令牌与 `lib/chart-theme.ts`。
- **依赖**：锁文件解析地址保持 `registry.npmjs.org`；生产依赖必须零安全通告，开发依赖不得存在 high 及以上通告（`npm audit --omit=dev --audit-level=low && npm audit --audit-level=high`）。开发依赖的大版本升级不要抬高项目的 Node.js 门槛。
- **版本**：`SKILL.md` 的 `metadata.version` 与 `assets/starter/package.json` 的 `version` 保持一致。

## 新增场景配方、配色或图表工厂

| 要加什么 | 改哪里 |
| --- | --- |
| 场景配方 | [`references/scenarios.md`](skills/boardify/references/scenarios.md) 加一节：骨架、图表工厂、数据契约、追加验证；同步 README 与 `SKILL.md` 里的配方数量 |
| 配色预设 | `assets/starter/src/index.css` 增加明暗两套令牌；[`references/design-system.md`](skills/boardify/references/design-system.md) 的配色表、`assets/starter/index.html` 的注释与 README 同步 |
| 图表工厂 | 在 `assets/starter/src/lib/options.ts` 按现有范式补建；用到的图表类型与组件登记进 `lib/charts.ts`，并加入 `src/test/charts.test.ts` 的清单 |

## 提交 PR

PR 模板里有检查清单。CI 会执行技能校验、依赖审计与 starter 的 lint / test / build。涉及视觉的改动请附亮、暗两套截图。

## 反馈问题

- 发现缺陷：提 [Issue](https://github.com/boommanpro/boardify/issues/new?template=bug_report.yml)，附上使用的 Agent、触发语句与门禁状态。
- 想要新场景或新能力：提 [需求](https://github.com/boommanpro/boardify/issues/new?template=feature_request.yml)。
- 安全问题：见 [SECURITY.md](SECURITY.md)，请勿公开提交。
