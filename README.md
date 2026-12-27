<img src="assets/profile-header.svg" width="100%" alt="Charan Neelam, AI/ML engineer working on retrieval, LangGraph agents and LLM evaluation in Python.">

<p align="center"><a href="https://charanneelam123-dot.github.io/"><img src="assets/portfolio.svg" width="32%" alt="Portfolio"></a> <a href="https://www.linkedin.com/in/charanneelam/"><img src="assets/linkedin.svg" width="32%" alt="LinkedIn"></a> <a href="https://charanneelam123-dot.github.io/RepoPilot/#results"><img src="assets/results.svg" width="32%" alt="Benchmark"></a></p>

I build search services in Python and agents that use tools. My favorite part of a project is designing the test that catches a convincing but wrong answer.

M.S. in Computer Science, University of South Dakota · Open to US roles

<h2 align="center">Featured projects</h2>

<p align="center"><a href="https://github.com/charanneelam123-dot/RepoPilot"><img width="49%" src="assets/card-0.svg" alt="RepoPilot · 101 of 105 repairs verified"></a> <a href="https://github.com/charanneelam123-dot/filing-graph"><img width="49%" src="assets/card-1.svg" alt="Filing Graph · 300 questions on SEC filings"></a></p>
<p align="center"><a href="https://github.com/charanneelam123-dot/agentlab"><img width="49%" src="assets/card-2.svg" alt="AgentLab · Rank and test Python patches"></a> <a href="https://github.com/charanneelam123-dot/genai-eval-lab"><img width="49%" src="assets/card-3.svg" alt="GenAI Eval Lab · Search 50,000 arXiv abstracts"></a></p>
<p align="center"><a href="https://github.com/charanneelam123-dot/enterprise-agentic-platform"><img width="49%" src="assets/card-4.svg" alt="Agentic Platform · Review a workflow before it acts"></a> <a href="https://github.com/charanneelam123-dot/financial-document-intelligence"><img width="49%" src="assets/card-5.svg" alt="Financial Document AI · Trace answers to source filings"></a></p>

<h2 align="center">RepoPilot · Can an agent fix a real bug?</h2>

[![101 of 105 verified repairs across 12 projects. Two import recoveries and two already passing originals received no credit.](assets/replay.svg)](https://charanneelam123-dot.github.io/RepoPilot/#results)

[RepoPilot](https://github.com/charanneelam123-dot/RepoPilot) finds the relevant files and writes a patch. I count a repair only when the same tests fail on the original code and pass on both the agent’s patch and the maintainer’s fix.

The first three rounds verified 80 fixes. After model retries and manual work on the test environments, the [full replay](https://github.com/charanneelam123-dot/RepoPilot/actions/runs/51064166750) reached **96.2%**. Four cases stayed in the total. Two already passed, and two failed before the tests could run.

<p align="center"><a href="https://charanneelam123-dot.github.io/RepoPilot/walkthrough.mp4">Watch the walkthrough</a> · <a href="https://github.com/charanneelam123-dot/RepoPilot/blob/main/CASE_STUDY.md">Inspect one fix</a> · <a href="https://github.com/charanneelam123-dot/RepoPilot/blob/main/BENCHMARK.md">Read the report</a> · <a href="https://charanneelam123-dot.github.io/RepoPilot/desk.html#results">Compare the earlier models</a></p>

<h2 align="center">Tools I use</h2>

<img width="100%" src="assets/tools.svg" alt="Python, FastAPI, LangGraph, MCP, Vertex AI, Docker, Kubernetes, Kafka, PySpark, pytest and MLflow">

<details>
<summary><strong>Three experiments and what I learned</strong></summary>

| Question | What I found |
| --- | --- |
| [How well does keyword search work?](https://github.com/charanneelam123-dot/genai-eval-lab/blob/main/arxiv-retrieval/REPORT.md) | Across 50,000 arXiv abstracts, BM25 put the source paper in the top 10 for **240 of 256** title queries. On my laptop, p95 latency was 6.32 ms. |
| [Does a longer prompt improve citations?](https://github.com/charanneelam123-dot/llm-evaluation-mlops/tree/main/docs/real-model-evaluation) | Both prompts answered 35 of 40 synthetic questions correctly. Requiring a correct citation exposed the difference. The shorter prompt passed **17** cases and the longer one passed **10**. |
| [Can a small model choose a better patch than it writes?](https://github.com/charanneelam123-dot/agentlab) | On 10 Python tasks, Llama 3.2 fixed **0** from scratch, **6** by ranking edits and **8** with search. [Try AgentLab](https://charanneelam123-dot.github.io/agentlab/) or [read the failure notes](https://github.com/charanneelam123-dot/agentlab/blob/main/FIELD_NOTES.md). |

</details>

<details>
<summary><strong>More project screenshots and case studies</strong></summary>

<
</details>

<p align="center"><a href="https://github.com/charanneelam123-dot?tab=repositories">Browse all repositories ↗</a></p>
