<img src="assets/profile-header.svg" width="100%" alt="Charan Neelam, AI engineer working on Python services, retrieval and agent workflows.">

I'm an AI/ML engineer at Capital One. I build Python and FastAPI services for retrieval-augmented generation (RAG) and use LangGraph to coordinate agents and their tools. My work includes retrieval over 100,000+ documents and reducing API and inference latency from 450 ms to 180 ms.

In my independent projects below, you can trace an agent’s decisions, inspect the evidence behind an answer, and compare how different prompts perform on the same cases.

[Portfolio](https://charanneelam123-dot.github.io/) · [LinkedIn](https://www.linkedin.com/in/charanneelam/) · [All repositories](https://github.com/charanneelam123-dot?tab=repositories)

## Searching 50,000 arXiv abstracts

I compared 14 ways to retrieve a paper from its title. BM25 ranked the source paper in the top ten for 240 of 256 titles, with 6.32 ms p95 latency on my laptop. [Leaderboard, per-query rankings and reproduction](https://github.com/charanneelam123-dot/genai-eval-lab/blob/main/arxiv-retrieval/REPORT.md)

## Can the model cite its answer?

I compared two prompts on 40 synthetic cases with Llama 3.2. Both answered 35 correctly. When I also required the right citation, the baseline passed 17 cases and the longer prompt passed 10. [Inspect the 80 responses and scoring rules →](https://github.com/charanneelam123-dot/llm-evaluation-mlops/tree/main/docs/real-model-evaluation)

## Inside two agent workflows

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/charanneelam123-dot/incident-room"><img src="assets/incident-room.png" width="100%" alt="Incident Room interface for investigating a simulated outage"></a><h3>Incident Room</h3><p>Follow a simulated outage from the first log entry to the operator’s approval. Each finding links back to its evidence.</p><a href="https://github.com/charanneelam123-dot/incident-room">Explore the investigation →</a></td>
<td width="50%" valign="top"><a href="https://enterprise-agentic-platform-s0cj.onrender.com"><img src="assets/enterprise-agentic-platform.png" width="100%" alt="Enterprise Agentic AI Platform demo interface"></a><h3>Agent workflow platform</h3><p>Run a LangGraph workflow, pause it for review, and see what happens when the same decision arrives twice.</p><a href="https://enterprise-agentic-platform-s0cj.onrender.com">Try the live demo →</a></td>
</tr>
</table>

[Financial document search](https://github.com/charanneelam123-dot/financial-document-intelligence) · [Agreement comparison](https://github.com/charanneelam123-dot/what-changed) · [Fraud scoring](https://github.com/charanneelam123-dot/realtime-fraud-detection)
