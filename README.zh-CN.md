# dsh-usage-stats · 使用统计

[English](README.md) | 中文

[GitHub 仓库](https://github.com/ailawu0409/dsh-usage-stats) · [发布记录](https://github.com/ailawu0409/dsh-usage-stats/releases) · [问题反馈](https://github.com/ailawu0409/dsh-usage-stats/issues)

[![CI](https://github.com/ailawu0409/dsh-usage-stats/actions/workflows/ci.yml/badge.svg)](https://github.com/ailawu0409/dsh-usage-stats/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

DeepSeek Harness 的设置面板插件：在「设置 → 使用统计」中展示本机会话的 Token 用量、按会话的用量排行、活跃情况、聊天时长与模型分布。

> **非官方插件：** 与 DeepSeek 官方无隶属关系，也未经其背书。DSH 扩展 API 可能随版本变化。
>
> **版本说明：** `package.json` 中的版本号（当前 `0.3.3`）是插件版本，不是宿主版本；清单未声明宿主版本约束，因此下方兼容性说明仅供参考。

## 功能

- **概览**：三项终身指标——累计 Token 数、单日峰值 Token 数、最长聊天时长，不随趋势区间变化。
- **Token 活动热力图**：GitHub 风格周网格，支持「每日 / 每周 / 累计」三种着色模式。悬停格子显示日期与当前模式下的数值；摘要行随模式切换，且只统计网格实际画出的区间。格子保持固定尺寸，面板宽度内显示 13–53 周。
- **每日 Token 趋势图**：按模型分色的平滑折线，支持「近 7 日 / 近 30 日」（含今天共 8 / 31 个点，日期轴最多 8 个标签，只绘制区间内用量前 6 的模型）。悬停显示竖向参考线与当日各模型明细。
- **模型用量**：环形图显示前 5 个模型加一个聚合的「其他模型」段，右侧列表使用同一占比。
- **会话用量**：按 Token 用量从高到低列出未归档会话（最多 200 条，卡片内滚动），每行显示标题、最近活跃日期和相对最高用量会话的占比条。已归档、已删除和子智能体会话不在此列表，但仍计入上方累计；没有标题的会话显示为「未命名会话 · 短 id」。列表反映最近一次统计时的归档状态——归档后请重新打开本页或点击「刷新」。
- **贴合宿主**：跟随亮暗主题与官方字体，提供中英文界面，并出现在设置导航中（位于「归档管理」下方）。
- **状态、刷新与底部说明**：首次加载显示骨架；没有用量时显示空状态；首次加载失败显示整页错误与重试；刷新失败保留已有数据并只在顶部显示一条可重试提示；渲染崩溃由错误边界兜底。右下角 sticky「刷新」按钮会触发对当前列表中所有会话的全量重扫，而不只是重绘。底部说明行汇总已统计会话数、保留历史、已跳过会话、命中上限时的截断提示，以及「数据来自本机会话日志，仅在本机统计」。

## 兼容性

- 已在 DeepSeek Harness `0.3.0-rc.1`（桌面版）上验证；建议使用该版本或更新版本。亮暗外观由宿主的 `useTheme` 插槽标准 prop 提供，宿主未提供时回退为亮色。
- 会话用量卡片依赖宿主的 Workspace 注册表（归档状态）与会话列表服务（标题）；缺少时卡片或标题不可用，但其余统计仍正常工作。设置导航图标需要 DSH 0.2.2 或更新版本；更旧宿主显示默认齿轮，不会报错。
- 宿主需要 Node.js 24.x 系列的 24.22.3 或更高版本，或 Node.js 26.13.1 或更高版本；插件自身的开发与测试仍可在 Node.js 22 或更高版本上运行。无第三方运行时依赖，也无构建步骤。
- 设置界面提供中英文。DSH 目前提供八种界面语言（zh、en、ja、es、fr、de、ru、pt）；其余六种对本插件回退到英文。

## 安装

先打开一次 DeepSeek Harness 桌面版，让其 `desktop` profile 完成初始化，然后完全退出应用，再执行任何 `dsh plugin --profile desktop ...` 命令。该命令会管理 profile，不能在应用仍使用 profile 时运行。

从 GitHub 安装：

```sh
dsh plugin --profile desktop add github:ailawu0409/dsh-usage-stats
```

如需安装指定版本，可使用对应标签，例如：

```sh
dsh plugin --profile desktop add github:ailawu0409/dsh-usage-stats#v0.3.3
```

本地开发时，把包目录加入 profile：

```sh
dsh plugin --profile desktop add /path/to/dsh-usage-stats
```

安装 fork 的仓库时使用 `github:<你的账号>/dsh-usage-stats`。重启 DeepSeek Harness 后打开 **设置 → 使用统计**（位于「归档管理」下方）。如果使用 `desktop` 以外的 profile，请在以上命令中统一替换 `desktop`。

### 升级

先备份重要的本机数据，完全退出 DeepSeek Harness，再次执行安装命令获取目标版本，然后重启应用。升级前请查看[发布说明](https://github.com/ailawu0409/dsh-usage-stats/releases)。升级不会主动清空现有插件缓存文件。

### 卸载

先完全退出 DeepSeek Harness，再移除插件并重启：

```sh
dsh plugin --profile desktop remove dsh-usage-stats
```

移除插件不会删除缓存文件。若同时想清除本机统计数据，请在应用未运行时删除 `<profile>/plugin-state/usage-stats-cache.json`。

## 数据来源与统计口径

全部数据来自**本机会话日志**（只读，不联网、不上报）。插件通过宿主的会话服务读取数据；唯一写入的是自己的折叠缓存文件。

- 累计 Token：所有 `assistant/message` 的 `usage` 求和（`totalTokens` 存在且大于 0 时优先，否则 `inputTokens + outputTokens`）。
- 峰值 Token：单日最高用量，按本机时区自然日。
- 最长聊天时长：单会话内各轮已完成的 `turn/start → turn/end` 时长之和的最大值，避免跨夜空闲被计入。
- 轮次：按 `turn/start` 的**开始日**计数，跨午夜的轮次计在开始那天。
- 模型名称：取 `message.source.model`，回退 `source.provider`，再回退 `unknown`。
- 去重：fork 会话跳过从父会话继承的前缀，避免重复计数。
- 终身总量与明细窗口：累计、峰值、最长聊天与模型分布基于**全部**折叠历史；只有发给 Client 的每日明细受约 400 天回看限制（今天 + 前 400 天），足以覆盖 53 周热力图与两个趋势区间。
- 历史保留：会话被归档、移出存储或永久删除后，其已折叠的用量仍计入累计、峰值、热力图与模型分布；页面底部会注明「其中 N 个会话已不在列表中，历史用量仍计入」。读取失败或 `migration-required` 的会话不会让累计值回退——沿用上次结果，只有从未统计过的会话才计入「已跳过」。
- 会话列表：只列出「仍在持久化列表中、不在 Workspace 注册表归档集合中、不是子智能体会话、且 Token 用量大于 0」的会话；按 Token 用量降序，最多 200 条。标题取自宿主会话列表的投影结果（与侧栏一致）；没有标题时回退为「未命名会话 · 短 id」。归档集合不可用时，响应省略按会话列表，页面隐藏该卡片。
- 上限：单次扫描最多读取/折叠 **当前列表中** 20,000 个会话；已缓存条目与保留历史仍计入，因此页面显示的会话数可能超过 20,000。

## 本地数据与隐私

插件没有遥测、分析或网络请求。它通过 DeepSeek Harness 的会话服务只读本地会话日志，并且每个 profile 只写入一个文件：

- `<profile>/plugin-state/usage-stats-cache.json` —— 折叠后的每会话 Token 数、按日模型桶、轮次数、聊天时长，以及会话是否已不在列表中的标记。缓存包含会话 ID 与模型名，但不含消息正文、提示词、标题或凭据。

每个 DSH profile 有独立的 `plugin-state` 目录。缓存只在插件启动时读入内存一次，后续扫描不会重新读盘。如需清空全部历史，必须**先完全退出 DeepSeek Harness，删除缓存文件，再重启应用**——运行中删除文件不会清掉内存缓存，下一次扫描会把保留历史重新写回。请把缓存视为本机数据，未经检查不要附到公开 issue。

## 性能与缓存

- 打开页面是增量统计：只有自上次扫描以来发生变化的会话会被重新读取。
- **刷新**会重新读取当前列表中的所有会话，并绕过不可读会话的短暂失败冷却，因此可能比普通打开更久。扫描有边界，并发请求会合并为一次扫描。
- 插件启动后不久会预热一次统计，因此首次打开通常直接命中缓存。

## 常见问题

- **设置里看不到「使用统计」**：确认包已安装到当前 profile，并重启 DeepSeek Harness。
- **页面提示无法读取用量统计**：Client 无法挂载或调用 Host Remote。刷新页面、确认宿主版本和 profile 插件后重启 DeepSeek Harness。
- **有会话被跳过**：某个日志无法读取或被标记为 `migration-required`；插件会保留上次结果，只把从未统计过的会话计入跳过。失败的读取会在之后或点击「刷新」时重试。
- **刷新失败但旧数字还在**：这是有意的设计——刷新失败不得清空已有数据。请重试；如果持续失败，重启应用。
- **会话用量卡片缺失或未更新**：宿主可能没有提供 Workspace 注册表的归档集合，或页面尚未在归档变化后重新统计。点击「刷新」；如果注册表不可用，卡片会保持隐藏，但其他统计不受影响。
- **清空历史没有生效**：必须先完全退出 DeepSeek Harness，再删除缓存文件并重启——见[本地数据与隐私](#本地数据与隐私)。

## 开发

```sh
npm run check       # node --check index.js client.js
npm run test:host   # 仅运行 Host 端测试
npm run test:client # 仅运行 Client 端测试
npm test            # 运行全部测试
npm pack --dry-run  # 检查实际发布内容
```

无第三方运行时依赖。测试使用临时目录与假服务，不会接触真实会话数据。CI 在 ubuntu / windows × Node 22 / 24 上运行 `npm run check` 与 `npm test`，另有 package job 运行 `npm pack --dry-run`。

## 结构

| 文件 | 作用 |
| --- | --- |
| `index.js` | Host 半：扫描会话日志、折叠统计、按会话列表（未归档）、持久缓存、Remote 服务 |
| `client.js` | Client 半：设置页、热力图/折线/环形图、会话用量列表、悬停浮层、i18n、导航图标 slot |
| `cordis.patch.yml` | 插件行注册 |
| `locale/*.json` | 插件清单标题与描述 |
| `icon.svg` | 插件图标 |
| `package.json` | 包导出、DSH 插件配置、`files` 清单与开发脚本 |
| `test/host.test.mjs`、`test/client.test.mjs` | Host / Client 测试 |
| `AGENTS.md` | 开发代理指南（中文） |
| `CONTRIBUTING.md`、`SECURITY.md` | 贡献指南与安全策略 |
| `.github/workflows/ci.yml` | CI 矩阵与 package 检查 |

`npm pack --dry-run` 实际发布 10 个文件：`index.js`、`client.js`、`cordis.patch.yml`、`locale/en.json`、`locale/zh.json`、`icon.svg`，以及 npm 自动带入的 `package.json`、`LICENSE`、`README.md`、`README.zh-CN.md`。`AGENTS.md`、`CONTRIBUTING.md`、`SECURITY.md`、CI 配置与测试只留在仓库中。

## 已知限制

- 删除会话不会减少历史累计（有意设计）：避免「删掉会话后数字变小」。
- 清空历史必须完全重启宿主——见[本地数据与隐私](#本地数据与隐私)。
- Token 口径与 ZCode 不同：本插件优先用 `usage.totalTokens`，否则用 `inputTokens + outputTokens`；ZCode 的 `computedTotalTokens` 是 `input + cache + output`，两者可能不同。ZCode 的原始用量明细默认只保留 30 天，本插件保留终身累计，仅每日明细限制为约 400 天。
- 「近 7 日」趋势图绘制 8 个点、「近 30 日」绘制 31 个点；日期轴最多显示 8 个标签，且只绘制所选区间内用量前 6 的模型。
- 20,000 上限只作用于单次扫描的当前列表会话，不作用于保留历史，因此底部会话数可能更高。
- 「会话用量」列表最多显示 200 行，且只反映最近一次统计时的归档状态。列表依赖宿主的 Workspace 注册表；该服务不可用时卡片不显示，其余统计不受影响。
- 设置面板较窄时热力图会减少周数而不是缩小格子，因此窄面板看不到完整一年。
- 累计 Token 为 0 时显示空状态；已有缓存历史的安装在源会话消失后仍可能保留数字。

## 贡献与安全

- 贡献指南：[CONTRIBUTING.md](CONTRIBUTING.md)
- 安全策略：[SECURITY.md](SECURITY.md)

## 许可

MIT，见 [LICENSE](LICENSE)。
