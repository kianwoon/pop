# Pop 🤖

A little robot that lives on your Mac's desktop — a launcher, a voice assistant, and an agent, in one always-present companion.

![platform](https://img.shields.io/badge/platform-macOS%2026%2B-blue) ![swift](https://img.shields.io/badge/Swift-6-orange) ![arch](https://img.shields.io/badge/arch-Apple%20Silicon-green)

## What is Pop?

Pop is a tiny robot that sits on your screen. Click it to summon a composer, talk to it, and put it away when you're done — the robot never leaves. Under the hood it runs a full agent loop with tools, on-device speech, and your choice of AI provider.

## Features

- **Robot launcher** — the mascot is always on screen; a click (or ⌥Space) summons the composer, Esc tucks it away. The robot is the anchor; the window grows around it.
- **Voice dictation, on-device** — press the mic and speak; partials appear live in the transcript bubble. Recognition runs fully offline on models Pop ships. Stopping and speaking again *appends* to your draft, pauses don't lose your first sentence, and dismissing the bar always stops the mic — a forgotten live mic is impossible.
- **Voice replies** — Pop can read answers aloud (opt-in), with barge-in: talking to Pop silences a reply in flight.
- **Agent loop with real tools** — web lookup, file read/write with an approval gate, screen OCR, AppleScript app control, and more. Every mutating action asks you first.
- **Two providers** — Apple's on-device Foundation Models (no key, no cloud) or any OpenAI-compatible endpoint (base URL + key in the Keychain, never in plain text).
- **Hover feedback** — hover the robot and its antenna arc energizes; an optional synthesized electric-arc buzz (off by default, volume in Settings) hums while you hover.
- **Real Settings** — provider, model, temperature, custom headers, permissions status, and sound preferences in one floating window; (developer builds can also script it headlessly via `--set-config key=value`).

## Architecture

Pop is one Swift 6 app plus small helper processes. Each one is its own SwiftPM target. Heavy or untrusted work runs out of process, and every model and network call has a time limit.

```mermaid
flowchart LR
    U([You: click · ⌥Space · voice · wake word]) --> CC[Chat controller]
    CC --> R{Turn router}
    R -->|chat| AL[Agent loop]
    R -->|web-lookup| WL[Web lookup]
    R -->|navi| NV[Navi GUI loop]

    AL --> CA[Context assembler]
    CA --> DOC[(Docs index<br/>FTS5 · BM25)]
    CA --> MEM[(Memory + episodes)]
    CA --> CONV[(Conversation recall)]
    DOC & MEM & CONV --> FU[RRF fusion<br/>+ token budget]
    FU --> AL

    AL --> TR[Tool registry<br/>40 tools]
    TR --> AG{Approval gate}
    AG --> T1[Files · shell · patch]
    AG --> T2[Browser · screen · UI / AX]
    AG --> T3[Scheduler · skills]
    TR --> CMP[[Sandboxed compute helper<br/>JavaScriptCore]]

    AL --> P{Provider}
    P --> FM[Apple Foundation Models<br/>on-device]
    P --> OA[OpenAI-compatible endpoint]

    subgraph Voice[On-device voice]
      ASR[Qwen3-ASR → SenseVoice → whisper.cpp] --> FIX[Repair · focus pass · re-frame]
      WK[Wake-word spotter + echo cancel]
    end
    Voice --> CC
    MT[Meeting copilot] --> Voice
```

### 🗂️ RAG: retrieval over your own files *(on by default)*
- **Default behaviour:** every question is searched against your dropped files, and only the passages that match are sent with it, from anywhere in the file. Before this, Pop sent just the first 1,200 characters of each file.
- **Sources:** you drop files or folders in. Pop indexes them locally: up to 200 files per folder, 2 MB per file.
- **Chunking:** chunks of about 600 characters end on sentence boundaries, with 100 characters of overlap.
- **Storage:** a single local SQLite file (`memory.sqlite`) using the macOS system `libsqlite3`. No server, no extensions.
- **Search:** FTS5 full-text search ranked by **BM25**, with a CJK segmenter so Chinese text is searchable.
- **Fusion** *(when memory or conversation recall is on)*: results from docs, memory and conversation recall are merged with **Reciprocal Rank Fusion** (k = 60), and near-duplicates are removed. The result is one injected block capped at 4,000 characters, and with the on-device model it may use at most 25% of the context window.
- **Router:** a deterministic English and Chinese term router decides which sources a turn needs. It makes no model call, and every retrieval branch shares one 300 ms deadline.

### 🧠 Memory *(opt-in, off by default)*
- **Long-term memory items, episodes and earlier conversations** live in the same SQLite file and are searched with FTS5.
- **An admission gate** decides what may be stored. It rejects anything that looks like a credential.
- **Forget controls** in Settings → RAG delete memory by scope. Each deletion is logged as a scope and row count only.

### 🧭 Vectors & knowledge graph *(in development)*
- **Embeddings:** `multilingual-e5-small` runs on **MLX** inside a separate `PopEmbedder` helper process. Pop talks to it over a length-prefixed stdin/stdout protocol. The schema already has a vector table, and a hybrid lexical + vector RRF arm is benchmarked offline. It is **not on the live turn path yet**.
- **Knowledge graph:** the schema defines `entities`, `edges` (typed and weighted, with evidence links) and `mentions` tables. Nothing writes to them yet. Code questions are answered from an external graphify graph when one is present.

### 🌐 Web lookup
- **Offscreen browser:** searches run in Pop's own offscreen `WKWebView`, never in your browser. Google is the primary engine, with a single Bing fallback.
- **Settle step:** Pop waits for the first paint, then polls until the page stops changing before it reads.
- **Follow-up rewrite:** an elliptical follow-up ("and in Tokyo?") is rewritten into a complete query once. If the rewrite fails, Pop uses your original question.
- **Grounding:** an answer must cite at least 2 distinct anchors from the page. Otherwise Pop says plainly that it found no answer.
- **Browser lane:** a separate in-panel browser has `browser_*` tools (navigate, click, type, read, extract, tabs).

### 💬 Chat & agent loop
- **Routes:** every turn goes to **chat**, **web-lookup** or **navi** (GUI operation), with a confidence threshold and a premise check.
- **Execution state machine:** ready → resolving → executing → verifying → recovering → completed, blocked or cancelled. It applies a single-execution policy and a route-switch policy.
- **Tools:** 40 tools cover files, grep and glob, patches, read-only shell, the screen (OCR and Accessibility), UI click/type/key, apps, browser, scheduled tasks and planning.
- **Approval gate:** every mutating action asks first. An earlier "yes" is reused only for the same action, target, parameters and context.
- **Skills & hats** let you author reusable behaviours. A **scheduler** runs agent tasks on a timer.
- **Compute:** a separate `PopCompute` helper runs **App Sandboxed** with no network and no file access. It evaluates JavaScript for exact math. A pure-Swift `calc` engine handles simple sums first.

### 🎙️ Voice stack (fully offline)
- **Speech-to-text chain:** **Qwen3-ASR-1.7B** handles mixed Chinese and English, then **SenseVoice** (sherpa-onnx INT8), then **whisper.cpp**. If no engine is installed, Pop tells you plainly and never falls back to the cloud.
- **Transcript repair:** one arbiter per speech segment, a phonetic repair pass, and a **focus pass** that re-decodes custom words the first pass nearly missed.
- **Wake word:** a streaming wake-word spotter, with SpeexDSP echo cancellation so Pop doesn't wake itself.
- **Dictation re-frame & translate:** a spoken instruction rewrites your dictation with a local model first, and makes at most one cloud attempt.
- **Reply craft:** say the wake word in a chat thread. Pop reads the thread through Accessibility, offers reply options, then pastes the draft. It never presses Return for you.

### 🧑‍💼 Meeting copilot *(preview)*
- **The problem:** each utterance needs three decisions. Is the speaker done? What do they mean? Should Pop act?
- **Turn detection:** a deterministic turn detector.
- **Decisions:** an asynchronous **decision plane** batches one request per turn, and a deterministic **validator** checks every decision.
- **Answers:** a bounded **answer generator**, shown in two meeting panels.
- **Failure policy:** if the decision service is down, transcription keeps running and Pop **holds back** recommendations instead of guessing.

### 🧩 Package targets
| Target | Role |
|---|---|
| `Pop` | The app |
| `PopEmbedder` · `PopEmbedCore` · `PopEmbedProtocol` | Out-of-process MLX embedder |
| `PopCompute` · `PopComputeProtocol` | Sandboxed JavaScript compute helper |
| `WhisperCpp` · `SpeexEcho` | Vendored whisper.cpp and SpeexDSP echo canceller |

**Dependencies:** sherpa-onnx, mlx-swift-lm, mlx-audio-swift and swift-transformers. Each is pinned to an exact version or revision.

## Install

1. Grab the `Pop-v<version>.app.zip` asset from the [latest release](https://github.com/kianwoon/pop/releases/latest).
2. Unzip and drag **Pop.app** to `/Applications` (in-app updates only work from there).
3. First launch: open Pop once. macOS blocks it because the app is signed with a self-signed developer certificate and is **not notarized** by Apple.
   Go to **System Settings → Privacy & Security**, scroll to *"Pop" was blocked…*, click **Open Anyway**, and confirm.
   (Right-click → Open no longer bypasses this on macOS 15 and later.)
   Terminal alternative: `xattr -dr com.apple.quarantine /Applications/Pop.app`
4. Grant microphone access when you first use voice, and Accessibility / Screen Recording when Pop first asks to see or act on your screen.

**Updates:** Pop checks GitHub for new releases and installs one only if it is signed by the same certificate as the copy you are running; anything else is refused.

**Model downloads:** voice models are fetched on demand from fixed upstream revisions and checked against SHA-256 hashes before use.

**Requirements:** macOS 26 or newer, Apple Silicon.

## Privacy posture

- Speech recognition runs **on-device** on models Pop ships. There is no cloud fallback, and you're told if no model is installed.
- Retrieval, memory and embeddings stay in one local SQLite file. Memory admission rejects anything that looks like a credential.
- API keys live in the **Keychain**, never in `config.json` or anywhere on disk in plain text.
- Google sign-in (for web lookups) stores cookie **names only** in memory for session detection — never values.
- Nothing is telemetry'd, nothing phones home.

## Source code

The source is **not published yet**. This repository currently hosts the README, license, and release binaries only.
