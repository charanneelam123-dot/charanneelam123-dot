<img width="100%" src="assets/night-train.svg" alt="A night train crossing a river beneath a moonlit skyline">

<img width="100%" src="assets/signature.svg" alt="Charan Neelam · AI/ML Engineer at Capital One · AI Agents, RAG and LLM Evaluation">

<img width="100%" src="assets/typing.svg" alt="Building agents that test their own fixes.">

<p align="center"><a href="https://charanneelam123-dot.github.io/"><img width="123" alt="Portfolio" src="assets/site.svg"></a> <a href="https://www.linkedin.com/in/charanneelam/"><img width="123" alt="LinkedIn" src="assets/social.svg"></a> <a href="https://charanneelam123-dot.github.io/RepoPilot/#results"><img width="123" alt="Benchmark" src="assets/study.svg"></a></p>

<img src="assets/divider.svg" width="100%" alt="">

<h2 align="center">About Me</h2>

<table><tr><td width="58%" valign="middle">

- I’m an **AI/ML engineer at Capital One** building search services and agents in Python.
- My current project is **[RepoPilot](https://github.com/charanneelam123-dot/RepoPilot)**. It finds faulty code and tests its own patches in Docker.
- I also study how retrieval systems handle questions that span multiple documents.
- I earned my **M.S. in Computer Science** at the University of South Dakota.
- Open to AI engineering roles across the US.

</td><td width="42%" align="center" valign="middle">
<a href="https://charanneelam123-dot.github.io/RepoPilot/"><img width="100%" src="assets/workshop.webp" alt="RepoPilot workshop"></a><br>
<a href="https://charanneelam123-dot.github.io/RepoPilot/">Try RepoPilot</a> · <a href="https://charanneelam123-dot.github.io/RepoPilot/walkthrough.mp4">Watch the demo</a>
</td></tr></table>

<img src="assets/divider.svg" width="100%" alt="">

<h2 align="center">Benchmark Results</h2>

| Experiment | What I measured |
| --- | --- |
| [RepoPilot](https://github.com/charanneelam123-dot/RepoPilot/blob/main/BENCHMARK.md) | **101 of 105** Python bugs passed strict verification across 12 projects after model retries and manual test environment fixes. [Inspect one repair](https://github.com/charanneelam123-dot/RepoPilot/blob/main/CASE_STUDY.md). |
| [Filing Graph](https://github.com/charanneelam123-dot/filing-graph/blob/main/REPORT.md) | On shared-risk questions, **100 of 100** graph answers had correct citations and answers versus **68** for vector search. The shared vocabulary favored the graph. |
| [Retrieval benchmark](https://github.com/charanneelam123-dot/genai-eval-lab/blob/main/arxiv-retrieval/REPORT.md) | BM25 ranked the right paper in the top ten for **240 of 256** title queries on 50,000 abstracts. |

<img src="assets/divider.svg" width="100%" alt="">

<h2 align="center">Engineering Notes</h2>

**[Why four green results stayed out of my repair score](https://github.com/charanneelam123-dot/RepoPilot/blob/main/EVIDENCE.md)**<br>
Two original versions already passed. Two more failed before pytest could collect a test. [Check all 105 records locally](https://github.com/charanneelam123-dot/RepoPilot#check-the-results-without-docker).

**[Why I scored citations separately from answers](https://github.com/charanneelam123-dot/filing-graph/blob/main/CITATIONS.md)**<br>
Vector retrieval picked the correct companies 80 times. Only 68 answers included the evidence I needed.

<img src="assets/divider.svg" width="100%" alt="">

<h2 align="center">Featured Projects</h2>

| Project | What you can try | Stack |
| --- | --- | --- |
| **[RepoPilot](https://github.com/charanneelam123-dot/RepoPilot)** | Follow a failing test through to a verified patch. | <img height="23" alt="py,docker,githubactions" src="https://skillicons.dev/icons?i=py,docker,githubactions"> |
| **[Filing Graph](https://github.com/charanneelam123-dot/filing-graph)** | Compare graph and vector retrieval across 200 SEC filings. | <img height="23" alt="py" src="https://skillicons.dev/icons?i=py"> |
| **[AgentLab](https://github.com/charanneelam123-dot/agentlab)** | See a small language model choose between competing edits. | <img height="23" alt="py,wasm" src="https://skillicons.dev/icons?i=py,wasm"> |
| **[GenAI Eval Lab](https://github.com/charanneelam123-dot/genai-eval-lab)** | Explore 14 ways to search research abstracts. | <img height="23" alt="py" src="https://skillicons.dev/icons?i=py"> |
| **[Agentic Platform](https://github.com/charanneelam123-dot/enterprise-agentic-platform)** | Pause a workflow for approval and replay a decision. | <img height="23" alt="py,fastapi" src="https://skillicons.dev/icons?i=py,fastapi"> |
| **[Financial Document AI](https://github.com/charanneelam123-dot/financial-document-intelligence)** | Trace an answer to the source passage in a filing. | <img height="23" alt="py,fastapi" src="https://skillicons.dev/icons?i=py,fastapi"> |

<img src="assets/divider.svg" width="100%" alt="">

<h2 align="center">Tech Stack and Tools</h2>

<p align="center"><img src="https://skillicons.dev/icons?i=py,fastapi,gcp,docker,kubernetes,kafka,git,githubactions,linux" width="65%" alt="Python, FastAPI, Google Cloud, Docker, Kubernetes, Kafka, Git, GitHub Actions and Linux"></p>
<p align="center"><strong>LangGraph &nbsp; · &nbsp; Vertex AI &nbsp; · &nbsp; MCP &nbsp; · &nbsp; pytest &nbsp; · &nbsp; MLflow</strong></p>

<img src="assets/divider.svg" width="100%" alt="">

<details>
<summary>Inside a one-line Scrapy fix</summary>

Here's a patch [RepoPilot](https://github.com/charanneelam123-dot/RepoPilot) wrote for Scrapy. A missing domain was making its way into a regular expression.

~~~diff
- if url_pattern.match(domain):
+ if domain is not None and url_pattern.match(domain):
~~~

The tricky part was getting the bug to show up. My test runner was treating a helper method as a test. Even the maintainer's fix failed. Once I separated the two, I could run the same regression on the original code, the maintainer's fix and the agent's patch. [Here's what happened](https://github.com/charanneelam123-dot/RepoPilot/blob/main/CASE_STUDY.md).

</details>

<details>
<summary>More projects</summary>

- [Enterprise Agentic Platform](https://github.com/charanneelam123-dot/enterprise-agentic-platform) · How a workflow handles duplicate approvals.
- [Financial Document Intelligence](https://github.com/charanneelam123-dot/financial-document-intelligence) · Tracing an answer back to a passage in a filing.
- [Incident Room](https://github.com/charanneelam123-dot/incident-room) · Investigating a simulated outage from its logs.
- [LLM evaluation](https://github.com/charanneelam123-dot/llm-evaluation-mlops/tree/main/docs/real-model-evaluation) · Why a longer prompt produced fewer correct citations.

</details>
