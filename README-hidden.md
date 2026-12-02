<div align="center">

# Akshat Sharma

### Founding engineer · I take AI products from first commit to paying customers

Two years building systems where a language model sits in the critical path and still has to be reliable at 9am on a Monday.

<a href="https://linkedin.com/in/akshat315"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white" alt="LinkedIn"></a> <a href="mailto:akshat315.sh@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a> <a href="https://althire.ai"><img src="https://img.shields.io/badge/althire.ai-1F3A63?style=for-the-badge" alt="AltHire"></a> <a href="https://intute.ai"><img src="https://img.shields.io/badge/intute.ai-2B5FA8?style=for-the-badge" alt="Intute"></a>

<br>

<table>
<tr>
<td align="center" width="165"><h2>10,000+</h2>interviews<br>conducted</td>
<td align="center" width="165"><h2>1,000+</h2>recruiter calls<br>placed</td>
<td align="center" width="165"><h2>4</h2>ATS platforms<br>integrated</td>
<td align="center" width="165"><h2>3 months</h2>empty repo to<br>live product</td>
</tr>
</table>

</div>

<!--
  ▸ DEMO SLOT — the highest-impact thing you can add to this page.
    15–20 seconds of a live AltHire interview.
    Easiest route: open this file in the GitHub web editor and drag an .mp4
    straight into it. GitHub hosts the file and renders a real video player.
    Paste the markdown it generates right here.
-->

---

## 🎙️ What I'm building now

### [AltHire](https://althire.ai) — an AI interviewer that talks to people

`Founding engineer` · `Dec 2024 – present` · `Seattle, remote`

An AI that conducts real job interviews, over the phone and in the browser. I own it end to end — first commit, architecture, deployment, and the 2am pages.

- **Shipped it from nothing to 10,000+ interviews.** No handoff, no rewrite by someone else later. The thing running in production is the thing I built.
- **Made a language model safe to put in front of a candidate.** The interview runs as a state machine with the model as the reasoning step inside it, so behaviour is predictable and testable rather than whatever the prompt felt like that day.
- **Replaced Celery and RabbitMQ with a scheduler built for the job.** Worker heartbeats, automatic takeover when a worker dies, concurrency limits, retries and priorities.
- **Built the AI recruiter that makes outbound screening calls.** Speech-to-speech, with tool calling and live context held across the conversation. 1,000+ calls placed.
- **Stopped one slow vendor from becoming a customer's problem.** Every inference request races across four providers and takes the first valid structured response.
- **Built cheating detection recruiters actually trust** — several classifiers reading different signals, combined into one confidence score shown next to the transcript.
- **Integrated Ashby, Lever, Fountain and Greenhouse**, with per-customer credentials and real tenant isolation, working directly with customers through each rollout.

---

## 🔎 Before that

### [Intute](https://intute.ai) — semantic search for online stores

`Founding engineer` · `Nov 2024 – Jan 2025` · `Seattle, remote`

Search that understands what a shopper meant, not what they typed.

- **Empty repository to a working product in three months** — ingestion, search, generation, and the onboarding around it.
- **Made a vague query find the right thing.** "Something warm for a trip to Manali" gets broken into the intents hiding inside it, each searched in parallel, then merged.
- **Built the pipeline that makes a messy catalog searchable** — crawler, page parsing, LLM enrichment and embeddings, indexed for vector search.
- **One-click Shopify onboarding**, so a new store goes live without anyone writing custom code for it.

---

## 🛠 What I can do

|  |  |
| :--- | :--- |
| **Take an AI product from zero to customers** | Not a prototype — the architecture, the deployment, the integrations, the support rota. I've done it twice. |
| **Build real-time systems where "eventually" isn't an answer** | Voice over WebRTC and telephony, streaming speech in and out, and a genuine obsession with latency. Two hundred milliseconds is the difference between a conversation and a phone tree. |
| **Make language models behave in production** | Deterministic rails around a stochastic model, structured output, several providers so one bad day isn't an outage, and evaluation so you find out before your customer does. |
| **Write backend that holds up** | Async Python, distributed job execution, idempotency and crash recovery, multi-tenant isolation, search and retrieval, and enough observability to know which stage actually broke. |

The unglamorous half is the part I like. Anyone can demo on a good day — the engineering starts when the process dies mid-sentence, or a provider quietly gets four times slower.

---

## ⚙️ Tech

<div align="center">

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**AI & LLM**

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white) ![RAG](https://img.shields.io/badge/RAG%20%26%20Vector%20Search-5A3E8E?style=for-the-badge) ![Structured Output](https://img.shields.io/badge/Structured%20Output-5A3E8E?style=for-the-badge) ![Evaluation](https://img.shields.io/badge/Evaluation-5A3E8E?style=for-the-badge)

**Real-time & voice**

![LiveKit](https://img.shields.io/badge/LiveKit-1F1F1F?style=for-the-badge&logo=livekit&logoColor=white) ![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white) ![Deepgram](https://img.shields.io/badge/Deepgram-13EF93?style=for-the-badge&logo=deepgram&logoColor=black) ![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=for-the-badge&logo=elevenlabs&logoColor=white) ![SIP](https://img.shields.io/badge/SIP%20Telephony-333333?style=for-the-badge) ![WebSockets](https://img.shields.io/badge/WebSockets-333333?style=for-the-badge)

**Backend & data**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)

**Infrastructure**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white) ![Sentry](https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white)

</div>

---

## 🌙 Side projects

**[AutoTally](https://github.com/akshat-315/AutoTally)** — reads my UPI payment texts and keeps my spending tracked without me typing anything.

**[Obsi](https://github.com/akshat-315/Obsidian-Telegram-Bot)** — I keep notes in Obsidian but I'm always on my phone, so now I text myself and it lands in the vault.

Both started as something that annoyed me at 11pm on a weeknight. That's usually how they start.

---

<div align="center">

**Most of my work lives in private repositories, so this page is a thin slice of it.**

Happy to talk about voice agents, retrieval that actually works, strange production failure modes, or why your p99 is lying to you.

<a href="https://linkedin.com/in/akshat315"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white" alt="LinkedIn"></a> <a href="mailto:akshat315.sh@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

</div>
