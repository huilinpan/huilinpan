# 潘慧林 · Huilin Pan

上海理工大学 · 人工智能本科 · 2027 届　｜　后端开发 / AI 应用开发 · 上海优先

我用 Python 做了两个 Agent。一个要证明改过的代码跑得更快，另一个要解释一笔付款为什么应该被拦截。

## [EvoLab](https://github.com/huilinpan/evolab#readme) · Python 代码优化与评测

**[播放版本树回放 ↗](https://huilinpan.github.io/evolab/)**　·　[架构与实现](https://github.com/huilinpan/evolab#工程实现)　·　[搜索源码](https://github.com/huilinpan/evolab/blob/main/src/evolab/agent/search.py)

[![EvoLab 从版本树搜索进入 AST 检查和 Docker 隔离验证，再配对复测。点击打开交互回放。](https://raw.githubusercontent.com/huilinpan/evolab/main/docs/overview.png)](https://huilinpan.github.io/evolab/)

在文档词频案例中，Agent 回到早期版本，改为只对目标词去重。**6.67×** 是该版本相对原始基线在 4 组负载上的几何平均加速比。演示可逐步复查 21 条开发集轨迹。

## [SpendGuard](https://github.com/huilinpan/spendguard#readme) · 采购付款审核与合同取证

**[打开 SpendGuard 首页 ↗](https://spendguard-115w.onrender.com/)**　·　[五单审核](https://spendguard-115w.onrender.com/ingest?book=empty)　·　[合同调查](https://spendguard-115w.onrender.com/contract-demo?case=P4-06&view=replay)　·　[架构与实现](https://github.com/huilinpan/spendguard#架构与职责)

[![SpendGuard 关联五单并结合付款历史计算可用额度。点击打开演示首页。](https://raw.githubusercontent.com/huilinpan/spendguard/main/docs/overview.png)](https://spendguard-115w.onrender.com/)

用 15 条规则核对金额、数量和履约条件，按需回查合同条款。[离线取证实验](https://github.com/huilinpan/spendguard/blob/main/docs/取证策略对照.md)中，BM25 和 BGE 各答对 20/24 题，但在 6 道缺证题上分别误引 **0 次和 3 次**。

---

其他项目　[ContractGuard · 合同条款检索](https://github.com/huilinpan/contractguard)　·　[ClaimFlow · 企业费用报销审批](https://github.com/huilinpan/claimflow)
