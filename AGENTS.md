# AGENTS.md

本文件面向在本仓库中工作的编码代理，适用于整个项目。面向用户的文档是英文 `README.md` 与中文 `README.zh-CN.md`；任何用户可见的变更都必须同步更新这两份 README。

## 项目概览

dsh-usage-stats 是一个非官方的 DeepSeek Harness 设置面板插件，在「设置 → 使用统计」中展示本机会话的 Token 用量、按会话的用量排行（含已归档会话）、活动热力图、每日趋势、聊天时长和模型分布。插件以 DSH bundle 形式发布，由 `cordis.patch.yml` 注册到 profile。

插件只读取本机会话日志，不联网、不上报；唯一写入是自己的折叠缓存文件。修改时必须保持这一隐私边界。

## 技术约束

- JavaScript ES Modules；Node.js >= 22（CI 覆盖 22 / 24）。
- 不引入第三方运行时依赖；Host 端只用 Node.js 内置模块，Client 端只通过模块加载器获取 React 与 DSH 服务。
- 不引入构建步骤、TypeScript、打包器、linter 或 formatter；`index.js` 与 `client.js` 直接作为源码发布。
- Host 与 Client 分端实现，Client 不得访问文件系统或会话日志。
- 图表与界面沿用现有实现（React + 手写 CSS/SVG），不为局部改动引入新框架或构建流程。
- 保持现有 DSH 扩展 API 兼容方式；`package.json` 未声明宿主版本约束，不要添加 `engines.dsh` 或 DSH peer 依赖。
- 插件版本号在 `package.json`，与宿主版本号无关；已验证宿主版本见 README 的「兼容性」。

## 目录与职责

| 路径 | 职责 | 随包发布 |
| --- | --- | --- |
| `package.json` | 包身份、版本、Node engine、脚本、exports、`dsh.bundle` / `dsh.client` 清单 | ✓ |
| `index.js` | Host 端：扫描会话、折叠统计、按会话列表、增量缓存、Remote 服务 | ✓ |
| `client.js` | Client 端：设置页、图表、会话用量卡片、交互、主题、国际化、导航图标 | ✓ |
| `cordis.patch.yml` | 插件行注册（id `usage-stats`） | ✓ |
| `locale/en.json`、`locale/zh.json` | 插件清单标题与描述（不是页面文案） | ✓ |
| `icon.svg` | 插件图标 | ✓ |
| `README.md`、`README.zh-CN.md` | 用户文档（英文 / 中文） | ✓ |
| `LICENSE` | MIT 许可 | ✓ |
| `test/host.test.mjs`、`test/client.test.mjs` | Host / Client 测试 | — |
| `AGENTS.md` | 本文件：开发代理指南（中文） | — |
| `CONTRIBUTING.md`、`SECURITY.md` | 贡献指南与安全策略 | — |
| `.github/workflows/ci.yml` | CI 矩阵与 package 检查 | — |

`npm pack` 发布 `files` 清单加上 npm 自动带入的 `package.json`、`LICENSE` 与两份 README；测试、AGENTS、贡献/安全文档与 CI 只留在仓库中。

## 常用命令

```sh
npm run check       # node --check index.js && node --check client.js
npm run test:host   # 运行 Host 端测试
npm run test:client # 运行 Client 端测试
npm test            # 运行全部测试
npm pack --dry-run  # 检查实际发布内容
```

修改代码后至少运行 `npm run check` 和与改动端对应的测试；无法确定影响范围时运行 `npm test`。涉及导出、插件清单或发布文件时再运行 `npm pack --dry-run`。CI 在 ubuntu/windows × Node 22/24 上运行 `npm run check` 与 `npm test`，另有 package job 运行 `npm pack --dry-run`。

## 架构与集成要点

```text
本机会话日志（只读）
  → sessionPersistence.list() / sessionQuery.readSession(id)
  → foldSession() 折叠每会话用量
  → <profile>/plugin-state/usage-stats-cache.json（内存 + 原子落盘）
  → aggregateStats() 汇总为 wire snapshot
  → Remote dsh-usage-stats#usageStats/command
  → client.js UsageStatsView / 图表组件
```

- **Host**：`inject = ['typert']`；`ctx.provide('usageStats', { command })`；Typert invocation id 为 `dsh-usage-stats#usageStats/command`；action 为 `getStats`（可带 `force`）与 `refresh`；错误码为 `bad-request`、`stats-unavailable`、`scan-failed`。Typert 不可用时服务仍会提供，但设置页无法加载。
- **Client**：入口必须是 `window.__ModuleLoader__.load({ id: 'dsh-usage-stats', factory(require) { ... } })`，只 `require('react')`；`inject = ['slots', 'locale', 'remote', 'typert']`；用 `ctx.remote.$mount()` 注册同一 invocation（strict codec），通过 `ctx.get('remote.usageStats').command()` 调用。
- **Slots**：`settings.section`（id `usage-stats`、order 101、locale `usage-stats`）返回 `actions.refresh` 与 `hooks: { stats, locale }`；`settings.section.icon` 使用同一 id，只画柱状图图标，不修改宿主 DOM。
- **主题与国际化**：主题取 Slot 的 `useTheme` 标准 prop 的 `active.colorScheme`，取不到回退 `light`；文案用 `ctx.locale.register('usage-stats', { zh, en })` 注册、`ctx.locale.bind('usage-stats')` 绑定。

## 不能破坏的行为

### Host

- 保持日志读取只读，不修改宿主持久化数据；失败返回 `{ error: { code, message } }` 对象而不是抛异常。
- 统计口径与失败处理必须与两份 README 的「数据来源与统计口径」一致；不要单方面改动 Token 求和、自然日、轮次与最长聊天规则。
- 不要重复计数：fork 会话跳过 `seq < inheritedEventCount` 的继承前缀。
- 统计范围等于当前持久化列表：未归档与归档会话都计入；离开列表（删除、移出存储）的会话必须连同折叠缓存一起移除，不得继续计入累计。读取失败或 `migration-required` 不得让累计值回退，只有从未统计过的会话计入 `skipped`；保留失败冷却。
- 按会话列表始终返回；过滤条件为「仍在持久化列表、非子智能体、折叠 Token > 0」，按 Token 降序、最多 200 行（已归档会话也包含）。标题取宿主会话列表的投影结果，读取失败只影响标题，不得写进折叠缓存。不要重新引入对 Workspace 注册表归档集合的依赖。
- `MAX_SESSIONS = 20000` 只限制每轮扫描从当前列表读取的会话数；超限但有缓存的会话仍计入，未缓存的跳过；`counted ≤ total`。
- 只有发给 Client 的每日明细受约 400 天回看限制；累计、峰值、最长聊天与模型分布基于全部折叠历史。
- 缓存结构变化时同步处理版本迁移与增量逻辑（当前 v4，兼容 v2/v3）；缓存原子写入，绝不写进插件包目录；缓存只在启动时读入内存一次。清空历史的正确流程是「完全退出宿主 → 删除缓存文件 → 重启」，文档不得写成「删文件后刷新」。

### Client

- 入口形状、`inject`、Remote strict codec、`settings.section` / `settings.section.icon` 注册与 hooks 名称都有测试锁定，改动需同步 `test/client.test.mjs`。
- 保留五种界面状态：首次加载骨架、`stats === null` 整页错误与重试、刷新失败顶部可重试 banner（保留旧数据）、`SectionBoundary` 渲染兜底、`totals.tokens <= 0` 空状态。
- 概览固定三项（累计 Token、峰值 Token、最长聊天），不要恢复已移除的连续天数指标。
- 热力图：Daily / Weekly / Cumulative 三模式；格子 11px，周数在 13–53 之间自适应；悬停与摘要随模式变化，且摘要只统计网格实际绘制的区间。
- 趋势图：`windowDays = rangeDays + 1`（近 7 / 30 日为 8 / 31 个点）；按窗口内用量取前 6 个模型；缺失日为 0；X 轴最多 8 个标签。
- 环形图取前 5 模型 + Other；占比列表与悬停 share 使用同一总量。
- 会话用量卡片只渲染 `stats.bySession.rows`（已归档会话也包含在内），缺 `stats.bySession` 时整卡不渲染；标题为空显示「未命名会话 · 短 id」。
- 刷新按钮为 sticky 右下角，触发 Host 全量重扫；busy 时禁用并显示「统计中…」。
- 用户可见文案只放在 `client.js` 的 `zh` / `en` 字典，两本字典 key 必须一致且无未使用 key；`locale/*.json` 只用于插件清单元数据。
- 样式只用宿主已定义的 `--dsw-*` token；不修改宿主 DOM，不使用未定义 token；导航图标通过 `settings.section.icon` 注册。

## 测试

- `test/host.test.mjs` 是独立 `node:assert/strict` 脚本：`boot(sessions, options)` 构造假 Cordis 上下文与假服务，`withStateDir()` 用 `mkdtemp` 与 `DSH_PROFILE_DIR` 隔离状态目录。新增行为先加 `testX()`，再把它加入底部 `tests` 数组。
- `test/client.test.mjs` 在导入前 mock `globalThis.window.__ModuleLoader__`，用最小 `ReactStub` 执行 `plugin.apply(ctx)`；`plugin.__test` 暴露纯 helper。测试覆盖注册契约、主题标准 prop、字典一致性、CSS token 与关键组件渲染；修改 helper 时同步更新 `__test` 与断言。
- 任何行为变化都必须有回归测试；禁止只改断言掩盖回归；测试只用合成数据，不得读取真实会话、DSH profile、日志、凭据或个人信息。

## 开发规范

- 优先小而集中的修改，保持现有代码风格与模块边界；不做与任务无关的重构、格式化或依赖升级。
- 修改行为时同步更新相关测试，不要只改断言。
- 用户可见功能、统计口径、安装方式或限制变化时，同步更新两份 README，章节、数值与口径逐条对应。
- 不提交真实会话日志、个人数据、缓存文件或本地配置。

## 提交与发布

- 未获用户明确要求，不提交、推送、打标签或发布。
- 发布前运行 `npm run check`、`npm test`、`npm pack --dry-run`，并核对发布清单与两份 README。
- 保持 `package.json`、Git 标签（`v<version>`）与 GitHub Releases 一致。

## 验证要求

1. 语法检查与相关测试通过；无法运行或失败时在回复中说明原因，不要声称已验证。
2. 新增或改变的行为有对应测试。
3. 用户可见文案中英文保持一致，两份 README 的章节、数值、口径与文件清单一致。
4. 统计口径、缓存、发布清单与隐私边界没有意外变化。
5. 文档与最终实现一致，工作区只包含本任务需要的改动。
