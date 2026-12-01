[← Go back to main page](index.md) 

**Portfolio**

[ Product Analytics + Experimentation ](product-analytics) ·
[ Causal Inference ](causal-inference) ·
[ AI & GenAI ](ai) ·
[ Analytics/Data Engineering ](analytics-engineering) ·
[ Machine Learning ](machine-learning)

# AI

Build AI-powered analytics workflows.

### Featured Projects
## AI Marketing Performance Agent
- Built a marketing performance agent that answers business questions in plain English: **“Why did Meta ROAS decline in October?”, “Where are users dropping off?”, “How should I allocate a $50,000 budget?”**
- Routed each question through **a LangGraph workflow (interpret → validate data → analyse → narrate → propose → audit),** with all calculations done by deterministic SQL/Python tools compiled from **a governed semantic layer (metrics.yml in Postgres + dbt)** rather than by the LLM.
- **Claude only maps the question to a validated intent**, never does the math or writes SQL, and every finding cites its evidence, with unverified causes labelled as hypotheses and limitations stated explicitly.
- Includes **KPI comparison and driver decomposition, funnel analysis, and underperformer ranking,** with budget changes as proposals only — role-checked human approval, guardrails, and an HMAC-signed token to an idempotent mock marketing API — for unattended reliability.
- **Evaluated against planted ground truth on synthetic data:** 210/210 metric calculations matched a pandas oracle, 8/8 root causes recovered, and 12/12 governance and safety checks passed across 281 tests.
<br>
<a href="https://github.com/amytakeuchi/ai-marketing-performance-agent/tree/main">View code on Github</a>
<br>

## AI-Powered Experiment Readout Generator
Built an automation pipeline turning raw A/B test results into stakeholder-ready decision readouts, routing each experiment to the correct significance test by metric type — two-proportion z-test for conversion metrics (click-through, retention, open rate), Welch's t-test for continuous metrics (order value, session duration) — then passing lift, confidence interval, and p-value to Claude to draft a plain-English summary and recommendation (ship / hold / kill). Includes inconclusive cases alongside clear wins to confirm the tool reasons about significance rather than defaulting to "ship it," with graceful degradation (template fallback if the LLM call fails) for unattended reliability.
<br>
<a href="https://github.com/amytakeuchi/experiment-readout-generator">View code on Github</a>
<br>
<p align="center">
<img src="images/ai_continuous.png" width="800" title="LLM-generated Experiment Summary">
 </p>

