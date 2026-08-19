<div align="center">

# Finance Expert Team

**多智能体股票研究与组合辅助系统**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

从一个问题开始：系统自动选择研究 Agent，抓取市场数据，并生成结构化的研究报告。

</div>

> **免责声明：** 本项目仅用于教育、研究和软件工程实验，不构成投资、税务或法律建议。市场数据可能延迟、不完整或出错，请在使用前自行核验。

## 项目简介

Finance Expert Team 将基本面、技术面、市场情绪、风险和组合上下文拆分为多个可组合的 Agent，再由编排器汇总为统一的分析结果。系统优先使用免费数据源，不依赖大语言模型 API 才能运行。

主要能力：

- **单股研究**：基本面、技术面、情绪和风险分析
- **批量比较**：对观察列表或自定义股票列表进行横向比较
- **结构化研究**：通过 `research.md` 描述研究目标、股票列表和评判标准
- **组合记忆**：保存持仓、现金、券商、观察列表和风险偏好
- **交互式报告**：输出终端文本或 Plotly HTML 仪表板
- **策略回测与优化**：优化信号权重，并通过 meta-optimization 调整 Agent 阈值
- **夜间流水线**：一次命令串联权重优化和 Agent 参数优化
- **安全护栏**：包含运行时限制、合规报告和数据访问限流逻辑

## 快速开始

### 环境要求

- Python 3.11+
- 建议使用虚拟环境
- API key 均为可选；系统可使用 `yfinance` 作为基础数据源

```bash
git clone https://github.com/<your-account>/finance-expert-team.git
cd finance-expert-team
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -e .
```

如需配置可选数据源：

```bash
cp .env.example .env
# 编辑 .env，填入你自己的 API key
```

## 使用示例

```bash
# 单只股票
python main.py --ticker AAPL --query "Is AAPL a good buy right now?"
python main.py --ticker NVDA --query "Technical and fundamental outlook" --format html

# 批量研究
python main.py --batch "AAPL,NVDA,MSFT" --query "谁的估值最低"
python main.py --batch watchlist --agents fundamental risk

# 结构化研究
python main.py --research research.md

# 组合记忆
python main.py --portfolio show
python main.py --portfolio add AAPL 50 182.50
python main.py --portfolio watch NVDA
python main.py --portfolio history

# 优化
python main.py --optimize watchlist
python main.py --meta-optimize --iterations 20
python main.py --overnight watchlist
```

输出格式：

- `--format text`：终端中的 Markdown 风格报告（默认）
- `--format html`：交互式 Plotly 报告
- `--format both`：同时生成两种格式

## Agent 组成

```text
用户问题
   ↓
Orchestrator → DataAgent
   ├─ FundamentalAgent
   ├─ TechnicalAgent
   ├─ SentimentAgent
   ├─ RiskAgent
   └─ PortfolioAgent
          ↓
   ScorecardAgent → ReportAgent
```

可显式选择的 Agent：

| Agent | 作用 |
|---|---|
| `fundamental` | 估值、财务指标、盈利能力 |
| `technical` | SMA、RSI、MACD 和技术形态 |
| `sentiment` | 新闻情绪与分析师观点 |
| `risk` | VaR、Beta、波动率；默认重点运行 |
| `portfolio` | 结合持仓和风险偏好给出组合上下文 |

未指定 `--agents` 时，系统会根据问题关键词自动路由。

## 数据源与配置

数据获取采用逐级回退策略，主要包括：

1. `yfinance`
2. Alpha Vantage
3. Financial Modeling Prep
4. Stooq

可选配置项见 `.env.example`。不要提交 `.env`、个人持仓数据、缓存、生成报告或其他本地运行产物。

## 开发

```bash
pip install -e ".[dev]"
pytest
```

新增 Agent 的基本步骤：

1. 在 `agents/` 中创建继承 `BaseAgent` 的模块
2. 实现 `run(self, ticker, **kwargs) -> dict`
3. 使用 `self._result(ticker, data_dict)` 返回结果
4. 在 `agents/orchestrator.py` 注册
5. 在 `core/intent_router.py` 更新 Agent 路由 schema

## 目录结构

```text
agents/       各类研究 Agent 与报告生成
core/         编排、配置、路由、数据标准化和优化
memory/       组合记忆与持仓数据结构
regulation/   运行时安全与合规护栏
strategies/   回测引擎
optimization/ 优化参数与实验配置
research.md   结构化研究任务示例
tests/        性能与回归测试
main.py       CLI 入口
```

## 许可证

本项目采用 [MIT License](LICENSE)。第三方数据服务仍受其各自的服务条款、许可和使用限制约束。
