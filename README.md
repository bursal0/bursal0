<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=26&duration=3200&pause=900&color=6C8CFF&center=true&vCenter=true&width=720&lines=Hi%2C+I'm+Ahmet+Yusuf+Bursal+%F0%9F%91%8B;AI+Engineer+%C2%B7+Agentic+Systems+%26+MCP;Agentspace+%C2%B7+Vertex+AI+%C2%B7+Claude;AI+phone+agents+with+GPT+%2B+ElevenLabs;From+LLM+agents+to+FPGA+silicon;Rovers%2C+drones+and+autonomous+robotics" alt="Typing intro" />

**AI Engineer @ Peranet · Computer Engineering @ Istanbul Medeniyet University**

I build **AI that actually ships** — enterprise agents, MCP integrations and retrieval pipelines —
and I go all the way down the stack to **C, Linux kernels, FPGAs and autonomous robots**.

<a href="https://www.linkedin.com/in/ahmet-yusuf-bursal-03324321b/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a> <a href="https://bursal0.github.io/robot-ik-singularity-lab/"><img src="https://img.shields.io/badge/Live-Robot_IK_Lab-2A9D8F?style=for-the-badge&logo=githubpages&logoColor=white" alt="Robot IK Lab"></a> <a href="https://aopcreativeagency.com/"><img src="https://img.shields.io/badge/Live-AOP_Agency-111111?style=for-the-badge&logo=googlechrome&logoColor=white" alt="AOP Agency"></a>

</div>

---

## ⚡ What I do

```yaml
ai_engineering:   [LLM agents, multi-agent orchestration, tool routing, MCP servers, RAG, reranking]
enterprise_ai:    [Google Agentspace, Vertex AI, Gemini, OpenAI GPT, Anthropic Claude, MCP servers, company-specific agents, CRM automation]
voice_ai:         [AI phone agents, conversational voice bots, ElevenLabs speech synthesis, real-time dialogue]
machine_learning: [PyTorch, JAX (vmap/jit on GPU), transfer learning, CNNs, sensor time series & HAR, domain adaptation, gradient boosting, model serving]
full_stack:       [FastAPI, Flask, TypeScript, Cloudflare Workers/D1/R2, serverless, motion-heavy web]
systems:          [C, POSIX processes & IPC, shells, Linux kernel modules]
hardware:         [FPGA digital design, Raspberry Pi, embedded C, rovers, drones, autonomous navigation]
robotics_math:    [inverse kinematics, SVD, damped least squares, Levenberg–Marquardt, convergence analysis]
```

## 🏢 Experience

### 💼 AI & CRM Engineer — **Peranet**
*Enterprise AI · Voice AI · CRM platforms · Google Cloud · OpenAI · Anthropic Claude*

- 🤖 **Enterprise agentic AI on Google Agentspace** — architected and shipped **company-specific AI agents** for client organisations, grounded in each company's internal knowledge, documents and workflows
- 🔌 **Model Context Protocol (MCP) servers** — engineered custom MCP integrations that expose proprietary tools, data sources and business operations to agents through a standard, secure interface
- ☁️ **Google Vertex AI** — built generative-AI pipelines: prompt engineering, embeddings, batch prediction and multimodal inference on Gemini models
- 📞 **AI voice & phone agents** — built conversational phone bots that hold natural, real-time calls: **OpenAI GPT** models for dialogue and reasoning, **ElevenLabs** for lifelike speech synthesis
- 🧠 **Claude-based systems** — designed and integrated LLM solutions on Anthropic's Claude for production business use cases
- 🧩 **CRM & help-desk engineering** — developed, customised and automated CRM / service-desk platforms: workflow automation, data integration and AI-assisted customer operations

### 🛰️ Hardware, Robotics & Autonomy
- 🚗 **Autonomous rover** — end-to-end autonomy stack on Raspberry Pi: perception, decision-making and closed-loop motor control
- 🔲 **FPGA digital design** — hardware description, synthesis and on-board implementation of digital systems
- 🚁 **Rovers & UAVs** — built, integrated and programmed ground rovers and drones
- 🦾 **Robot kinematics research** — numerically stable IK near singularities, being prepared for real rover manipulators

### 📊 Data Science
- Extensive portfolio of notebooks and competition entries on **Kaggle** — feature engineering, gradient boosting and deep learning

---

## 🌟 Showcase

<table>
<tr>
<td colspan="2" valign="top" align="center">
<a href="https://github.com/bursal0/OrientHAR"><img src="assets/orienthar.webp" width="80%" alt="📱 OrientHAR"></a>
<h3><a href="https://github.com/bursal0/OrientHAR">📱 OrientHAR — Real-time activity recognition from a live iPhone</a></h3>
<p>A 1D-CNN that recognises walking, stairs, sitting, standing and lying from a phone streaming accelerometer + gyroscope over WebSocket. A model trained on a belt-worn Android collapsed on pocket-worn iPhones (F1 0.07), so it learns the phone's orientation from a few seconds of walking, trains jointly on UCI HAR + MotionSense in a canonical frame and personalises its head from ~4 minutes of a user's data.</p>
<p><code>PyTorch</code> <code>1D-CNN</code> <code>FastAPI</code> <code>WebSocket</code> <code>Signal processing</code> <code>Domain shift</code></p>
<p>⭐ <b>F1 0.900 UCI · 0.913 unseen iPhone users · 0.944 personalised · 5 ms inference</b></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/bursal0/robot-ik-singularity-lab"><img src="assets/ik-lab.webp" width="100%" alt="🦾 Robot IK Singularity Lab"></a>
<h3><a href="https://github.com/bursal0/robot-ik-singularity-lab">🦾 Robot IK Singularity Lab</a></h3>
<p>Numerically stable inverse kinematics near kinematic singularities — convergence proofs, adaptive SV &amp; Levenberg–Marquardt damping, a float32 microcontroller precision study and an interactive rover simulator with a build-your-own-rover workshop. Next stop: real rovers.</p>
<p><code>JAX</code> <code>GPU</code> <code>NumPy</code> <code>JavaScript</code> <code>Embedded</code></p>
<p>⭐ <b>320k GPU solves · 1,183× faster than NumPy · 1026 + 64 tests passing</b> · <a href="https://bursal0.github.io/robot-ik-singularity-lab/">live ↗</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/bursal0/agenith-agent"><img src="assets/agenith.webp" width="100%" alt="🧠 Agenith — Modular AI Agent &amp; Hybrid RAG"></a>
<h3><a href="https://github.com/bursal0/agenith-agent">🧠 Agenith — Modular AI Agent &amp; Hybrid RAG</a></h3>
<p>Brain → Orchestrator → Tool Registry agent with native Gemini tool calling, plus a per-user PDF library searched with hybrid BM25 + FAISS retrieval, Reciprocal Rank Fusion and LLM reranking. Every answer comes with page-level <code>[n]</code> citations and a trace of the steps the agent took, in a full web app with auth, history and a document library.</p>
<p><code>Python</code> <code>FastAPI</code> <code>Gemini</code> <code>FAISS</code> <code>BM25</code> <code>Docker</code></p>
<p>⭐ <b>Hybrid search + LLM rerank · cited answers · 120 tests, no API calls</b> · <a href="https://github.com/bursal0/agenith-agent/releases/tag/v1.0.0">v1.0 ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/bursal0/aop-agency-website-case-study"><img src="assets/aop.webp" width="100%" alt="🎨 AOP Creative Agency"></a>
<h3><a href="https://github.com/bursal0/aop-agency-website-case-study">🎨 AOP Creative Agency</a></h3>
<p>High-fidelity, scroll-driven motion website for an Istanbul creative &amp; events agency — animated brand intro, cinematic hero film, fail-closed edge-authenticated preview pipeline.</p>
<p><code>JavaScript</code> <code>CSS</code> <code>Netlify Edge</code> <code>Cloudflare</code></p>
<p>⭐ <b>In production</b>  · <a href="https://aopcreativeagency.com/">aopcreativeagency.com ↗</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/bursal0/eda-akademik-takip-case-study"><img src="assets/eda.webp" width="100%" alt="🎓 EDA Akademik Takip"></a>
<h3><a href="https://github.com/bursal0/eda-akademik-takip-case-study">🎓 EDA Akademik Takip</a></h3>
<p>Production education-operations platform: student files, coaching, scheduling, analytics and finance — with server-side authorisation, audit trails and verifiable backups.</p>
<p><code>TypeScript</code> <code>React</code> <code>Workers</code> <code>D1</code> <code>R2</code></p>
<p>⭐ <b>Running in production behind Cloudflare Access</b></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/bursal0/cifar10-resnet18-classification"><img src="assets/cifar.webp" width="100%" alt="🖼️ CIFAR-10 · ResNet18"></a>
<h3><a href="https://github.com/bursal0/cifar10-resnet18-classification">🖼️ CIFAR-10 · ResNet18</a></h3>
<p>ImageNet-pretrained ResNet18 fine-tuned by transfer learning, with failure-case analysis and out-of-distribution evaluation on real smartphone photos, served through Gradio.</p>
<p><code>PyTorch</code> <code>torchvision</code> <code>Gradio</code></p>
<p>⭐ <b>95.03 % test accuracy · macro-F1 95.02 % · ~6.8 ms / image</b></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/bursal0/SongRecommendation"><img src="assets/song.webp" width="100%" alt="🎧 MelodyMatch"></a>
<h3><a href="https://github.com/bursal0/SongRecommendation">🎧 MelodyMatch</a></h3>
<p>Content-based music recommender over a 9-dimensional audio-feature space — standardised cosine similarity with a genre prior and real-time autocomplete search.</p>
<p><code>Python</code> <code>scikit-learn</code> <code>FastAPI</code></p>
<p>⭐ <b>Deployed full-stack</b> · <a href="https://songrecommendation-production.up.railway.app/">live ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/bursal0/drone-swarm-network"><img src="assets/drone-network.webp" width="100%" alt="📡 Drone Swarm over the Network"></a>
<h3><a href="https://github.com/bursal0/drone-swarm-network">📡 Drone Swarm over the Network</a></h3>
<p>A light show flown by ~190 C processes: every drone is its own process, steered by its captain over a lossy UDP radio. Moves are promises confirmed by the next request, so lost or duplicated datagrams can never make two drones meet. Spares replace lost drones, standby captains take over dead zones, and a live web viewer steers the show.</p>
<p><code>C</code> <code>TCP</code> <code>UDP</code> <code>pthreads</code> <code>Server-Sent Events</code></p>
<p>⭐ <b>184 performer processes · 20 % packet loss · captain killed mid-show · 0 collisions</b></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/bursal0/drone-swarm-choreographer"><img src="assets/drone-swarm.webp" width="100%" alt="🌈 Drone Swarm Choreographer"></a>
<h3><a href="https://github.com/bursal0/drone-swarm-choreographer">🌈 Drone Swarm Choreographer</a></h3>
<p>The same show on one machine: a beat clock, a planner behind a bounded work queue and per-beat collision and speed audits, over named pipes, a lock-free shared-memory bus (seqlock) and recordings. A watchdog hands a dead captain's zone to a standby; no thread ever holds two locks.</p>
<p><code>C</code> <code>POSIX IPC</code> <code>shared memory</code> <code>SDL2</code></p>
<p>⭐ <b>184 drones · 0 torn frames · 70/70 show tests</b></p>
</td>
</tr>
</table>

## 🧩 More projects

<table>
<tr>
<td width="50%" valign="top">

#### 🔎 Retrieval & Machine Learning
- **[rag-pdf-chatbot](https://github.com/bursal0/rag-pdf-chatbot)** — hybrid RAG: dense (FAISS + sentence embeddings) + sparse (BM25) retrieval, score fusion, LLM cross-reranking and source-attributed answers
- **[house-price-api](https://github.com/bursal0/house-price-api)** — XGBoost regression with log-target transform and an end-to-end sklearn pipeline behind a REST API
- **[mnist-mlp-handwritten-digit-recognition](https://github.com/bursal0/mnist-mlp-handwritten-digit-recognition)** — controlled ablation of MLP capacity and learning rate; domain-shift test on my own handwriting

</td>
<td width="50%" valign="top">

#### ⚙️ Systems Programming (C / POSIX)
- **[drone-swarm-network](https://github.com/bursal0/drone-swarm-network)** — the show across machines: TCP to the center, a lossy UDP radio to ~190 performer processes, confirmed moves, spares, standby captains and a live web viewer with a control panel
- **[drone-swarm-choreographer](https://github.com/bursal0/drone-swarm-choreographer)** — a 184-drone light show run by cooperating processes over FIFOs, **lock-free shared memory** (seqlock) and recordings: beat clock, per-beat collision and speed audits, watchdog with standby takeover, SDL2 viewer
- **[air-gapped-agency](https://github.com/bursal0/air-gapped-agency)** — fault-tolerant multi-agent orchestration without networking: fork/exec supervision, `FD_CLOEXEC` handshakes, atomic publishing, file-mailbox IPC, crash recovery
- **[mining-robot](https://github.com/bursal0/mining-robot)** — autonomous exploration with BFS and **risk-weighted Dijkstra** planning, function-pointer policies, SDL2 renderer
- **[mini-shell](https://github.com/bursal0/mini-shell)** — Unix job-control shell with background processes, per-task logs and status tracking

</td>
</tr>
</table>

---

## 🔒 Private & NDA work

<sub>Source code belongs to employers and clients, so it is not public. What I built is described below.</sub>

<table>
<tr>
<td width="50%" valign="top">

#### 🏗️ CRM → AI data platform for Google Agentspace · *Peranet*
An enterprise data platform that turns a company's CRM and help desk into **permission-aware knowledge** for AI agents.

- **Zoho CRM connector:** 12 modules (Leads, Accounts, Contacts, Deals, Quotes, Products, Purchase Orders, Contracts, Campaigns, Tasks, Events, Calls) pulled through the **Bulk Read API v8**: async export jobs, polling, streamed ZIP/CSV ingestion in 1 MB chunks
- **Zoho Desk connector:** accounts, contacts, tickets, tasks, contracts, products and agents, plus **nested ticket threads, conversations and comments** fetched in parallel by an 8-worker `ThreadPoolExecutor`, with rate-limit-aware retries
- **Schema-driven modelling:** a 600+ field inventory and master schema, with every record split into domain **stores**:
  - CRM: identity · contact · sales pipeline · marketing & ad attribution · activity · product · finance
  - Desk: identity · ticket lifecycle · conversation · operations
- **Customer analytics:** RFM features (recency · frequency · monetary) alongside each account
- **Warehouse:** lands in **Cloud Storage + BigQuery** with auto-provisioned tables and **content-hash (MD5) record IDs** for idempotent re-runs
- **Security:** a **document-level ACL** on every record, so Agentspace answers each employee only from data they are allowed to see

</td>
<td width="50%" valign="top">

#### 🤖 Company-specific agents & MCP servers · *Peranet*
- **Google Agentspace agents** for client companies, grounded on the warehouse above, so sales and support teams can query customers, deals and tickets in natural language
- **MCP servers** exposing CRM, help-desk and internal business operations to agents through the **Model Context Protocol**, as typed tools with controlled access
- **Claude-based systems** for production business workflows

#### ☁️ Generative AI on Vertex AI · *Peranet*
- Gemini **text generation, code generation and multimodal (image) inference**
- **Batch prediction** jobs and **batch embedding** pipelines (JSONL in, JSONL out) for large-scale processing
- **Text-embedding** pipelines for semantic search and retrieval
- Systematic **prompt engineering** and evaluation

#### 📞 AI phone & voice agents · *Peranet*
- **Conversational phone bots** that answer and run real calls end to end, with no human in the loop
- **OpenAI GPT** for intent understanding, dialogue management and response generation
- **ElevenLabs** voices that turn every reply into natural-sounding speech
- Tuned for spoken conversation: short turns, quick responses and a consistent voice persona

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🛰️ Robotics & hardware
- **Raspberry Pi autonomous rover:** self-driving stack covering sensing, decision logic and closed-loop motor control
- **FPGA digital design:** HDL modules, synthesis and on-board implementation
- **Drones & rovers:** building, integration and programming

</td>
<td width="50%" valign="top">

#### 🐧 Low-level systems *(in progress / coursework)*
- **Autonomous drone-swarm choreography** ([one machine](https://github.com/bursal0/drone-swarm-choreographer) · [across the network](https://github.com/bursal0/drone-swarm-network)): independent processes that coordinate a show over one channel API across **FIFOs, shared memory and files**, then **TCP and a lossy UDP radio**, with per-beat collision and speed safety audits and live SDL2 and web viewers
- **Linux kernel modules:** a thread monitor exposed through `/proc` and a kernel-space drone simulation

</td>
</tr>
</table>

---

## 🛠️ Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=python,c,ts,js,react,html,css,pytorch,sklearn,fastapi,flask,gcp,cloudflare,netlify,linux,raspberrypi,git,vscode&perline=9" />

<br><br>

<img src="https://img.shields.io/badge/Agentspace-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Agentspace">
<img src="https://img.shields.io/badge/Vertex_AI-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Vertex AI">
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
<img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude">
<img src="https://img.shields.io/badge/OpenAI_GPT-412991?style=for-the-badge" alt="OpenAI">
<img src="https://img.shields.io/badge/ElevenLabs-000000?style=for-the-badge&logo=elevenlabs&logoColor=white" alt="ElevenLabs">
<img src="https://img.shields.io/badge/MCP-111111?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP">
<img src="https://img.shields.io/badge/JAX-A8B9CC?style=for-the-badge&logo=google&logoColor=black" alt="JAX">
<img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white" alt="FAISS">
<img src="https://img.shields.io/badge/FPGA-8A2BE2?style=for-the-badge" alt="FPGA">

</div>

## 🤝 Let's build something

<div align="center">

Open to **AI engineering, agentic systems and robotics** roles, research collaborations and ambitious side projects.

<a href="https://www.linkedin.com/in/ahmet-yusuf-bursal-03324321b/"><img src="https://img.shields.io/badge/Message_me_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Message me on LinkedIn"></a>

<sub>Always building something — from prompts to processors.</sub>

</div>
