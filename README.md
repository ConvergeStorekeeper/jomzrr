> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# Personal Investment Decision Workflow (advisor)

An investment decision process that runs on your own machine — **rules you can explain, conclusions you can act on**: pull public data with akshare → score and screen with deterministic rules → for each of three risk profiles (conservative / balanced / aggressive), spell out exactly what to buy, how much, at what price to buy and sell, and when to rebalance. You import your holdings once, and from then on every day's output is a rebalancing order list going from your current holdings to the target portfolio — no re-entering your capital.

> Important: this project is a **decision-support tool**, not an investment advisor. Every conclusion is generated mechanically by rules and does not constitute investment advice.
> Read [风险与局限](#十风险与局限) first, and only test it with no more than 30% of your total assets.

---

## 1. What problem does it solve

Open-source projects in this space fall into roughly two camps: some only give you data (akshare/tushare), others only give you "AI research reports" (TradingAgents and the like, whose natural-language output can't be checked). This project fills the layer in between:

| What you need | What this project does |
|---|---|
| What to buy | Scores by rules, takes the top N, and lists **code, name, latest price** |
| At what price to buy | Gives a **limit-order price** (a discount to the current price) plus the conditions for walking away |
| How much to buy | Computes **lots** from your capital (convertible bonds from 10 units, ETF/stocks from 100 shares) and the **position weight** |
| When to sell | Every holding gets a **stop-loss price and a take-profit price** |
| Why this one | Every holding gets a **one-line reason** (double-low value / premium rate / dividend yield / momentum) |
| What if I already hold positions | Import a holdings snapshot once; afterwards only the "current holdings → target portfolio" rebalancing list is output, no re-entering anything each time |
| What if nothing qualifies | It states plainly why **"no security meets the criteria"**, leaves the money in cash, and doesn't force a pick |

---

## 2. Installation (Windows, tested)

```powershell
# 1) 需要 Python 3.9+（本项目在 3.11.9 实测）
python -V

# 2) 安装依赖（只有两个）
pip install akshare pandas

# 3) 自检数据源可用性（会打印每个接口 OK/FAIL）
cd D:\deepseekharness\fin_demo
python -m advisor.cli data-check
```

### What the data sources actually did on this machine's network (important)

| Data source | Status | Use |
|---|---|---|
| Sina `stock_zh_a_spot` | ✅ works | A-share real-time quotes, ETF real-time quotes |
| Sina `stock_zh_a_daily` / `fund_etf_hist_sina` | ✅ works | Daily bars for stocks / ETFs (for momentum, moving averages, ATR) |
| Tencent `stock_zh_a_hist_tx` | ✅ works (backup source) | Fallback daily bars |
| Eastmoney `datacenter-web` | ✅ works | Convertible bond issue details, dividends and allotments, fund rankings |
| ChinaBond `bond_zh_us_rate` | ✅ works | Government bond yield curve (cash return benchmark) |
| Legu `stock_index_pe_lg` | ✅ works | CSI 300 valuation percentile (market temperature) |
| Jisilu `bond_cb_jsl` | ✅ works (only 30 rows per call) | Supplementary convertible bond YTM / years remaining |
| Eastmoney `push2*.eastmoney.com` | ❌ blocked by proxy | A-share/ETF real-time quotes, industry sectors, stock overviews |

Every data fetch in the code goes through `fetch_first([...])` with multi-source fallback: if the primary source fails it switches to a backup automatically, and if everything online fails it retreats to the local cache (`data/cache/`).
**If your network can reach Eastmoney push2, you don't need to change any code** — the fallback chain already includes the Eastmoney source and will use it first automatically.

---

## 3. Up and running in three minutes

```powershell
cd D:\deepseekharness\fin_demo

# 保守型，本金 10 万
python -m advisor.cli advise --tier conservative --capital 100000

# 稳健型，并附带规则回测
python -m advisor.cli advise --tier balanced --capital 100000 --with-backtest

# 激进型
python -m advisor.cli advise --tier aggressive --capital 50000

# 只看结果不打印（适合放进定时任务）
python -m advisor.cli advise --tier balanced --capital 100000 --quiet
```

> If you've already imported holdings, the commands above automatically switch to rebalancing mode and `--capital` is ignored; capital = holdings market value + cash.
> To force building a portfolio from scratch, add `--mode build`.

Output lands in `reports/`:

```
reports/YYYY-MM-DD_balanced_决策日报.md       ← 新建仓模式的主报告
reports/YYYY-MM-DD_balanced_调仓日报.md       ← 有持仓时的主报告（当前持仓 + 调仓清单）
reports/YYYY-MM-DD_balanced_调仓指令.csv      ← 买/卖/持有，可直接对照挂单
reports/YYYY-MM-DD_balanced_买入清单.csv      ← 新建仓模式的买入清单
reports/YYYY-MM-DD_balanced_候选池_cb.csv     ← 可转债候选池（含评分）
reports/YYYY-MM-DD_balanced_候选池_etf.csv
reports/YYYY-MM-DD_balanced_候选池_dividend.csv
reports/YYYY-MM-DD_balanced_候选池_growth.csv
```

---

## 3.5. Holdings mode: record it once, then only compute "rebalancing" (new in this release)

Previously you had to re-enter your capital every time, because the tool could only build a portfolio from zero. Now there's a local ledger (SQLite): you record holdings, cash and cost prices once, and from then on each day's analysis is "from current holdings
python -m advisor.cli trade sell --code sh512800 --qty 500  --price 0.95 --fee 5
python -m advisor.cli cash 30000
~~~

买卖会自动更新持仓均价、已实现盈亏和现金。注意：界面上的"保存持仓"是**快照覆盖**，
会清空交易流水；想连续记账就用 trade，不要反复在界面上点保存。

### 4) 为什么这样设计

- **账本是事实，持仓是视图**：positions 不单独存表，永远由 transactions 重放推导，
  所以不会出现"持仓表和交易表对不上"；
- **回测与实盘同源**：调仓用的 plan_rebalance() 是纯函数，输入是目标组合 + 当前持仓 + 现金，
  以后接模拟盘/回测可以直接复用；
- **先卖后买、现金约束**：卖出回款先到账，买入不够就按比例缩量，不会出现"指令总额超过可用资金"。

---

## 四、可视化界面（推荐日常用这个）

不想敲命令行就双击 **`start_ui.bat`**，浏览器会自动打开 `http://127.0.0.1:8765/`；也可以命令行启动：

```powershell
python -m advisor.cli ui --port 8765          # 加 --no-browser 不自动开浏览器
```

界面能力：

| 区域 | 作用 |
|---|---|
| 1 · 风险档位卡片 | 点卡片切换保守/稳健/激进，填本金，点"开始分析" |
| 2 · 我的持仓 | 现金 + 持仓表格，可直接增删改；保存后自动按"调仓"模式分析。右上角可选是否清仓不在候选池的持仓 |
| 运行日志 | 实时显示抓数进度（哪一步慢一目了然） |
| 3 · 当前持仓 | 调仓模式下显示数量、成本、现价、市值、浮盈、权重 |
| 4 · 调仓清单 | 买/卖/持有、当前→目标数量、差额、委托价、金额、理由 |
| 5 · 目标组合 | 调仓后的目标持仓（新建仓模式下就是买入清单） |
| 6 · 资产配置 | 目标权重 vs 实际权重对照 |
| 7 · 执行清单 | 按优先级排好的动作（卖出 / 买入 / 持有 / 现金） |
| 8 · **AI 风险复核** | 一键调用 DeepSeek 对组合挑刺；也可只复制 prompt 贴给任意模型 |
| 9 · 日报与备选池 | 完整 Markdown 日报、各资产类别候选前 10、回测结果 |

技术细节：界面是**单页 HTML + 一个原生 JS 文件 + Python 标准库 HTTP 服务**（不装 Flask/FastAPI），只监听 `127.0.0.1`，
分析任务跑在后台线程，前端轮询进度，所以不会卡住页面。停止：关闭那个命令行窗口，或 Ctrl+C。

### 4.1 配置 DeepSeek（AI 风险复核）

点右上角【设置】，填 **API Key**（`sk-` 开头，在 platform.deepseek.com 申请）、Base URL（默认 `https://api.deepseek.com`）、模型
（`deepseek-chat` 快而便宜 / `deepseek-reasoner` 推理更强但更慢更贵）。

- Key 只保存在本机的 `data/settings.json`，不会上传到任何第三方；也可以用环境变量 `DEEPSEEK_API_KEY` 代替；
- 界面上只显示掩码（如 `sk-abc…cdef（25 位）`），留空保存则不改动已存的 Key；
- 我实测过三条链路：未配置 → 提示"未配置 Key"；Key 错误 → 返回 DeepSeek 的 `HTTP 401 Authentication Fails`；网络不通 → 提示检查 base_url。**接口是通的，只差你的 Key**；
- AI 的定位是**风险挑刺**（强赎、ST、评级下调、行业集中度、组合相关性），明确禁止它给价格预测，结果可选另存为 `reports/<日期>_<档位>_AI风险复核.md`。

> 为什么不让 AI 直接选票：LLM 给不出可复核的仓位与价位，同一天问两次答案可能不同。规则负责"选什么、买多少"，
> AI 负责"这笔交易最可能怎么亏钱"。两者分工，才不会互相污染。

---

## 五、报告怎么读（章节按实际出现自动编号）

调仓模式与新建仓模式的章节号会按实际出现的章节自动排，内容顺序一致：

1. **资产配置（目标 vs 实际）**：ETF / 可转债 / 红利价值股 / 成长股 / 其他个股 / 现金。调仓模式下"实际"来自你当前持仓的市值，不是目标值。
2. **当前持仓**（调仓模式）：代码、名称、数量、成本价、现价、市值、浮盈、浮盈%、权重%。
3. **调仓清单**：动作（买入/卖出/持有）、当前数量、目标数量、差额、委托价、金额、预估费用、理由；下面会列"调仓提示"（现金偏差、无行情按成本价估算等）。
4. **执行清单**：按优先级排序，卖出在前、买入在后，带触发条件。
5. **不同本金的手数对照**（仅新建仓模式）：1000 / 5000 / 1 万 / 5 万 / 10 万 各能买几手。
6. **备选池**：每类资产前 10 名，用于轮动替换。
7. **规则回测**（加 --with-backtest 时）：策略 vs 沪深300。
8. **数据体检**：每个数据源是"在线/缓存/失败"，失败时报告会明确告警。
9. **风险声明**：机械规则、不构成投资建议、未考虑停牌/强赎/违约等。
10. **AI 二次解读 prompt**：一段可直接丢给任意大模型的提示词，让它做风险挑刺（强赎、ST、评级下调、集中度），而不是让它预测价格。

## 六、三档规则到底差在哪

| 维度 | 保守型 | 稳健型 | 激进型 |
|---|---|---|---|
| 目标收益 / 回撤容忍 | 3~6% / ≤8% | 6~10% / ≤15% | 12%+ / ≤30% |
| 资产配置 | 债 50% + ETF 20% + 红利 10% + 现金 20% | ETF 35% + 债 30% + 红利 20% + 成长 5% + 现金 10% | ETF 40% + 成长 25% + 债 20% + 现金 10% |
| 可转债准入 | ≤118 元，溢价 ≤35%，评级 ≥AA- | ≤130 元，溢价 ≤50%，评级 ≥A+ | ≤145 元，溢价 ≤60%，评级 ≥A |
| ETF 准入 | 只允许低风险标签（债券/红利/沪深300/标普） | + 中风险（银行/医药/消费/黄金） | + 高风险（纳指/券商/半导体/军工/新能源） |
| ETF 动量窗口 | 20 日（持 4 只） | 60 日（持 3 只） | 60 日（持 3 只），且要求动量为正 |
| 止损 | ETF 8% / 债 8% / 红利 12% | 12% / 12% / 15% | 15% / 15% / 20% |
| 止盈（减半仓） | 25% / 20% / 30% | 35% / 30% / 40% | 10% / 15% / 20% |
| 调仓节奏 | 每月首个交易日 | 每月首个交易日 | 每两周首个交易日 |

### 打分公式（全部可核对）

**可转债**（满分 100）
```
双低值 = 现价 + 转股溢价率(%)
score = 45×(双低越低越好) + 20×(价格越低越好) + 20×(溢价越低越好) + 15×评级
硬过滤：剔除正股含 ST、剔除低于流动性阈值、剔除评级不达标
止损 = 买入价×(1-止损比例)；止盈 = min(买入价×1.3, 强赎触发价)
```

**ETF**
```
score = 45×动量 + 15×短动量 + 20×(站上20/60日线) + 10×低波动 + 10×(距60日高点近)
保守档额外规则：先配 1 只债券 ETF 作底仓，再用红利/宽基补齐
（避免纯动量排序把货币/短融类"低波动陷阱"排到第一位）
```

**红利价值股**（候选为银行/能源/公用/建材/消费等大票）
```
score = 40×股息率 + 20×低PB + 20×趋势 + 20×(距高点回撤小)
硬过滤：必须站上 20 日线，剔除 60 日跌幅超 45% 的
```

**成长/主题股**（激进档）
```
score = 35×60日动量 + 20×20日动量 + 25×趋势 + 20×波动率
硬过滤：站上 20 日线，或 60 日动量 > 5%
```

**市场温度**：沪深300 滚动 PE 的历史分位。<30% 偏冷（把现金挪 5% 到权益），>70% 偏热（把 5% 权益挪回现金）。

---

## 七、资金分配算法（为什么不会超配）

1. 按档位目标权重 × 本金，算出每类资产的**预算**；
2. 每类内部等权分配给入选标的，按最小交易单位向下取整；
3. 剩余零钱在"类别预算上限（目标×1.15）"内按比例补手；
4. 若某类标的不足导致没配够，才动用现金底线（3%）继续补其他类别；
5. 若某个标的占比较高（如保守档可转债只选到 4 只），单只允许超过常规上限，但**不超过该类别在组合中的目标权重**。

任何类别最终都不会超过目标权重的 115%，现金至少保留 3%。

---

## 八、参数调优：先回测，再改配置

```powershell
# 主回测 + 参数稳健性扫描（20/60/120/180 日窗口 × 持 1/2/3/5 只）
python -m advisor.cli backtest --tier balanced --start 2016-01-01

# 只跑扫描
python -m advisor.cli sweep --tier balanced
```

### 本机实测结果（ETF 池，2016-01 ~ 2026-09，按月调仓，单边成本 5bp）

各档位**当前默认参数**下的表现：

| 档位 | ETF 池 | 动量窗口 / 持仓数 | 年化收益 | 年化波动 | 夏普 | 最大回撤 |
|---|---|---|---|---|---|---|
| 保守型 | 7 只（低风险） | 20 日 / 4 只 | 3.6% | 10.9% | 0.18 | **-23.0%** |
| 稳健型 | 15 只（低+中风险） | 60 日 / 3 只 | 7.0% | 20.4% | 0.26 | -41.3% |
| 激进型 | 26 只（全风险） | 60 日 / 3 只 | — | — | 扫描最优 0.46 | -42.9% |
| 基准 | — | 沪深300 买入持有 | 2.1% | 18.9% | 0.02 | -45.6% |

保守档参数扫描（同一批 7 只 ETF）：

| 动量窗口 | 持仓数 | 年化收益 | 年化波动 | 夏普 | 最大回撤 |
|---|---|---|---|---|---|
| **20** | **5** | 4.2% | 9.8% | **0.25** | **-17.6%** |
| 120 | 5 | 3.0% | 9.7% | 0.13 | -19.8% |
| 60 | 5 | 2.9% | 9.8% | 0.12 | -22.5% |
| 180 | 5 | 2.7% | 9.8% | 0.10 | -19.8% |

诚实的结论：
- **动量轮动在 A 股 ETF 上确实有效**：稳健档年化 7.0% vs 沪深300 的 2.1%，且回撤更小；保守档回撤只有沪深300 的一半。
- **但夏普都不高（0.1~0.46）**，属于"承受高波动换来的一点超额"，不是稳赚。激进档最优组合（60日/持2）年化 12.5%，代价是 -43% 回撤。
- **参数敏感是真实风险**：同一批 ETF，20/60/180 日窗口都还能用，120 日窗口在稳健档明显失效。这说明单一参数的最优值里有运气成分，**不要因为某一组数字好看就上实盘**。
- 默认参数是按上面扫描结果取的"各档位风格上稳健的一组"，不是全局最优（全局最优是过拟合）。你自己可以改。

改参数只需编辑 `advisor/config.py` 里的 `RISK_PROFILES`（每档的权重、上限、过滤阈值、止损止盈都在那一个字典里）。

---

## 九、每日工作流（怎么用才不出事）

**第一次（只做一次）**：把券商持仓导进来，设置可用现金。

~~~powershell
python -m advisor.cli holdings import --file holdings.csv --cash 50000
~~~

之后不要再重填持仓，除非你真的买卖了。

**每天 5 分钟（收盘后）** —— 两种方式任选：

~~~powershell
# 方式 A：打开界面（推荐）
双击 start_ui.bat   →   确认"我的持仓"   →   点"开始分析"
# 方式 B：命令行（有持仓时自动调仓）
python -m advisor.cli advise --tier balanced --quiet
~~~

打开 reports/YYYY-MM-DD_balanced_调仓日报.md（没持仓时是 决策日报.md），只做三件事：
1. 看"数据体检"有没有失败 —— 有失败就**当天不操作**，先 pip install -U akshare 或检查网络；
2. 按"调仓清单"先卖后买，价格不满足就放弃，不追；
3. 成交后把交易记进账本（trade buy / trade sell），或在界面里改持仓。

**每周**：看一次"备选池"，若持仓跌出前 10 名且触发止损，用备选池第一替补。

**每月首个交易日**：按最新"调仓清单"执行一次，其余时间不动。

### 定时任务（可选）

仓库里附了 `run_daily.ps1`：

```powershell
# 手动跑一次
powershell -ExecutionPolicy Bypass -File .\run_daily.ps1 -Tier balanced -Capital 100000

# 注册为每天 16:30 的计划任务（当日收盘后）
powershell -ExecutionPolicy Bypass -File .\run_daily.ps1 -Tier balanced -Capital 100000 -RegisterTask
```

---

## 十、风险与局限（务必读完）

1. **规则不是预测**。所有价位由当前价格机械推算，没有考虑突发消息、停牌、强赎公告、评级下调、违约、流动性枯竭。
2. **可转债不是无风险**。低价转债可能是正股 ST、评级 C 的"垃圾债"，本项目虽然过滤了 ST，但**不会预判违约**。买入前请自行查强赎与回售条款。
3. **数据可能出错**。所有数据来自第三方公开网页，字段解读可能随网站改版而失效；报告里的"数据体检"就是用来暴露这个问题的。
4. **回测不等于未来**。回测用等权、忽略冲击成本与停牌，实盘滑点更大。
5. **不要满仓单一类别**。本项目不会主动限制行业集中度，报告里的"集中度"要靠你自己看（银行 ETF + 交通银行 + 兴业银行 是同一风险源）。
6. **不做自动下单**。没有任何券商接口，全部需要你手动确认后下单——这是刻意的设计。
7. **不提供税务、合规、适当性建议**。

---

## 十一、目录结构

~~~text
fin_demo/
├── advisor/
│   ├── domain/          领域层：持仓/交易/调仓指令（不依赖网络和数据库）
│   │   ├── models.py    Position / Trade / OrderIntent / RebalancePlan
│   │   └── ledger.py    移动加权成本、盈亏计算
│   ├── store.py         SQLite 账本：transactions / runs / snapshots
│   ├── holdings.py      持仓导入（CSV/JSON）、展示、汇总
│   ├── quotes.py        行情映射：持仓代码 → 最新价
│   ├── rebalance.py     调仓计划：目标 - 当前，先卖后买、现金约束
│   ├── cli.py           命令行（advise / holdings / trade / backtest / ui）
│   ├── server.py        可视化后端（标准库 HTTP + DeepSeek）
│   ├── config.py        风险档位、ETF池、候选股池
│   ├── core.py          缓存、重试、多源降级
│   ├── datasource.py    akshare 取数
│   ├── screener.py      打分与过滤
│   ├── portfolio.py     目标组合构造
│   ├── backtest.py      回测
│   └── report.py        Markdown/CSV 报告
├── web/
│   ├── index.html       界面
│   └── holdings.js      持仓编辑器 + 调仓结果渲染
├── tests/               unittest（账本/调仓/导入）
├── data/
│   ├── advisor.db       SQLite 账本（删掉=清空）
│   ├── cache/           行情缓存
│   └── settings.json    DeepSeek Key 等
├── reports/             报告与 CSV
├── holdings.example.csv 持仓导入模板
├── start_ui.bat
├── run_daily.ps1
└── README.md
~~~

## 十二、常见问题

**Q：报错 `ProxyError ... eastmoney.com`？**
A：这是东财 push2 域名被网络/代理拦截，属于预期情况。代码已自动降级到新浪/腾讯，不影响使用。若所有源都失败，先跑 `python -m advisor.cli data-check` 定位。

**Q：界面打不开 / 端口被占用？**
A：换端口 `python -m advisor.cli ui --port 8899`；界面只监听本机 127.0.0.1，其他设备访问不到是正常的（也不建议暴露到局域网）。

**Q：AI 复核报 `HTTP 401`？**
A：Key 不对或已失效，去 platform.deepseek.com 重新生成。报 `HTTP 402` 是余额不足；报连接错误就检查 Base URL 与代理。

**Q：某类资产实际权重远低于目标？**
A：看报告第一部分下面的"今日无标的/标的不足的原因"。规则筛不出标的是常态（尤其成长股在市场下跌时），此时钱留在现金里，这是纪律。

**Q：持仓在哪里改？**
A：界面第二个卡片"我的持仓"直接增删改，点"保存持仓"；或命令行 holdings import / holdings add / trade buy / trade sell。数据在 data/advisor.db，删掉它等于清空账本。

**Q：为什么调仓清单要卖出我持有的票？**
A：两条原因：一是不在本期候选池（规则不再推荐），二是超配（目标数量小于当前）。不想自动清仓就加 --keep-unknown；想先看看目标组合、不急着卖，用 --mode build 对照。

**Q：保存持仓会覆盖什么？**
A：覆盖的是"持仓快照"：先清空 transactions 再按表格写入 opening 记录。现金只有填写后才更新。想保留连续交易流水，用 trade buy / trade sell 记账，不要反复点保存。

**Q：我填了 --capital，为什么调仓模式没用？**
A：调仓模式的本金 = 持仓市值 + 现金，不再用 --capital 当本金；--capital 只在 --mode build 或没有持仓时生效。

**Q：想加自己的股票池？**
A：改 `advisor/config.py` 的 `DIVIDEND_CANDIDATES` / `GROWTH_CANDIDATES`，或直接给 `ETF_UNIVERSE` 加 ETF（格式 `sh510300: {name, tag, risk}`）。

**Q：想每天自动留档？**
A：`run_daily.ps1 -RegisterTask`，报告按日期命名不会被覆盖；也可以在界面里点"历史报告"翻看与下载。


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
