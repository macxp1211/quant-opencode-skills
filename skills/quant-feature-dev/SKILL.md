---
name: quant-feature-dev
description: Use ONLY when developing new features, modifying feature engineering code, or adding new factors for any quantitative trading strategy. Covers data validation, look-ahead bias prevention, rolling window implementation, backtest verification, and regression testing. Works across any project structure.
---

# 量化特征开发通用流程

## Step 1: 发现项目结构

开发前必须先理解当前项目的组织方式，而不是假设固定结构。

1. **找到特征代码目录**：搜索 `feature` 相关目录或 `*feature*.py` 文件
2. **找到特征注册机制**：是否有 registry / config / 自动扫描
3. **找到测试位置**：`tests/` 或散落在各模块中
4. **找到回测入口**：CLI 命令、脚本、或 notebook
5. **找到现有特征样例**：挑一个现有特征文件，阅读其结构和规范，模仿它

## Step 2: 特征设计

### 必须规避前视偏差

```python
# ✅ 正确：shift(1) 使用历史信息
df["feature"] = df.groupby("symbol")["close"].shift(1) * 1.05

# ❌ 错误：直接使用当日数据
df["feature"] = df["close"] * 1.05
```

### 滚动窗口规范

```python
df["ma_20"] = (
    df.groupby("symbol")["close"]
    .rolling(window=20, min_periods=10)
    .mean()
    .reset_index(0, drop=True)
)
```

- 总是 `groupby("symbol")` 先分组
- 总是设 `min_periods` 保证边界期有值
- 常用窗口：3/5/10（短期）、20（中期）、60/120（长期）
- 新窗口值需在 IC 测试中单独验证

### 极端值处理

使用 winsorize 或 clip quantile（1%-99%），不要直接丢弃。

## Step 3: 验证流程

按以下顺序逐项检查，任一不通过则停下来修复：

1. **单元测试**：新增测试文件，覆盖：
   - 滚动窗口计算正确性（边界值、NaN 处理）
   - 不同股票分组隔离
   - 极端值处理效果
   
2. **覆盖率**：非缺失值比例 > 95%

3. **IC 分析**：
   - |平均 IC| > 0.03
   - ICIR > 0.5
   - IC 时序稳定，无剧烈跳变

4. **增量测试**：
   - 单特征 IC
   - 加入 blend 后整体 IC 变化
   - 消融实验（有/无该特征的 Sharpe 对比）

5. **全量回测**：
   - Sharpe 不退化
   - 最大回撤不退化
   - 年化收益有提升或不显著变化

## Step 4: 集成与上线

1. 提交前跑完所有现有测试，确保无回归
2. 确认实盘数据源可用（EMQuant / Wind / Tushare 等）
3. 确认特征计算耗时在可接受范围

## 常见陷阱

- 未排除停牌/涨跌停股票
- 不同数据源日期时区/对齐不一致
- 滚动窗口未处理边界期（首日/停牌复牌）
- 回测参数过度拟合历史数据
- 实盘数据获取延迟未处理
