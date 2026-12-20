# 数据产品门户在线体验入口改造

本任务沿用产品配置中的 `demoLink` 和产品详情页现有的 `handleExperience`。数据智能体、自助数据分析的在线体验地址统一维护在 `frontend/src/data/products.ts` 对应产品的 `demoLink.url`；`enabled` 控制入口是否可跳转。修改地址后需重新构建、发布前端。

产品详情页的“在线体验”和“查看体验入口”共用这一跳转逻辑，在新标签页打开地址，并设置 `noopener,noreferrer`。这两个环境为内网地址，访问需要联通内网或相应零信任权限。其他产品没有配置真实地址时，继续显示现有的准备中提示；“申请试用”仍由 `trialLink` 独立控制。

验收记录：在 `frontend/` 执行 `npm run build`，包含 TypeScript 检查和 Vite 生产构建。浏览器内的实际访问仍需在具备相应网络权限的环境验证。
