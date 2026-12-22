---
name: boardify
description: 构建可维护的 React 与 Vite 数据大盘，统一 shadcn/ui、ECharts、本地地图与交付验证。当用户要求制作大盘、数据驾驶舱、地图下钻看板或使用 boardify 时使用。不用于单张静态图表或后端服务开发。
license: MIT
compatibility: 需要 Node.js 22.12 或更高版本，并在支持 Agent Skills 规范的 Agent 中使用；起始工程锁定 React 19、Vite 6、ECharts 6.1、Tailwind CSS 4。真实地图数据需自行取得授权。
metadata:
  author: boommanpro
  version: "1.0.0"
---

# Boardify

按需求确认、工程实现、真实运行验证、证据交付的顺序执行。不要把模板构建成功描述成业务大盘验收通过。

## 固定边界

- 使用 React、Vite、TypeScript、shadcn/ui 和 ECharts。已有项目先检查依赖和约定，不强行覆盖。
- 用 shadcn/ui 的组件与语义设计变量统一风格，不引入其 Chart 示例依赖的 Recharts。
- 交付源码、锁文件、静态构建产物及运行说明。默认通过静态服务器运行，不承诺双击 HTML。
- 模拟数据必须可辨识。不得编造数据来源、指标口径、地图边界、地图许可或验证证据。
- 地图资源在工程内冻结，运行时不依赖第三方边界服务。业务 API 离线能力须另行确认。
- 不自动发布、不提交版本、不覆盖已有目录，不读取或输出密钥。

## 硬性规则（每条都有原因）

1. **未走完强制验证，不得声称“完成”**。静态检查发现不了白屏、空图表、地图 404，必须跑起来看。
2. **地图 GeoJSON 必须本地资源化**，运行时禁止从 CDN 或外网拉取；外网波动即地图空白，且多数交付环境无外网。
3. **adcode 与城市坐标只准来自内置表或 GeoJSON `properties`**，禁止凭记忆编造；错一位数字就 404 或区域错乱。
4. **中国地图必须完整**：含台湾、含南海诸岛（九段线）。按 china-maps.md 识别附属要素并保留，不裁剪、不为“版面干净”过滤。
5. **UI 只用 shadcn/ui + Tailwind**，不混入其他组件库；混库必然样式分裂。
6. **所有图表走统一封装**（resize/dispose/事件/色板已处理）；散落的 `echarts.init` 会造成内存泄漏与 resize 失效。
7. **数据层抽离为唯一数据出口**，mock 与真实数据同构可切换；否则接真实数据时全页面重写。
8. **颜色只准来自语义令牌与 chart-theme 适配层**（`lib/chart-theme.ts`），业务代码与 option 工厂禁止裸写颜色字面量；品牌色按业务场景从内置预设选定（green/blue/amber/violet/neutral/teal/rose/midnight，见 design-system.md），明暗模式运行时切换，用户色板偏好可经 use-palette 运行时覆盖并持久化。

## 1. 确认需求

读取 [需求规范](references/requirements.md)，复制 [需求记录](assets/templates/requirements.md) 到目标工程文档目录并填实。
优先用选项询问尚未明确的阻塞问题，不重复询问已提供的信息。确认交付形态、数据来源、指标定义、图表、主题、分辨率、刷新与交互、地图范围、网络限制和验收标准。真实数据或地图缺失时先确认是否接受标明来源的演示模式。

区分交付形态：**Web 看板**（响应式，亮暗可切换）与**数据大屏**（16:9 定屏等比缩放，深色，见 [设计系统](references/design-system.md) 的“大屏模式”）。用户说“大屏／指挥中心／投屏／值守”时按大屏处理；单屏看板以目标分辨率无滚动、无裁切为首屏验收条件，两者分开设计，不混用。业务形态命中常见场景（经营看板／指挥大屏／运维监控／增长分析／物流地域／人力财务）时按 [场景配方](references/scenarios.md) 组合组件与图表工厂，配方不是需求，字段一律替换为业务口径。

## 2. 建立工程

读取 [工程规范](references/engineering.md) 和 [设计系统](references/design-system.md)。新项目使用 [起始工程](assets/starter)，不要从零重写基础设施。

从本技能所在目录执行，目标为新的空目录：

```sh
node scripts/init.mjs /absolute/path/to/dashboard
```

进入目标目录后执行：

```sh
npm ci
npm run dev
```

已有项目只选择性迁移适配后的组件，保留原有配置与用户修改。模板示例不是默认业务需求；依据需求替换指标、数据适配及布局。

## 3. 实现图表和地图

读取 [ECharts 规范](references/echarts.md)。沿用模板图表容器，保持尺寸观察、主题重建、事件解绑及销毁；option 一律用 starter 的 `lib/options.ts` 工厂（趋势/排行/占比/堆叠/热力/散点/雷达/漏斗/仪表/地图叠加），缺的在同文件补建工厂而不是散写 option；给关键指标提供可访问的数据替代，不以 Canvas 元素存在作为图表正确的证据。

涉及地图必须读取 [中国地图规范](references/china-maps.md)。先建立来源、许可、版本、坐标系、哈希与层级清单，再接入几何和业务数据。模板只有明确标记的三级合成 Polygon 示例，不包含真实中国地图，不证明真实行政区覆盖能力。

地图规范内置防乱答知识：DataV GeoAtlas 实测事实（35 要素含九段线、`childrenNum` 行为、东莞／中山／台湾 404 属预期）、34 省级 adcode 权威表、常用城市坐标参考表，以及下钻交互实测坑（geo 组件点击不触发、打点拦截点击、不双画叠层）。参考值只在接入工程后以实际资产 `properties` 为准核对，禁止把参考表直接当作当前版本事实。

真实中国区域常含 MultiPolygon。接入前扩展运行时校验器、类型与测试，禁止丢弃岛屿或强转 Polygon。行政区代码按字符串保存；未知子级不生成边界。资源覆盖不足时禁用对应下钻并说明原因。

真实业务接入前读取 [电商示例实践](references/ecommerce.md)。完整示例工程维护于仓库 `examples` 分支（`ecommerce` 单屏电商大盘、`agriculture` 农业大屏、`ops-monitor` 运维监控、`sales-growth` 增长分析、`command-center` 指挥大屏），在线演示见 GitHub Pages；本分支技能目录内不含示例工程。示例采集脚本必须显式指定目标目录及 `--learning-only`，不得覆盖 starter；该参数只声明用途，不产生授权。源属性码与 series.name 均须统一为字符串，并验证色阶及真实图形点击，不能只验收行政区按钮。

## 4. 强制验证

先读取 [交付验证规范](references/delivery-validation.md)，再执行检查，不得在结束时才补验收。

在本技能目录执行模板完整性检查：

```sh
node scripts/validate.mjs
node scripts/verify.mjs
```

两个检查器的地图哈希基线只适用于未经替换的模板及其副本。真实业务工程替换资产后，应建立经核对的业务资产清单与校验器，不能更新哈希掩盖未知修改，也不能把模板检查结果用于业务验收。

目标工程至少执行：

```sh
npm run lint
npm test
npm run build
npm run preview
```

构建包含 TypeScript 检查；`npm run lint` 提供 ESLint 静态检查（含 react-hooks 规则）。仓库 CI 在推送时自动执行技能校验与各工程的 lint / test / build。

生产预览启动成功后，使用可用浏览器能力验证可见图表、真实点击、键盘、主题、视口、下钻和返回，核查控制台与网络。地图冷启动需允许本地服务且阻断外网；不得用断开本地服务来代替该测试。无浏览器能力时记录受阻，不以单元测试替代真实渲染。

## 5. 交付

复制并填写 [验收记录](assets/templates/acceptance.md)，逐项关联证据与版本。使用 [交付清单](assets/templates/handoff.md) 核对产物。
所有适用强制门禁通过才写“已完成并验证”；否则列出通过、失败、受阻及不适用项目和解除条件。保留构建体积警告、数据范围与地图覆盖限制，不隐藏它们。

## 文件地图

技能安装后是自包含目录，以下均为技能目录内路径：

```
boardify/
├── SKILL.md                    # 本文件：流程、固定边界、硬性规则
├── references/
│   ├── requirements.md         # 需求契约 + 默认假设表（不为问而问）
│   ├── engineering.md          # 目录结构、职责分离、生命周期、安全部署
│   ├── design-system.md        # 视觉契约、品牌色预设、shadcn 接入、大屏 16:9、oklch 坑
│   ├── echarts.md              # 选型矩阵、封装生命周期、option 模板、故障速查
│   ├── scenarios.md            # 六大场景配方：组件块 × 图表工厂 × 配色组合约定
│   ├── china-maps.md           # DataV 事实、adcode 表、坐标表、下钻坑、许可门禁
│   ├── ecommerce.md            # 电商单屏示例实践与追加运行检查
│   └── delivery-validation.md  # 14 项门禁、证据格式、自动化技巧、故障速查
├── scripts/
│   ├── init.mjs                # 复制 starter 到新工程
│   ├── validate.mjs            # 技能链接 + 模板地图哈希/几何/树校验
│   ├── verify.mjs              # 模板 lint/test/build（浏览器如实标未验证）
│   └── fetch-maps.mjs          # DataV 地图本地化下载（含哈希、清单、--learning-only）
└── assets/
    ├── starter/                # 可运行模板（合成地图，非真实行政区）
    └── templates/              # 需求记录 / 验收记录 / 交付清单
```

仓库级示例工程维护于 `examples` 分支（技能目录内不含示例，安装后仅本地图所示内容）。
