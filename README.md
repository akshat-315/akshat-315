<div align="center">

# Akshat Sharma

**Founding engineer.** I build AI systems end to end — the pipeline, the backend underneath it,
and the reliability engineering that makes a non-deterministic model safe to put in front of a paying customer.

[althire.ai](https://althire.ai) · [intute.ai](https://intute.ai) · [LinkedIn](https://www.linkedin.com/in/akshat315/) · [akshat315.sh@gmail.com](mailto:akshat315.sh@gmail.com)

</div>

---

<!--
  ▸ REPLACE THIS BLOCK WITH THE DEMO.
    Best option: drag an .mp4 into the GitHub web editor for this file — GitHub hosts it
    and renders a real inline video player. A committed .gif works too.
    15–20 seconds of a live AltHire interview. This is the highest-impact thing on the page.

  <video src="https://user-images.githubusercontent.com/.../althire-demo.mp4" controls></video>
-->

<div align="center">
  <a href="https://althire.ai">
    <img src="assets/althire-demo.gif" alt="AltHire — an AI interviewer conducting a live voice interview" width="720">
  </a>
  <br>
  <sub><b>AltHire</b> — an AI interviewer, mid-conversation. <a href="https://althire.ai">Try it →</a></sub>
</div>

---

## 🎙️ AltHire — an AI interviewer that talks to people

Real-time voice over LiveKit / WebRTC / SIP: streaming speech → LLM → speech, on the phone and in the browser. It has run around **10,000 interviews**.

```mermaid
flowchart LR
  caller["Caller<br/>phone or browser"]
  lk["LiveKit / SIP"]
  stt["Streaming STT"]
  fsm{{"FSM Agent Kernel"}}
  race["Provider Race<br/>Azure · OpenAI · Groq · Cerebras"]
  tts["TTS"]
  store[("Session Snapshot")]
  watch["Liveness Watch"]

  caller <--> lk
  lk --> stt --> fsm
  fsm --> race
  race -- "first valid response, ~700ms" --> fsm
  fsm --> tts --> lk

  fsm -. snapshot .-> store
  store -. "idempotent rejoin" .-> fsm
  lk -. "participant_left / room_finished" .-> watch
  watch -. "restart and resume" .-> fsm
```

I own the whole path — the telephony layer, the state machine that keeps the model inside predictable rails, the recovery that lets a session survive an agent restart or a train going into a tunnel, the inference layer that races four providers so a slow one never becomes your problem, and the job scheduler running the concurrent workflows behind it.

<details>
<summary><b>How a dropped call actually recovers</b></summary>

<br>

Every turn, the session's state is snapshotted — where the conversation is in the interview, what's been asked, what's been scored. Separately, LiveKit webhooks (`participant_left`, `room_finished`) tell the backend when a leg has genuinely gone away, rather than waiting for a timeout to guess.

When the agent restarts or the candidate reconnects, the rejoin path is idempotent: it resolves to the same session, replays to the last committed state, and picks up mid-interview instead of starting over or double-scoring an answer already answered.

About **90% of interrupted sessions resume by themselves.** The candidate usually doesn't notice anything happened.

</details>

---

## 🔎 Intute — semantic search for online stores

A store's catalog goes in as messy HTML. What comes out understands what a shopper *meant*.

```mermaid
flowchart TB
  subgraph ingest["Ingestion — once per store"]
    direction LR
    A["Shopify connector<br/>one click"] --> B["Crawler<br/>reads full catalog"]
    B --> C["LLM enrichment<br/>summaries · keywords"]
    C --> D["Embeddings"]
    D --> E[("Elasticsearch")]
  end

  subgraph query["Query — every search"]
    direction TB
    Q["'something warm for<br/>a trip to Manali'"] --> R{{"Intent decomposition"}}
    R --> S1["sub-intent"]
    R --> S2["sub-intent"]
    R --> S3["sub-intent"]
    S1 --> M["Merge and rank"]
    S2 --> M
    S3 --> M
    M --> RES["Results that match intent,<br/>not keywords"]
  end

  E -.-> S1
  E -.-> S2
  E -.-> S3
```

A vague query gets decomposed into the sub-intents actually hiding inside it, each searched in parallel, then merged and ranked. And on the platform side: a one-click Shopify connector with config-driven onboarding, so a new store becomes searchable without anyone writing custom code for it.

---

## What I actually enjoy

The unglamorous half.

Anyone can get a demo working on a good day. The interesting engineering starts when the agent process dies mid-sentence, or your LLM provider quietly starts taking four seconds instead of four hundred milliseconds, or a search returns something confidently wrong. I like the machinery that makes all of that a non-event — snapshots and idempotent rejoins, deterministic rails around a stochastic model, failover, evaluation harnesses, and enough observability to know which stage actually broke.

I'm also faintly obsessive about latency. Voice is unforgiving — two hundred extra milliseconds is the difference between a conversation and a phone tree — and that instinct carries into everything else I build.

---

## Things I keep coming back to

| | |
|---|---|
| **Backend that holds up** | Async Python, FastAPI, distributed job scheduling, idempotency, state machines, SQL, Elasticsearch, Docker, OpenTelemetry |
| **Real-time systems** | WebRTC, SIP, WebSockets, asyncio — anything where "eventually" isn't an acceptable answer |
| **Making LLMs behave** | State machines over prompt chaining, structured outputs, multi-provider routing and failover, evaluation |
| **Retrieval and search** | Embeddings, semantic search, intent decomposition, RAG — including the unglamorous part, which is getting the corpus clean before any of it works |
| **Automating my own annoyances** | Most of my side projects exist because I got tired of doing something by hand |

---

## Side projects

**[AutoTally](https://github.com/akshat-315/AutoTally)** — reads UPI payment SMS and logs my spending automatically. Tracking expenses shouldn't require typing.

**[Obsidian Telegram Bot](https://github.com/akshat-315/Obsidian-Telegram-Bot)** — I keep notes in Obsidian but I'm usually on my phone, so now I just text myself and it lands in the vault.

Both solved a problem I personally had at 11pm on a weeknight. That's usually how they start.

---

<div align="center">

Most of my real work lives in private repos, so this profile is a thin slice of it.

Always happy to talk about voice agents, retrieval that actually works,
strange production failure modes, or why your p99 is lying to you.

**[althire.ai](https://althire.ai)** · **[intute.ai](https://intute.ai)** · **[LinkedIn](https://www.linkedin.com/in/akshat315/)** · **[akshat315.sh@gmail.com](mailto:akshat315.sh@gmail.com)**

</div>
