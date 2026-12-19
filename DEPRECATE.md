# DEPRECATE · Helix-MCP-Learner（研究档案，2026-12-19）

**状态：默认路径退役，保留为研究档案。** 不再为新 MCP 接入使用 MCP-Learner；不据此新增功能或层。

## 依据（两轮 A/B 实测）

- 证据与命令：[`helix-mind/docs/helixECO/observations/2026-12-19/mcp-ab-removal.md`](../helix-mind/docs/helixECO/observations/2026-12-19/mcp-ab-removal.md)
- 同 server / 同方式 A/B：
  - 官方 `@modelcontextprotocol/server-filesystem@2.5.0`：A（Learner manifest → Tentacle）丢
    18/18 的 `title`、`annotations`、`outputSchema` 与 `inputSchema.$schema`；B（官方 SDK client）
    保留。成功调用/失败传播两条 A 能通，但 A 无任何已测优势。
  - 官方 `@amap/amap-maps-mcp-server@0.0.8`：两套 12 tools；A/B 字段（该 server 只有
    name/description/inputSchema）同等，失败传播/参数填充同等；**变更响应 A 失败**（旧 manifest 需
    手动重学，B fresh `tools/list` 可见新描述）。AMap 成功调用仍 `UNMEASURED`（无 key）。
- 依赖扫：无外部 Rust/Cargo 代码依赖本仓；主要是文档引用。因此默认路径退役不直接断运行代码。
- 与 MCP 官方/前沿的对照：工具提供 schema/annotations/outputSchema；原层把它们丢掉了，
  没有可测增益；安全性应在 Tuck 边界做，而不是用翻译层替代标准协议。

## 现在的定位

- 需要 MCP：使用官方 MCP client SDK，通过 **Tentacle**（真正的工具执行层）薄驱动；
  执行前走现有 Anaphase safety gate → Tuck。不要经 `mcp-learner call`（它只是 diagnostic）。
- 本仓的价值只剩：历史实验记录、以及任何未来被明确需要的「tools/list → 审查清单」小工具。
- 不再修改 README 的旧设计/旧测试数字；**以本文件为准**。旧“全链路畅通”等说法是快照，已过时。

## 不再做什么

不继续扩展学习器、不新增 Manifest 层、不为它开新 CLI/规范、不把「剥皮」当成果继续讲。
不直接删仓库（历史保留）；不把这一状态写成“CI-144 已被证伪”——CI-144 的裁决还没做。

## 何时重开 / 复检

只有当出现**一个标准 MCP SDK 做不到、且有可复现测量的具体缺口**，才开一次小实验；
否则本仓保持档案状态。可逆：本文件与 README 横幅可撤；没有生产行为依赖。

## 替代实现（2026-12-19）

`helix-tentacle/scripts/mcp-sdk-bridge/` 用官方 @modelcontextprotocol/sdk@1.32.3 走 Tentacle；见 helix-tentacle rs@177b3fd。
