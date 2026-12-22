# 安全策略

## 支持范围

只对 `main` 分支的最新提交提供安全修复。

## 依赖安全

- CI 在每次推送、PR 及每周定时执行 `npm audit`：生产依赖零容忍，开发依赖 high 及以上通告阻断。
- 锁文件解析到 `registry.npmjs.org`，与 GitHub Advisory Database 的比对结果一致。
- 升级依赖的约定见 [贡献指南](CONTRIBUTING.md)：开发依赖的大版本升级不得抬高项目的 Node.js 门槛。

## 报告漏洞

请勿公开提交安全漏洞。

- 优先使用仓库 **Security → Report a vulnerability**（私密漏洞报告）。
- 如该入口不可用，请发邮件至维护者公开邮箱（见[行为准则](.github/CODE_OF_CONDUCT.md) 的执行章节）。

收到报告后会在 7 天内回复确认，修复后发布对应版本并在发布说明中致谢（除非报告者希望匿名）。

## 数据与地图

boardify 不处理真实业务数据，默认使用可辨识的模拟数据。请注意：地图数据（阿里云 DataV.GeoAtlas）不在 MIT 许可范围内，商用前需自行取得授权并完成地图合规审核，见 [NOTICE](NOTICE)。
