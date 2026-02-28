# Kiro 文档索引

本目录集中维护 Kiro 项目文档。

## 文档列表

- `DESIGN.md`
  - 架构边界
  - 部署模式（单机/多机）
  - 聊天产品定位、原生菜单栏 UI 与执行路径
  - 品牌文案与可点击链接约定
  - 打包与分发设计（`.app` / `.dmg`）
  - 存储写入者约束

- `IMPLEMENTATION.md`
  - 当前实现状态（按模块）
  - Chat 主路径（本地 Gateway / 云端 API）
  - 当前 `KiroMenuBar` 聊天窗口行为（消息布局、历史、欢迎语、本地日志）
  - `Kiro Console` 当前实现状态
  - Core/Hub/Worker 协议与 API
  - macOS 打包脚本与安装包产物
  - Command Envelope 与 skills/save scope 契约
  - 部署模式、存储写入者约束与后续计划

## 约定

- 新增架构或接口变化时，优先更新 `DESIGN.md`
- 新增代码落地细节时，优先更新 `IMPLEMENTATION.md`
- 两份文档都改动时，确保术语和字段一致（例如 `scope`, `commandId`, `retryPolicy`）
