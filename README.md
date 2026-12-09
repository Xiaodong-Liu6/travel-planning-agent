# 旅蛙 TravelFrog —— 双引擎智能旅行规划系统

一个「规则推荐 + LLM Agent」双引擎驱动的智能旅游规划平台：

- **推荐引擎**：基于用户六维偏好（季节 / 风格 / 预算 / 天数 / 人群 / 出发地）计算三维相似度并动态加权，输出 Top-5 候选城市；
- **旅蛙 Agent**：自研轻量 Agent 框架，通过 MCP 协议调用高德地图、心知天气、百度图片等真实数据服务，自动生成带地图路线与景点美食图片的完整旅行攻略；
- **多端接入**：Web（FastAPI + WebSocket）、飞书、QQ、CLI 四端统一消息网关。

![architecture](docs/architecture.png)

## 项目结构

```
├── TravelFrog/                  # Agent 主应用
│   ├── agent/                   # Agent 核心循环 / 上下文 / 记忆 / 技能 / 工具
│   │   ├── loop.py              # LLM–Tool 多轮交互循环（含熔断收敛）
│   │   ├── context.py           # 上下文构建
│   │   ├── memory.py            # 三层记忆（短期 / 摘要压缩 / 长期）
│   │   ├── skills.py            # 技能按需加载
│   │   └── tools/               # 工具注册表与本地工具
│   ├── bus/                     # 异步消息总线（生产者-消费者）
│   ├── channels/                # 多渠道适配器（web / feishu / qq / cli）
│   ├── gateway.py               # 多渠道统一网关
│   ├── providers/               # LLM Provider 抽象（OpenAI 兼容接口）
│   ├── mcp_servers/             # 自建 MCP Server（高德 / 心知天气 / 百度图片）
│   ├── session/                 # 会话管理与状态持久化
│   └── config.py                # 配置加载（环境变量 > config.json）
└── travel-recommend-system-main/  # 规则推荐引擎（Flask + SQLite）
    ├── recommendation/          # 相似度匹配 / 动态权重 / 候选筛选
    └── tests/                   # pytest 单元测试
```

## 核心特性

- **Agent 框架**：渠道层 / 消息总线 / 网关 / Agent 循环 / 工具注册表五模块解耦；ReAct 思维循环驱动自主工具调用
- **四层熔断收敛**：单轮工具调用上限、重复调用熔断、无新信息降级、最大迭代约束，将工具调用收敛至 2–4 轮
- **MCP 协议**：标准化接入 3 个外部服务端（高德地图 / 心知天气 / 百度图片），支持任意 MCP 客户端复用
- **多级会话隔离**：基于 session_key 隔离会话、旅行状态与工具调用记录，支撑多用户并发
- **三层记忆机制**：短期窗口保留 → 超长对话摘要压缩归档 → 长期记忆跨会话注入；旅行状态结构化持久化，服务重启自动恢复

## 快速开始

### 1. 安装依赖

```bash
cd TravelFrog
pip install -r requirements.txt
```

### 2. 配置密钥

```bash
cp config.example.json config.json
```

编辑 `config.json`，填入以下 Key（也可用环境变量 `NANOCLAW_API_KEY` 覆盖硅基流动 Key）：

| 配置项 | 用途 | 申请地址 |
|---|---|---|
| `api_key` | LLM（硅基流动 OpenAI 兼容接口） | https://siliconflow.cn |
| `amap.api_key` | 高德地图 POI / 路线 / 地理编码 | https://lbs.amap.com |
| `seniverse.api_key` | 心知天气实时天气 | https://www.seniverse.com |

> `config.json` 已在 `.gitignore` 中，不会被提交。

### 3. 启动

```bash
# CLI 模式
python main.py

# Web 模式（含 WebSocket）
python -m channels.web

# 推荐系统（可选，独立服务）
cd travel-recommend-system-main
pip install -r requirements.txt
python app.py
```

## 测试

```bash
cd travel-recommend-system-main
pytest tests/
```

## License

MIT
