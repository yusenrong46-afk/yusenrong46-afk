# Yusen (Thomas) Rong

I build tools for checking decisions against evidence, from the bylaw behind a zoning rule to the error in a grocery forecast.

I’m a UBC Master of Data Science graduate interested in applied AI and solutions engineering roles in Canada. I work in English and Mandarin.

[Try the price dashboard](https://grocery-price-monitor-vqbtajh47a-nn.a.run.app/) · [Read a sample briefing](https://yusenrong46-afk.github.io/newsletter-agent/briefing.html) · [LinkedIn](https://www.linkedin.com/in/yusen-rong-6b434a234/) · [Email](mailto:yusenrong46@gmail.com)

## Selected work

### [Zoning rule verification](https://github.com/yusenrong46-afk/burnaby-verification-dashboard)

I led rule verification for a four-person UBC capstone with Green Metrics Technology. I defined verification criteria with the client and built Python checks for rules extracted from bylaw PDFs.

On the [Burnaby benchmark](https://github.com/yusenrong46-afk/burnaby-verification-dashboard/blob/5f1d08add3eef9c5074cb849b75cd9f6bb42b24d/outputs/m7_measure/m7_gemini31_final_20260616/burnaby_r1/benchmark_report.md#L18-L36), the team’s pipeline verified 87 of 144 candidates. The remaining 57 went to review, including [a rule that missed an end-unit setback exception](https://github.com/yusenrong46-afk/burnaby-verification-dashboard/blob/5f1d08add3eef9c5074cb849b75cd9f6bb42b24d/outputs/m7_runs/burnaby_r1/google_gemini_3_1_flash_lite/review_router.json#L6-L38).

[Streamlit review console code](https://github.com/yusenrong46-afk/burnaby-verification-dashboard/tree/main/dashboard) · [Follow-on work](https://github.com/yusenrong46-afk/F1_intelligence_command)

### [Canadian Grocery Price Monitor](https://grocery-price-monitor-vqbtajh47a-nn.a.run.app/)

The React dashboard tracks 12 food categories using Statistics Canada data. I built the API with FastAPI and used dbt and DuckDB to compare forecasts with a no-change baseline.

In the [November 2026 backtest](https://grocery-price-monitor-vqbtajh47a-nn.a.run.app/#/more-detail/model-quality), mean absolute error was 12.7% lower than the no-change baseline across 1,128 next-month forecasts. The dashboard is public and the source is private.

### [FireLens V3](https://github.com/yusenrong46-afk/Firelens_V3)

My LangGraph agent uses eight tools to explore B.C. wildfire records. Python calculates distances and checks values against retrieved records. The demo uses invented fires.

I wrote 18 held-out scenarios with invented fires and ran each three times. In the [final runs](https://github.com/yusenrong46-afk/Firelens_V3/blob/e0e3fa86c16d16737ee662ad102e1b2f6761997b/evals/results.json#L1246-L1300), the routed agent and a cheaper model each passed 52 of 54 attempts. Both routed misses omitted the same fire near Williams Lake.

### [Newsletter Agent](https://github.com/yusenrong46-afk/newsletter-agent)

A local MCP server gives the agent read-only Gmail access. I combined keyword and vector search so readers can find a briefing item and open its source.

On [invented email tests](https://github.com/yusenrong46-afk/newsletter-agent/blob/22e44e6cb94375124a60e37c87dd893ba2949ba9/evals/results/gpt-6-luna-2026-11-20-5runs.json#L981-L1006), a separate model pass caught all 12 planted errors and kept all 22 correct bullets. [View the sample inbox report](https://yusenrong46-afk.github.io/newsletter-agent/).

## How I work

I set requirements and make design decisions. I use Claude Code, Codex and Cursor to help write code, then review and test the changes.

**Other projects** · [Canada Investor Dashboard](https://github.com/yusenrong46-afk/Canada_Investor_Dashboard) · [JournalPulse](https://github.com/yusenrong46-afk/JournalPulse)

**Education** · Master of Data Science, UBC Okanagan · BS in Computational Neuroscience, University of Southern California
