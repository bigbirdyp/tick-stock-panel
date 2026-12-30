# tick-stock-panel MCP 服务器

通过 stdio MCP 将工作台的公开接口交给 AI 客户端，用于查行情、读扩展表和策略、核对告警及运行回测。这份指南对应当前 TSP 候选工作区。

```
AI 客户端 ⇄ MCP stdio (本服务器) ⇄ HTTP + Bearer Token ⇄ 面板开放网关
```

权限、限流、契约全部复用面板的开放接口层 — 本服务器只是一层薄桥, 面板侧的 Token scope 是最终权威。

## 准备

1. 启动工作台，按需同步数据。打开「设置 → 开放接口 → 新建 Token」，勾选「用于本机 MCP」和任务所需权限。
2. 保存仅显示一次的 Token 到客户端环境。准备 Python 3.11+、uv 和本项目的 `mcp-server` 目录。

## 配置到 MCP 客户端

下面是采用 `mcpServers` 配置的 stdio 客户端示例。将目录替换为本机的实际绝对路径。

```json
{
  "mcpServers": {
    "tick-stock-panel": {
      "command": "uv",
      "args": ["--directory", "/absolute/path/to/tick-stock-panel/mcp-server", "run", "--frozen", "tsp-mcp-server"],
      "env": {
        "TSP_BASE": "http://127.0.0.1:3018",
        "TSP_TOKEN": "tspmcp_xxxx",
        "TSP_SCOPES": "read:market,read:ext,read:analysis"
      }
    }
  }
}
```

- `TSP_BASE` 默认为 `http://127.0.0.1:3018`。只能直连后端的 HTTP 或 HTTPS 端口，允许 `127.0.0.1`、`[::1]` 和 `localhost`（固定为 `127.0.0.1`）。不要填写开发前端端口、代理地址或路径。请求不使用环境代理，也不跟随重定向。
- `TSP_TOKEN` 使用以 `tspmcp_` 开头的本机专用令牌。升级时请替换原来的普通令牌并重启 MCP 客户端。旧令牌仍可供普通脚本使用，不再使用的令牌可在面板吊销。
- `TSP_SCOPES`: 逗号分隔, 决定暴露哪些工具 (默认只读三档)。**真正的权限裁决在面板网关** — 声明了没授权的 scope, 调用会得到 403, AI 能看到错误并停止

### 本机访问边界

MCP 只使用 stdio，不监听网络端口。后端要求专用令牌从回环地址直接访问本机地址，拒绝带转发标记的请求，也不签发事件流票据。`API_TOKEN_LOCAL_ONLY=0` 不能解除此限制。普通 API 令牌和网页会话仍沿用原有规则。

Docker 部署时，MCP 进程需要与面板共享网络命名空间才能通过回环地址直连。可在同一容器中运行，或在本机通过 `--network container:TickFlow_Stock_Panel` 启动独立的 MCP 容器。宿主机通过映射端口访问时，后端可能看到网桥地址并拒绝请求。

请勿通过隧道或隐藏来源的代理转发本机接口。后端无法区分这类本机中转和直连，也无法限制客户端拿到结果后是否发送给云端模型。

### 验证连接

在仓库根目录执行。终端先配置 `TSP_TOKEN`，必要时设置 `TSP_BASE`。使用只读权限验证时，Token 应包含 `read:market` 和 `read:analysis`。

```bash
uv --directory mcp-server run --frozen python smoke_test.py
```

冒烟会进行握手、列出工具，并查询标的、市场总览和市场环境。查询示例使用已同步的本地数据。单独运行 `tsp-mcp-server` 时，进程等待客户端在标准输入上发 JSON-RPC 消息。

## 工具清单 (按 scope)

| scope | 工具 | 说明 |
| :--- | :--- | :--- |
| `read:market` | `search_instrument` | 代码/名称/拼音搜标的 |
| | `get_kline` | 标的日K (前复权) |
| | `get_index_kline` | 指数日K |
| | `get_market_overview` | 涨跌家数/成交额/涨停连板/情绪 |
| `read:analysis` | `get_regime_state` | 最新市场环境阶段 |
| | `list_strategies` / `get_strategy_detail` | 策略清单与定义 |
| | `get_recent_alerts` | 最近告警 |
| `read:ext` | `list_ext_tables` / `query_ext_table` | 自有数据表查询 |
| `write:ext` | `write_ext_rows` | 写入扩展表 (进入策略数据面, 慎授) |
| `read:analysis` | `list_factor_columns` / `get_mining_run` / `get_mining_result` | 查询因子目录、任务进度与候选的样本外表现 |
| `write:factor` | `validate_factor` / `trial_factor` / `create_factor` | 校验、试算 DSL 公式并创建因子 |
| `run:backtest` | `run_factor_backtest` / `run_factor_batch` | 指定标的、起止日期、分组、调仓和交易成本 |
| `run:mining` | `start_factor_mining` | 为指定因子提交挖掘任务 |
| `publish:strategy` | `publish_mining_candidate` | 发布通过面板门槛的候选 |
| `run:backtest` | `run_backtest` | 通过 Tivelo 运行普通策略回测，沿用默认前复权，支持原有 `days` 或明确的 `start` 和 `end` |

先让客户端成功调用 `search_instrument`，再把返回的代码交给 `get_kline`。需要回测时从 `list_strategies` 获取本机策略 ID。MCP 回测使用默认前复权。要使用后复权或动态复权，可在面板的「复权方式」选择，或通过 [Open API](../examples/open-api/README.md) 的 `price_basis` 指定。

## 外部 Agent 的因子研究流程

完整流程在面板签发 Token 时勾选「用于本机 MCP」和五项权限，并为 MCP 客户端设置
`TSP_SCOPES=read:analysis,write:factor,run:backtest,run:mining,publish:strategy`。
单独评估已注册因子只需要 `read:analysis,run:backtest`。

| 步骤 | MCP 调用 | 对应 REST 契约 |
| --- | --- | --- |
| 查目录 | `list_factor_columns()`，从 `columns[].id` 选输入 | `GET /api/backtest/factor/columns` |
| 设计公式 | 依次把同一个 `formula` 交给 `validate_factor`、`trial_factor`，检查 `ok` 和覆盖情况 | `POST /api/factors/validate`、`POST /api/factors/trial` |
| 保存 | `create_factor(factor_id, label, formula)`，记下返回的 `id` 和 `version` | `POST /api/factors/custom`，请求字段为 `id`。Token 创建时 ID 冲突返回 409 |
| 检验 | 对该 ID 调用 `run_factor_backtest`，比较多个 ID 用 `run_factor_batch` | `POST /api/backtest/factor/run` 或 `/api/backtest/factor/batch` |
| 挖掘 | `start_factor_mining(factor_names, symbols, start, end)`，记录 `run_id` | `POST /api/backtest/mining/runs` |
| 选候选 | 用 `get_mining_run` 轮询；状态为 `succeeded` 或 `succeeded_with_budget_exhausted` 后调用 `get_mining_result` | `GET /api/backtest/mining/runs/{run_id}` 和其 `/result` |
| 发布 | 从 `candidates` 中选出 `factor_names` 包含目标 ID 且 `gate.qualified` 为真的候选，传原始 `signature` 给 `publish_mining_candidate` | `POST /api/backtest/mining/runs/{run_id}/candidates/{signature}/publish`，REST 客户端须对签名做路径段编码 |
| 复测 | 用发布返回的 `strategy_id` 调用 `run_backtest`，明确传入标的池、资产类别、日期和成本 | `POST /api/backtest/strategy/run` |

单因子检验的 MCP 参数示例（日期仅用于说明请求格式）：

```json
{"factor_name":"uf_momentum","symbols":["600000.SH","000001.SZ","000002.SZ"],
 "start":"2025-01-02","end":"2025-12-31","asset_type":"stock",
 "options":{"n_groups":2,"rebalance":"weekly","weight":"equal","fees_pct":0.0002,"slippage_bps":5}}
```

保存 DSL 因子前，面板还会用最近 40 个股票交易日验证非空输出。因子回测结果可能带有
`error` 或空统计，Agent 应先检查结果再解读 IC/IR。只研究新因子时挖掘请求传
`factor_names=[新因子ID]`。挖掘对历史长度和市场环境数据有要求；具体以面板返回的校验原因为准。
`exploratory` 用于初筛，需发布时使用 `balanced` 或 `strict`。没有合格候选时结束本次研究。
任务运行中读取结果返回 409，失败或取消后读取返回 422。网关的 403 表示 Token 缺少授权
或该操作未开放。在发布响应丢失时可用同一任务和签名重试，策略 ID 由服务端确定。

本次扩展基于 `online@5cb0e2cd`。合入上游版本时，先核对 Tier A 开放契约快照、
Token 权限清单及挖掘结果中的 `gate` 和 `signature`。在 `mcp-server/` 运行
`PYTHONPATH=src uv run python -m unittest discover -s tests` 可验证工具到 REST 的参数映射。

## 设计说明

- **薄桥原则**: 所有权限/限流/契约由面板网关裁决, 本服务器不持有任何业务逻辑, 面板升级自动受益
- 工具返回原文 JSON, 错误以可读文本返回 — LLM 可据此自行纠正参数
- 更底层的 REST 契约与示例见 [examples/open-api](../examples/open-api/README.md) 与 [docs/features.md → 开放接口](../docs/features.md)

如果工具可见但返回 403，分别核对 Token scope、`TSP_BASE` 和开放接口网络门禁。部署问题或要让 AI 开发扩展，见 [AI 接入指南](../docs/ai-integration.md)。
