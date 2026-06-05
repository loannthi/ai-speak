# ai-speak

> Your personal AI English-speaking partner — practice real conversations out loud, get instant feedback, and build fluency.

**ai-speak** is a web app for practicing spoken English with an AI tutor. You talk to it like a real conversation partner — out loud, in real time — and it talks back. Along the way it gently corrects your grammar, suggests more natural phrasing, and helps you sound more confident.

The goal isn't to chat with a chatbot. It's to **speak more, get unstuck, and improve** — the way you would with a patient human tutor who is available 24/7 and never gets tired of you saying "sorry, can you repeat that?"

---

## Why

Most people learning English can read and write far better than they can speak. Speaking practice needs a live partner, and live partners are expensive, scheduling-dependent, and intimidating. ai-speak removes all three problems:

- **Always available** — practice at 6am or midnight, for 2 minutes or 2 hours.
- **Zero judgment** — make mistakes freely; the AI is encouraging, not critical.
- **Targeted feedback** — every session tells you exactly what to work on next.

---

## Features

### Core (v1)
- 🎙️ **Live voice conversation** — speak naturally and hear a natural-sounding voice reply, with low latency so it feels like a real call.
- 💬 **Conversation topics** — pick a scenario (job interview, ordering food, small talk, travel, business meeting) or just free-talk.
- 📝 **Live transcript** — see what you and the AI said, so you can read along and review later.
- ✅ **Gentle corrections** — the tutor notices grammar slips and awkward phrasing and offers better ways to say it without breaking the flow of conversation.

### Coming next
- 📊 **Session feedback report** — after each chat, a summary of strengths, recurring mistakes, new vocabulary, and a fluency/pronunciation score.
- 🎚️ **Difficulty levels** — the AI adapts its vocabulary and speaking speed to your level (beginner → advanced).
- 🗣️ **Pronunciation feedback** — flag specific words that were hard to understand and show how to pronounce them.
- 📈 **Progress tracking** — streaks, time spent speaking, and improvement over time.
- 🔁 **Spaced repetition** — resurface vocabulary and corrections from past sessions.

---

## How it works

ai-speak uses a low-latency streaming pipeline so the conversation feels live:

```
🎤 Your voice
   │  (mic capture in the browser)
   ▼
[ Speech-to-Text ]  ── streaming transcription
   │
   ▼
[ Claude ]  ── the "tutor brain": understands you, replies naturally,
   │            and tracks mistakes/vocabulary in the background
   ▼
[ Text-to-Speech ] ── streaming natural voice
   │
   ▼
🔊 AI voice reply  +  📝 live transcript in the UI
```

The browser captures your microphone and streams audio over a WebSocket to the backend. The backend transcribes speech as you talk, sends the text to **Claude** (the conversational tutor), streams Claude's reply into a text-to-speech engine, and streams the audio back so the AI starts talking almost immediately. Corrections and vocabulary are collected during the chat and turned into a feedback report at the end.

---

## Tech stack (proposed)

Nothing is built yet — this is the planned stack. It can change as we learn.

| Layer | Choice | Why |
|---|---|---|
| **Frontend** | Next.js (React) + TypeScript | Fast to build, great audio/WebRTC support, easy deploy |
| **Audio capture** | Web Audio API / `getUserMedia` + WebSocket | Stream mic audio with low latency |
| **Backend** | Node.js (or Bun) WebSocket server | Orchestrates the realtime STT → LLM → TTS pipeline |
| **Tutor brain** | **Claude** (`claude-sonnet-4-6` for quality, `claude-haiku-4-5` for lowest latency) | Natural conversation + reliable, structured feedback |
| **Speech-to-Text** | Streaming STT (e.g. Deepgram / AssemblyAI) | Real-time transcription as you speak |
| **Text-to-Speech** | Streaming TTS (e.g. ElevenLabs / Cartesia) | Natural, low-latency voice replies |
| **Storage** | Postgres (sessions, transcripts, progress) | Track history and improvement over time |

> The STT/TTS providers are placeholders — we'll pick based on latency, voice quality, and cost during prototyping.

---

## Getting started

> 🚧 The app isn't built yet. These steps will be filled in as development starts.

```bash
# 1. Install dependencies
# (coming soon)

# 2. Set up environment variables
#    ANTHROPIC_API_KEY=...   # Claude (tutor brain)
#    STT_API_KEY=...         # speech-to-text provider
#    TTS_API_KEY=...         # text-to-speech provider

# 3. Run the dev server
# (coming soon)
```

---

## Roadmap

- [ ] **M1 — Talk & hear**: mic capture → STT → Claude → TTS → audio reply, with a live transcript. Just talk and get a reply.
- [ ] **M2 — Tutor mode**: in-conversation corrections + an end-of-session feedback report.
- [ ] **M3 — Personalization**: difficulty levels, topic scenarios, and voice/speed options.
- [ ] **M4 — Progress**: accounts, session history, streaks, and improvement charts.
- [ ] **M5 — Pronunciation**: per-word pronunciation feedback and drills.

---

## License

TBD
