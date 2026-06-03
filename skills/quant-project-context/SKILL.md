---
name: quant-project-context
description: Use FIRST when working on any quantitative trading codebase to understand project layout, terminology, testing commands, and code conventions. Guides discovery of project structure before coding. Works across any quant project.
---

# 量化项目上下文（通用）

进入任何量化项目前，先用以下 checklist 快速建立认知：

## 探索 Checklist

按以下顺序探查项目，每项 1-2 分钟内完成：

1. **顶层目录**：`ls` 项目根，识别主要模块（features / backtest / live / train / tests / configs）
2. **测试命令**：看 `pyproject.toml` 或 `Makefile` 找 pytest 命令
3. **回测入口**：找 `backtest.py` / `run_backtest.py` / CLI main
4. **实盘入口**：找 `live/` / `run_daily.py` / `paper_trading/`
5. **特征库位置**：找 `features/` 目录，看是单文件还是 registry 模式
6. **配置文件**：YAML / JSON / Python dict，看参数组织方式
7. **README / AGENTS.md / CLAUDE.md**：项目自带的人类可读说明

## 量化术语速查

| 术语 | 含义 | 典型阈值 |
|------|------|----------|
| IC | 特征与未来收益的秩相关 | \|IC\| > 0.03 |
| ICIR | IC均值/IC标准差 | > 0.5 |
| Sharpe | 年化收益/年化波动 | > 1.5 |
| Max drawdown | 峰值到谷底最大跌幅 | < 15% |
| Regime | 市场状态（risk_on / risk_off / neutral） | - |
| Blend score | 多模型信号加权融合 | - |
| Rebalance | 调仓频率（biweekly / monthly） | - |
| YTM | 到期收益率（债券） | - |
| Basis | 期现价差（期货） | - |
| Event-driven | 基于市场事件触发交易 | - |

## 通用代码规范

- **语言**：Python ≥ 3.10
- **日期**：用 `pd.Timestamp`，列名 `trade_date` / `datetime`
- **分组**：`groupby("symbol")` 后再做滚动运算
- **滚动窗口**：`rolling(window=N, min_periods=M)`
- **导入**：倾向绝对导入
- **测试**：pytest，命名 `test_*.py`

## 项目常见模式

### 特征库组织方式

| 模式 | 说明 | 识别标志 |
|------|------|----------|
| Registry | 装饰器注册特征函数 | `@register_feature` / `feature_registry.py` |
| 目录扫描 | 每个文件一个特征类 | `features/*.py` + 自动 import |
| 配置驱动 | YAML 定义特征和窗口 | `configs/features.yaml` |
| 单文件 | 大型单文件含多特征 | `features.py` / `alpha.py` |

### 回测框架类型

| 类型 | 说明 | 识别标志 |
|------|------|----------|
| CLI 驱动 | `python -m xxx backtest --config cfg.yaml` | `src/cli/main.py` 或 typer/click 入口 |
| 脚本驱动 | `python scripts/run_backtest.py` | `scripts/` 目录下 |
| Library 调用 | `from xxx import Backtester` | `src/backtest/` 下 Backtester 类 |
| Notebook 交互 | Jupyter 单元格驱动 | `notebooks/*.ipynb` |

### 实盘类型

| 类型 | 说明 | 识别标志 |
|------|------|----------|
| 全自动 | 策略 + broker API 直接下单 | `live/run_daily.py` + broker 类 |
| 半自动 | 生成 xlsx/信号，人工导入 | `generate_*.py` 或 `output/` |
| 文件驱动 | 写 CSV/JSON，外部系统消费 | `output/*.csv` / `signals/` |

## 进入新项目时的提示词

让 AI 帮你定位项目结构的最佳提问：

> "请用以下 checklist 快速探查项目结构：
> 1. 列出顶层目录和主要模块
> 2. 找到测试命令
> 3. 找到回测入口
> 4. 找到特征库位置
> 5. 找到配置文件
> 6. 给出总结"
