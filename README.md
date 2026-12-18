<img src="assets/profile-header.svg" width="100%" alt="Charan Neelam, AI/ML engineer working on retrieval, LangGraph agents and LLM evaluation in Python.">


## AI/ML Engineer at Capital One | Generative AI | Agentic AI | RAG | Vertex AI | LLM Evaluation | Python

I build retrieval services with Python and FastAPI and use LangGraph to coordinate tool calls. My main question is how to tell when an agent has actually solved the task.


[Portfolio](https://charanneelam123-dot.github.io/) · [LinkedIn](https://www.linkedin.com/in/charanneelam/) · [All repositories](https://github.com/charanneelam123-dot?tab=repositories)


## [RepoPilot](https://github.com/charanneelam123-dot/RepoPilot) · My flagship project

I built a Python repair agent that has to reproduce a bug before it can suggest a fix. LangGraph coordinates the investigation, Ollama proposes edits, and Docker runs pytest on both versions. I review the diff before a draft PR can open.

I gave Qwen and Llama the faulty lines from 105 historical bugs across 17 projects. Qwen matched 2 maintainer fixes on the first run, 6 with regression tests and retries, and 9 with additional rules. The tradeoff was speed. Median response time went from 2.75 to 6.11 seconds. [Compare both models and inspect every prediction](https://charanneelam123-dot.github.io/RepoPilot/#results).

[Try a browser repair](https://charanneelam123-dot.github.io/RepoPilot/) · [Watch 25 seconds](https://charanneelam123-dot.github.io/RepoPilot/walkthrough.mp4) · [Inspect the benchmark](https://github.com/charanneelam123-dot/RepoPilot/blob/main/BENCHMARK.md)

**Work with:** Python, FastAPI, LangGraph, Google Vertex AI, tool calling, state management, validation, embeddings, vector search, metadata filtering, reranking, Kubernetes, Kafka, PySpark, MLflow


## Searching 50,000 arXiv abstracts


I compared 14 ways to retrieve a paper from its title. BM25 ranked the source paper in the top ten for 240 of 256 titles, with 6.32 ms p95 latency on my laptop. [Leaderboard, per-query rankings and reproduction](https://github.com/charanneelam123-dot/genai-eval-lab/blob/main/arxiv-retrieval/REPORT.md)


## Can the model cite its answer?


I compared two prompts on 40 synthetic cases with Llama 3.2. Both answered 35 correctly. When I also required the right citation, the baseline passed 17 cases and the longer prompt passed 10. [Inspect the 80 responses and scoring rules](https://github.com/charanneelam123-dot/llm-evaluation-mlops/tree/main/docs/real-model-evaluation)


## Can a small model fix Python bugs?


I gave Llama 3.2 ten broken Python functions. Writing a fix from scratch, it fixed 0 of 10. Ranking a menu of candidate edits, it fixed 6 of 10, and adding a search step brought it to 8 of 10. Every accepted patch also passes 20 extra tests the model never saw. [Try AgentLab in your browser](https://charanneelam123-dot.github.io/agentlab/) · [Code and results](https://github.com/charanneelam123-dot/agentlab)

[What went wrong on five BugsInPy functions](https://github.com/charanneelam123-dot/agentlab/blob/main/FIELD_NOTES.md) · In a separate experiment, Qwen repeated the same unchanged line three times on a Git command bug. I kept every attempt so you can replay the failures alongside the upstream fixes.


## Projects you can open


<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/charanneelam123-dot/incident-room"><img src="assets/incident-room.jpg" width="100%" alt="Incident Room interface for investigating a simulated outage"></a><h3>Incident Room</h3><p>Follow a simulated outage from the first log entry to the operator's approval. Each finding links back to its evidence.</p><a href="https://github.com/charanneelam123-dot/incident-room">Explore the investigation</a></td>
<td width="50%" valign="top"><a href="https://enterprise-agentic-platform-s0cj.onrender.com"><img src="assets/agentic-platform.jpg" width="100%" alt="Enterprise Agentic AI Platform demo interface"></a><h3>Agent workflow platform</h3><p>Run a LangGraph workflow, pause it for review, and see what happens when the same decision arrives twice.</p><a href="https://enterprise-agentic-platform-s0cj.onrender.com">Try the live demo</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://financial-document-intelligence-o3k2.onrender.com"><img src="assets/findoc.jpg" width="100%" alt="Financial document search showing retrieved passages next to the answer"></a><h3>Financial document search</h3><p>Pick a company and year, ask a question, and check the source passage behind the answer.</p><a href="https://financial-document-intelligence-o3k2.onrender.com">Try the live demo</a></td>
<td width="50%" valign="top"><a href="https://realtime-fraud-detection-iosi.onrender.com"><img src="assets/fraud.jpg" width="100%" alt="Fraud scoring screen for a synthetic transaction"></a><h3>Fraud scoring</h3><p>Score a synthetic payment with XGBoost trained on a time-ordered split, with the threshold picked by F2.</p><a href="https://realtime-fraud-detection-iosi.onrender.com">Try the live demo</a></td>
</tr>
</table>


Also: [Agreement comparison](https://github.com/charanneelam123-dot/what-changed) · [LLM evaluation and MLOps](https://github.com/charanneelam123-dot/llm-evaluation-mlops) · [Data pipelines](https://github.com/charanneelam123-dot?tab=repositories)

