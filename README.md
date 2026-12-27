## Hi, I'm Charan.

I'm an AI/ML engineer at Capital One. I work on search and AI agents in Python. Outside work, I've been trying to figure out how much of debugging I can hand over to a model.

[Portfolio](https://charanneelam123-dot.github.io/) · [LinkedIn](https://www.linkedin.com/in/charanneelam/) · Open to AI engineering roles in the US

### A one-line fix in Scrapy

Here's a patch [RepoPilot](https://github.com/charanneelam123-dot/RepoPilot) wrote for Scrapy. A missing domain was making its way into a regular expression.

~~~diff
- if url_pattern.match(domain):
+ if domain is not None and url_pattern.match(domain):
~~~

The tricky part was getting the bug to show up. My test runner was treating a helper method as a test. Even the maintainer's fix failed. Once I separated the two, I could run the same regression on the original code, the maintainer's fix and the agent's patch. [Here's what happened](https://github.com/charanneelam123-dot/RepoPilot/blob/main/CASE_STUDY.md).

Across 12 Python projects, the first three rounds verified 80 fixes. After model retries and changes to the test environments, **101 of 105** passed the [full replay](https://github.com/charanneelam123-dot/RepoPilot/actions/runs/51064166750).

[Watch the demo](https://charanneelam123-dot.github.io/RepoPilot/walkthrough.mp4) · [Explore all 105 cases](https://charanneelam123-dot.github.io/RepoPilot/#results) · [Read the four exclusions](https://github.com/charanneelam123-dot/RepoPilot/blob/main/BENCHMARK.md)

### Other things I've tested

- [Filing Graph](https://github.com/charanneelam123-dot/filing-graph/blob/main/REPORT.md) · Graph search beat vector search by 32 points on shared risks in SEC filings. The answer key used the same vocabulary as the graph, which gave it an advantage.
- [AgentLab](https://github.com/charanneelam123-dot/agentlab) · A small model fixed none of ten bugs from scratch. Given a choice of edits, it picked six working fixes. [Try it](https://charanneelam123-dot.github.io/agentlab/).
- [GenAI Eval Lab](https://github.com/charanneelam123-dot/genai-eval-lab/blob/main/arxiv-retrieval/REPORT.md) · I compared 14 ways to search 50,000 research abstracts. Plain BM25 put the right paper in the top ten for 240 of 256 title searches.

<details>
<summary>More projects</summary>

- [Enterprise Agentic Platform](https://github.com/charanneelam123-dot/enterprise-agentic-platform) · How a workflow handles duplicate approvals.
- [Financial Document Intelligence](https://github.com/charanneelam123-dot/financial-document-intelligence) · Tracing an answer back to a passage in a filing.
- [Incident Room](https://github.com/charanneelam123-dot/incident-room) · Investigating a simulated outage from its logs.
- [LLM evaluation](https://github.com/charanneelam123-dot/llm-evaluation-mlops/tree/main/docs/real-model-evaluation) · Why a longer prompt produced fewer correct citations.

</details>
