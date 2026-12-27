<img src="assets/profile-header.svg" width="100%" alt="Charan Neelam, AI/ML engineer working on retrieval, LangGraph agents and LLM evaluation in Python.">

[Portfolio](https://charanneelam123-dot.github.io/) · [LinkedIn](https://www.linkedin.com/in/charanneelam/) · [All repositories](https://github.com/charanneelam123-dot?tab=repositories)

I’m an AI/ML engineer at Capital One. I build Python services for document search and agents that use tools. In my own projects, I want to know **how to tell when a model gets the answer right.**

## [RepoPilot](https://github.com/charanneelam123-dot/RepoPilot) · Can an agent fix a real Python bug?

**101 of 105 bugs verified (96.2%)** across 12 open-source projects in the [latest benchmark replay](https://charanneelam123-dot.github.io/RepoPilot/#final-results).

The agent searches the repository, chooses files and writes a patch. I count a fix only when the same tests fail on the original code and pass on both the agent’s patch and the maintainer’s fix. Docker runs the tests, and a developer reviews the diff before a pull request opens.

The first three rounds verified 80 fixes. Model retries and manual work on test environments brought that to 101. Four cases stayed in the total. Two already passed before repair, and two failed during import before the tests could run.

[Watch the walkthrough](https://charanneelam123-dot.github.io/RepoPilot/walkthrough.mp4) · [Read the benchmark](https://github.com/charanneelam123-dot/RepoPilot/blob/main/BENCHMARK.md) · [Inspect the Docker run](https://github.com/charanneelam123-dot/RepoPilot/actions/runs/51064166750)

[Earlier local-model experiment](https://charanneelam123-dot.github.io/RepoPilot/#results)

## Three experiments that changed how I build

| Question | What I found |
| --- | --- |
| [How well does keyword search work?](https://github.com/charanneelam123-dot/genai-eval-lab/blob/main/arxiv-retrieval/REPORT.md) | Across 50,000 arXiv abstracts, BM25 put the source paper in the top 10 for **240 of 256** title queries. On my laptop, p95 latency was 6.32 ms. |
| [Does a longer prompt improve citations?](https://github.com/charanneelam123-dot/llm-evaluation-mlops/tree/main/docs/real-model-evaluation) | Both prompts answered 35 of 40 synthetic questions correctly. Requiring a correct citation exposed the difference. The shorter prompt passed **17** cases and the longer one passed **10**. |
| [Can a small model choose a better patch than it writes?](https://github.com/charanneelam123-dot/agentlab) | On 10 Python tasks, Llama 3.2 fixed **0** from scratch, **6** by ranking edits and **8** with search. [Try AgentLab](https://charanneelam123-dot.github.io/agentlab/) or [read the failure notes](https://github.com/charanneelam123-dot/agentlab/blob/main/FIELD_NOTES.md). |

## More projects

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/charanneelam123-dot/incident-room"><img src="assets/incident-room.jpg" width="100%" alt="Incident Room interface for investigating a simulated outage"></a><h3>Incident Room</h3><p>Follow a simulated outage from the first log entry to the operator's approval. Each finding links back to its evidence.</p><a href="https://github.com/charanneelam123-dot/incident-room">Explore the investigation</a></td>
<td width="50%" valign="top"><a href="https://charanneelam123-dot.github.io/work/agentic-platform.html"><img src="assets/agentic-platform.jpg" width="100%" alt="Enterprise Agentic AI Platform demo interface"></a><h3>Agent workflow platform</h3><p>Run a LangGraph workflow, pause it for review, and see what happens when the same decision arrives twice.</p><a href="https://charanneelam123-dot.github.io/work/agentic-platform.html">Read the case study</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://charanneelam123-dot.github.io/work/financial-document-intelligence.html"><img src="assets/findoc.jpg" width="100%" alt="Financial document search showing retrieved passages next to the answer"></a><h3>Financial document search</h3><p>Pick a company and year, ask a question, and check the source passage behind the answer.</p><a href="https://charanneelam123-dot.github.io/work/financial-document-intelligence.html">Read the case study</a></td>
<td width="50%" valign="top"><a href="https://charanneelam123-dot.github.io/work/fraud-detection.html"><img src="assets/fraud.jpg" width="100%" alt="Fraud scoring screen for a synthetic transaction"></a><h3>Fraud scoring</h3><p>Score a synthetic payment with XGBoost trained on a time-ordered split, with the threshold picked by F2.</p><a href="https://charanneelam123-dot.github.io/work/fraud-detection.html">Read the case study</a></td>
</tr>
</table>
