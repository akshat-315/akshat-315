# Hey, I'm Akshat 👋

I build voice AI agents — the kind that pick up a phone call, hold a real conversation, and don't fall over when the network does.

Right now I'm a founding engineer at NeurotaskAI, working on **AltHire**, an AI interviewer that talks to candidates over the phone and the web. It's run around 10,000 interviews so far. I own the real-time side: the LiveKit / WebRTC / SIP layer, the streaming speech → LLM → speech loop, and the backend holding it all up.

### What I actually enjoy

The unglamorous half.

Anyone can get a voice demo working on a good day. The interesting engineering starts when the agent process dies mid-sentence, or the candidate's train goes into a tunnel, or your LLM provider quietly starts taking four seconds instead of four hundred milliseconds. I like building the machinery that makes all of that a non-event — session snapshots, idempotent rejoins, state machines that keep a language model inside predictable rails, racing several providers so that one slow one never becomes your problem.

I'm also faintly obsessive about latency. Voice is unforgiving. Two hundred extra milliseconds is the difference between a conversation and a phone tree.

### Things I keep coming back to

**Real-time systems.** WebRTC, SIP, WebSockets, asyncio — anything where "eventually" isn't an acceptable answer.

**Making LLMs behave.** State machines over prompt chaining, structured outputs, evaluation harnesses. I'd rather constrain a model than trust it.

**Search that understands intent.** I spent a few months building semantic search for online stores — crawl the catalog, enrich it with an LLM, embed it, then break a vague query into the sub-intents actually hiding inside it. "Something warm for a trip to Manali" is not a keyword search.

**Automating my own annoyances.** Most of my side projects exist because I got tired of doing something by hand.

### Side projects

**[AutoTally](https://github.com/akshat-315/AutoTally)** — reads UPI payment SMS and logs my spending automatically. Tracking expenses shouldn't require typing.

**[Obsidian Telegram Bot](https://github.com/akshat-315/Obsidian-Telegram-Bot)** — I keep notes in Obsidian but I'm usually on my phone, so now I just text myself and it lands in the vault.

Both of these solved a problem I personally had at 11pm on a weeknight. That's usually how they start.

### Elsewhere

Most of my real work lives in private repos, so this profile is a thin slice of it. The fuller picture:

🎙️ **[althire.ai](https://althire.ai)** — the voice interviewer
🔎 **[intute.ai](https://intute.ai)** — the search product
💼 **[LinkedIn](https://www.linkedin.com/in/akshat315/)**
📬 **akshat315.sh@gmail.com**

Always happy to talk about voice agents, strange production failure modes, or why your p99 is lying to you.
