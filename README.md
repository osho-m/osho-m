# Osho Muralidaran

GenAI / LLM Engineer in Chennai, India. I build production LLM systems: the gateways they run behind, the evaluation that keeps them honest, and the retrieval and agents on top.

Previously ML Engineer, then AI Engineer, at Tech Mahindra (Nov 2023 to Sep 2026). Since Sep 2026 I've been working independently on open-source LLM projects. Open to GenAI, Agentic AI, RAG and Forward Deployed Engineer roles.

[Portfolio](https://osho-m.vercel.app) · [Resume](https://osho-m.vercel.app/Osho_Muralidaran_GenAI_Engineer.pdf) · [Email](mailto:oshomuralidaran@gmail.com) · [LinkedIn](https://www.linkedin.com/in/osho-m/)

<img src="https://raw.githubusercontent.com/osho-m/self-healing-llm-gateway/main/docs/images/failover-demo.gif" width="420" alt="Gateway demo showing a failed primary request served by the fallback model">

## Selected work

The first three run live, have CI on every change, and document their own limits.

| Project | What it does |
|---|---|
| **[Self-Healing LLM Gateway](https://github.com/osho-m/self-healing-llm-gateway)**<br>[live demo](https://huggingface.co/spaces/oshom/self-healing-llm-gateway) | Per-team rate limits and dollar budgets in Redis, retries, circuit breakers and failover across three open-source models. 2.5 to 4.7 ms p99 overhead, 120 tests |
| **[eval-miner](https://github.com/osho-m/eval-miner)**<br>[live demo](https://huggingface.co/spaces/oshom/eval-miner) | Turns production LLM logs into a labeled, versioned eval dataset; confidence-routed auto-labels, human review queue, regression gate. 336 test cases from 14 simulated nights, 85 tests |
| **[FinSight AI](https://github.com/osho-m/finsight-ai)**<br>[live demo](https://huggingface.co/spaces/oshom/finsight-ai) | Point-in-time BUY / HOLD / SELL calls from SEC filings, prices, news and cited 10-K passages. 14-year backtest that reports no edge, calibrated confidence |
| **[snapout](https://github.com/osho-m/snapout)**<br>[demo](https://github.com/osho-m/snapout#try-the-demo) | One Markdown skill that stops a coding agent from retrying the same fix, for Claude Code, Codex and Antigravity. MIT |
| **[AI Knowledge Inbox](https://github.com/osho-m/ai-knowledge-inbox)** | Small, production-shaped RAG app: save notes or pages, ask questions, see the retrieved sources. TypeScript, Node |

## Open source

Thirteen pull requests merged in six other people's projects. More detail on each one: [merged pull requests](docs/open-source-contributions.md).

| Project | What I changed | Pull requests |
|---|---|---|
| **[Argus](https://github.com/gy15901580825/Argus)** | Two red-team probes for AI agents: a link that shows one address and opens another, and a chat that repeats the previous user's session. | [#494](https://github.com/gy15901580825/Argus/pull/494), [#498](https://github.com/gy15901580825/Argus/pull/498) |
| **[ai-microcore](https://github.com/Nayjest/ai-microcore)** | LLM library: after a JSON-parse retry, a bad reply stayed in the file cache. | [#230](https://github.com/Nayjest/ai-microcore/pull/230) |
| **[filesonar](https://github.com/yacbln/filesonar)** | Local file search with an MCP server: e-mail indexing, a read budget for large mailboxes, config tests. | [#26](https://github.com/yacbln/filesonar/pull/26), [#31](https://github.com/yacbln/filesonar/pull/31), [#33](https://github.com/yacbln/filesonar/pull/33), [#34](https://github.com/yacbln/filesonar/pull/34) |
| **[loophalt](https://github.com/loophalt/loophalt)** | Security scanner: refuse a flag combination that silently wrote an incomplete baseline. | [#520](https://github.com/loophalt/loophalt/pull/520) |
| **[dbt-plan](https://github.com/PresentJay/dbt-plan)** | Tests that run the documented sample commands. | [#385](https://github.com/PresentJay/dbt-plan/pull/385) |
| **[career-ops](https://github.com/career-ops-hq/career-ops)** | AI job-search tool: job posts keep their other locations and work model, an interview row with an escaped pipe is no longer lost, and header lines no longer count toward the word minimum for a job description. | [#10094](https://github.com/career-ops-hq/career-ops/pull/10094), [#10095](https://github.com/career-ops-hq/career-ops/pull/10095), [#10125](https://github.com/career-ops-hq/career-ops/pull/10125), [#10306](https://github.com/career-ops-hq/career-ops/pull/10306) |

## At work

- Multi-agent RAG platform (LangGraph, Claude) over 50K+ documents: escalations down 38%, resolution time from 14 to 4 minutes
- LLM-as-judge evaluation pipeline with 120 golden tests: answer relevance from 0.71 to 0.89
- LoRA fine-tuned 7B intent classifier: F1 from 0.74 to 0.88
- Python MCP servers for Jira, Confluence and Figma

## Stack

Python, FastAPI, LangChain, LangGraph, MCP, Claude API, OpenAI API, RAG, PyTorch, scikit-learn, Hugging Face, Redis, PostgreSQL, Docker, GitHub Actions, Prometheus, AWS, Azure

Microsoft Certified: Azure AI Engineer Associate. AWS Certified Cloud Practitioner. GitHub Copilot. IBM Data Science.

## Contact

[Portfolio](https://osho-m.vercel.app) · [LinkedIn](https://www.linkedin.com/in/osho-m/) · [Hugging Face](https://huggingface.co/oshom) · [Kaggle](https://www.kaggle.com/oshomuralidaran) · oshomuralidaran@gmail.com
