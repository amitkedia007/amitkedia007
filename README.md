# Hi, I'm Amit Kedia 👋

**AI Engineer** at Global Infoventures. I run LLMs in production on NVIDIA DGX H200 GPUs with Kubernetes, and I build the evaluation, RAG and agent systems around them.

🌐 [amitkedia.com](https://amitkedia.com) · 💼 [LinkedIn](https://www.linkedin.com/in/theamitkedia/) · 📊 [Kaggle](https://kaggle.com/amitkedia) · 📫 amitkedia3000@gmail.com

## What I work on
- **LLM serving:** vLLM / Triton on Kubernetes. Qwen3-235B-A22B-FP8 across 2× H200 with tensor parallelism, plus a multi-model catalog with VRAM/quota preflight checks and NVIDIA MIG slices.
- **LLM evaluation and safety:** lm-evaluation-harness, LLM-as-a-judge with position-bias debiasing, TruthfulQA, BBQ bias tests with bootstrap CIs.
- **RAG and agents:** grounded RAG with deterministic quote verification, cross-encoder reranking, MCP tools, knowledge-graph memory (Cognee).
- **MLOps:** GitHub Actions CI/CD, Docker, health-checked releases with automatic rollback, Cloudflare Tunnels.

## Things I've built
| Project | What it is |
|---|---|
| **Orch** (private) | A 24/7 autonomous multi-agent system on DGX Kubernetes with a multimodal build → screenshot → critique → fix loop, live SSE telemetry, crash recovery and 46+ pytest tests. |
| **Learner's Edge** (private) | A self-hosted adaptive learning engine: vLLM (Qwen2.5-7B-AWQ) on a MIG slice, with a generate → critique → quote-verification RAG pipeline. |
| [**Financial Fraud Detection with LLMs**](https://github.com/amitkedia007/Financial-Fraud-Detection-Using-LLMs) | My MSc dissertation (A+). FinBERT and GPT-2 vs classical ML on 170+ SEC filings, 92% accuracy. |
| [**amitkedia.com**](https://amitkedia.com) | My portfolio. Vite + TypeScript + WebGL2, deployed to Cloudflare Pages through GitHub Actions. |
| [**WhatsApp Chat Analyzer**](https://github.com/amitkedia007/Whatsapp-chat-analyzer) | A Streamlit app for activity, word-cloud, emoji and sentiment analysis. |

## Stack
`Python` `PyTorch` `Hugging Face` `vLLM` `Triton` `Kubernetes` `Docker` `FastAPI` `Django` `LangChain` `LlamaIndex` `PostgreSQL` `Redis` `GitHub Actions`

![stats](https://github-readme-stats.vercel.app/api?username=amitkedia007&show_icons=true&hide_border=true)
