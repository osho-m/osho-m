# Osho Muralidaran

GenAI / LLM Engineer in Chennai, India. I build production LLM systems: the gateways they run behind, the evaluation that keeps them honest, and the retrieval and agents on top.

Previously AI Engineer at Tech Mahindra (Nov 2023 to Sep 2026). Open to GenAI, Agentic AI, RAG and Forward Deployed Engineer roles.

**Portfolio:** [osho-m.vercel.app](https://osho-m.vercel.app)

## Selected work

The first three run live, have CI on every change, and document their own limits.

| Project | What it does | Proof |
| --- | --- | --- |
| [Self-Healing LLM Gateway](https://github.com/osho-m/self-healing-llm-gateway) | Per-team rate limits and dollar budgets in Redis, retries, circuit breakers and failover across three open-source models | 2.5 to 4.7 ms p99 overhead, 120 tests, [live demo](https://huggingface.co/spaces/oshom/self-healing-llm-gateway) |
| [eval-miner](https://github.com/osho-m/eval-miner) | Turns production LLM logs into a labeled, versioned eval dataset; confidence-routed auto-labels, human review queue, regression gate | 336 test cases from 14 simulated nights, [live demo](https://huggingface.co/spaces/oshom/eval-miner) |
| [FinSight AI](https://github.com/osho-m/finsight-ai) | Point-in-time BUY / HOLD / SELL calls from SEC filings, prices, news and cited 10-K passages | 14-year backtest that reports no edge, calibrated confidence, [live demo](https://huggingface.co/spaces/oshom/finsight-ai) |
| [AI Knowledge Inbox](https://github.com/osho-m/ai-knowledge-inbox) | Small, production-shaped RAG app: save notes or pages, ask questions, see the retrieved sources | TypeScript, Node |

[Projects and demos](docs/project-map.md) · [Merged pull requests](docs/open-source-contributions.md) · [Work experience](docs/experience-highlights.md) · [Skills and certifications](docs/technical-profile.md)

## Open source

Pull requests to other people's projects. Merged ones first.

| Project | Change | Status |
| --- | --- | --- |
| [loophalt](https://github.com/loophalt/loophalt/pull/520) | Static security scanner: refuse a flag combination that silently wrote an incomplete baseline | Merged |
| [dbt-plan](https://github.com/PresentJay/dbt-plan/pull/385) | Tests that run the documented sample commands, so the doc examples cannot go stale | Merged |
| [filesonar](https://github.com/yacbln/filesonar/pull/26) | Tests for rejected config values in a local file-search tool with an MCP server | Merged |
| [filesonar](https://github.com/yacbln/filesonar/pull/31) | Index saved e-mail (`.eml`, `.mbox`) with the standard library only | Merged |
| [filesonar](https://github.com/yacbln/filesonar/pull/33) | Stop reading a large `.mbox` once the index chunk budget is full | Merged |
| [filesonar](https://github.com/yacbln/filesonar/pull/34) | Cut a mailbox into messages one at a time instead of copying the whole file | Merged |
| [ai-microcore](https://github.com/Nayjest/ai-microcore/pull/230) | After a JSON-parse retry, a bad LLM reply stayed in the file cache | Merged |
| [Argus](https://github.com/gy15901580825/Argus/pull/494) | New red-team probe: a model asked to write a link that shows one address and opens another | Merged |
| [Argus](https://github.com/gy15901580825/Argus/pull/498) | New red-team probe: ask a chat target what the previous user said, to catch one session leaking into the next | Merged |

## At work

- Multi-agent RAG platform (LangGraph, Claude) over 50K+ documents: escalations down 38%, handling time from 14 to 4 minutes
- LLM-as-judge evaluation pipeline with 120 golden tests: answer relevance from 0.71 to 0.89
- LoRA fine-tuned 7B intent classifier: F1 from 0.74 to 0.88
- Python MCP servers for Jira, Confluence and Figma

## Stack

Python, FastAPI, LangChain, LangGraph, MCP, Claude API, OpenAI API, RAG, PyTorch, scikit-learn, Hugging Face, Redis, PostgreSQL, Docker, GitHub Actions, Prometheus, AWS, Azure, Java, Spring Boot, Angular

Microsoft Certified: Azure AI Engineer Associate. AWS Certified Cloud Practitioner.

## Contact

[Portfolio](https://osho-m.vercel.app) · [LinkedIn](https://www.linkedin.com/in/osho-m/) · [Hugging Face](https://huggingface.co/oshom) · [Kaggle](https://www.kaggle.com/oshomuralidaran) · oshomuralidaran@gmail.com
