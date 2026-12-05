# Production Studio

**An autonomous AI video production studio that runs multi-channel YouTube operations end-to-end:**
one line of topic in → research → script → voice → generated visuals → render → scheduled publish → analytics, with a human-in-the-loop approval model, a per-stage cost ledger, and a second studio where an agent *designs* motion instead of capturing it.

This repository is a **showcase**: the product is private and in production use, so this repo contains only documentation and screen captures — no source code.

---

## What it does

The studio is a local macOS product (Next.js web UI + background worker) that operates several YouTube channels with minimal human intervention:

- **Shorts studio** — a 13-stage pipeline: `intake → research → script → review → voice → plan → stills → motion → render → thumbnail → metadata → publish → analytics`. A topic goes in one end; a finished, loudness-normalized vertical video with a thumbnail, metadata, captions, and a scheduled YouTube publish time comes out the other.
- **Motion studio** — motion is *designed*, not captured. Music (file or YouTube URL) is beat-analyzed; a choreographer agent writes a structured dance routine; a rigged 3D "clay dog" performs it on a green screen as a reference mockup for video generation models. Motion is a character-independent library asset.
- **Director agent** — the home screen is an agent, not a dashboard. You state a goal in plain language ("automate a month of cathedral episodes"); the agent plans multi-step work across all of the studio's tools, asks clarifying questions, and executes step by step — pausing for approval wherever a step spends money.
- **Character library** — 3–5 photos of a pet or mascot become an approved 12–13 angle **model sheet** that keeps the character consistent across every image and video the studio generates.
- **Generation lanes** — image/video/edit/motion-transfer lanes with per-lane cost estimates shown *before* anything is spent, and operator approval for paid runs.
- **Dubbing & distribution** — multi-language dubbing with per-scene word budgets, Instagram publishing, and YouTube analytics ingested back into the system at 2h / 48h / 7d after each publish.

## Screenshots

### The director agent plans and runs work across the whole studio
![Director agent](docs/director-agent.jpg)
A natural-language request becomes a structured multi-step plan (topic generation, production starts, schedule analysis). Steps that cost money wait for explicit operator approval; the agent reports what happened while the operator was away.

### The pipeline, end to end — every stage green, every cost accounted
![Complete pipeline](docs/pipeline-complete.jpg)
A finished production: script approved, voice synthesized (cost per stage in dollars), 12/12 scene media generated, Remotion render complete (2:28 mp4), five title candidates, YouTube publish scheduled. Any stage can be invalidated and re-run; downstream stages reset automatically.

### Script and scene design
![Script and scenes](docs/script-scenes.jpg)
The writer agent produces narration plus per-scene visual design in one pass. Each scene carries its own image prompt built on a channel-wide visual "anchor" so the film holds one consistent look; stills from previous scenes are fed back as references.

### Motion studio: choreography as engineered data
![Motion studio](docs/motion-studio.jpg)
The music map (beat grid with kick/snare intensities from librosa + Beat This! analysis) is given to a choreographer agent, which emits a structured routine — postures, grooves, accents, transitions — that a rigged quadruped performs in the browser. The operator can revise the choreography conversationally ("make the second half calmer") and the scene re-renders.

### Generation lanes with up-front cost accounting
![Generation lanes](docs/generation-lanes.jpg)
Every lane declares its cost before running — credits for the subscription lane, dollars for API lanes — and paid generation waits in an approval queue.

### Character model sheets
![Character sheet](docs/character-sheet.jpg)
From a handful of photos: a vision-drafted identity card (fixed traits, variable traits, forbidden features, palette), background cutout, and a 12-angle sheet. Approving the sheet makes it the reference standard for all future generation of that character; editing anything re-opens review.

### Fleet view and analytics feedback loop
![Productions](docs/productions.jpg)
![Analytics](docs/analytics.jpg)
Productions carry their state, cost, and publish status in one list; published videos are tracked with retention curves and engagement metrics at 2h/48h/7d snapshots — the feedback loop that informs future topics.

## Sample output

Everything below was produced by the pipeline itself, end to end, with no manual editing — research, script, voice, generated scene media, compositing, captions, and thumbnail:

| Final render (excerpt) | Scene still | Scene still | Generated thumbnail |
|---|---|---|---|
| ![render excerpt](docs/render-excerpt.gif) | ![scene](docs/sample-scene01.jpg) | ![scene](docs/sample-scene04.jpg) | ![thumbnail](docs/sample-thumbnail.jpg) |

The full video is a 74-second, 1080×1920 short: AI-generated video clips for key scenes, Ken Burns motion over stills for the rest, Korean callout labels with pointer lines, burned-in caption bar, hook title — composited programmatically and normalized to −14 LUFS.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ Next.js 16 web UI (React 19)        Background worker        │
│ dashboards · editors · approvals    SQLite job queue         │
│                                     autopilot scheduler      │
└──────────────┬──────────────────────────────┬───────────────┘
               │                              │
     ┌─────────▼─────────┐          ┌─────────▼─────────┐
     │ Agent layer        │          │ Provider layer     │
     │ Claude Agent SDK   │          │ generation: Gemini │
     │ gateway, role      │          │  (Nano Banana/Veo/ │
     │ prompts, structured│          │  Omni), BytePlus   │
     │ output (zod) —     │          │  Seedance/Seedream,│
     │ researcher, writer,│          │  fal.ai (Kling/Wan)│
     │ choreographer,     │          │ voice: ElevenLabs  │
     │ director, strategist│         │  + forced alignment│
     └────────────────────┘          │ publish: YouTube   │
                                     │ browser lane: Google│
     ┌────────────────────┐          │  Flow via Playwright│
     │ Render layer        │         └───────────────────┘
     │ Remotion 4 compositions
     │ ffmpeg post-process │
     └────────────────────┘
```

## Engineering highlights

**Agentic orchestration with structured output.** Every creative decision is made by an LLM agent through a single gateway, with zod-validated structured output — the writer emits a typed script object (narration sentences, scene designs, labels, thumbnail copy), the choreographer emits a typed routine, the director emits a typed plan over a fixed tool vocabulary. Free-form model output never reaches the pipeline unparsed. Notably: the script is written in *one pass* — an earlier AI self-review loop was measured to make writing worse and was removed.

**Human-in-the-loop as a first-class state machine.** Channels run in one of four automation modes (fully automatic / script approval / pre-publish approval / manual). Approval gates are pipeline states, not UI afterthoughts — a production parks itself, surfaces in the operator's "things to do now" list, and resumes cleanly. Redo semantics are explicit: re-writing a script invalidates generated media downstream; re-rendering a scene keeps the voice track if its words are unchanged.

**A browser-driven generation lane with real reliability engineering.** One generation lane drives Google Flow (consumer AI Pro subscription) through Playwright — not with brittle CSS selectors but against the accessibility tree, in Korean locale. It handles Chrome crash-on-download recovery (results are re-located in Flow rather than re-generated, saving credits), result reuse for identical prompts, 2K-upscale rate-limit backoff, and per-generation credit measurement. When the lane breaks because Flow's UI changes, accessibility snapshots dumped on failure are used to re-map it. This lane brings the marginal cost of a still image to zero credits.

**Cost engineering throughout.** Every generation call records provider, model, stage, production, and cost into a ledger. Lanes show expected cost before execution; per-video budgets are enforced per channel; the operator can compare lanes on a per-video basis (a 150s short: ~90 subscription credits vs. $6.5–31 across API lanes). Dry-run mode with mock providers exercises the entire pipeline for free.

**Voice pipeline built for captions.** TTS is synthesized *with character-level timestamps* (or forced-aligned after the fact), producing exact sentence and scene timings and SRT captions — which is what enables per-scene editing, accurate Ken Burns timing, and subtitle burn-in. Korean numbers are rewritten to their spoken counter form before synthesis ("2마리" → "두 마리") because the TTS misreads digits. For ElevenLabs v3/v4, an LLM "voice director" inserts audio tags and pauses without touching the words.

**Motion as data, synchronized to music.** Beat analysis runs in a Python sidecar (librosa + Beat This!) producing a music map; the choreographer writes routines against exact beat numbers with kick/snare intensities; the routine is normalized into a renderable form regardless of what the model emitted. The clay-dog mockup is rendered in three.js and composited in Remotion on green screen — a deliberately cheap, fast iteration loop before any video-model credits are spent. An iOS companion app streams the phone's ARKit 6-DoF pose into the location editor as a virtual camera.

**Programmatic final render.** Remotion compositions assemble scene clips, Ken Burns motion, Korean labels with pointer lines (models can't render Korean text reliably, so all typography is composited, never generated), caption bars, and hook titles. ffmpeg post-processing applies EBU R128 loudness normalization to −14 LUFS, verifies duration, and fast-starts the mp4.

**Publishing with operational realism.** Resumable YouTube uploads, `publishAt` scheduling into per-channel slots, captions, playlists, pinned comments with automatic AI-disclosure, analytics snapshots at 2h/48h/7d. The system is designed around YouTube's API audit constraints (unaudited projects can't schedule publishes) and anti-inauthentic-content policy — every video gets fresh research, facts, and unique scenes rather than template mass production.

**Reliability engineering.** SQLite-backed job queue with priorities, per-stage retry budgets, heartbeats, and stale-job recovery; stage-level invalidation with cascade; cost and event ledgers for everything; 52 test files around the queue, schemas, retry semantics, Korean text handling, and provider adapters.

## Stack & scale

- **TypeScript end-to-end**, ~72k lines across ~440 files; built over roughly two months (~580 commits) by a small team heavily using AI pair-programming agents
- Next.js 16 · React 19 · SQLite · zod · Tailwind
- Claude Agent SDK / Anthropic API for all agents; Gemini, ElevenLabs, BytePlus ModelArk, fal.ai, YouTube Data & Analytics APIs; Playwright for the browser lane
- Remotion 4 + ffmpeg for rendering; three.js / react-three-fiber for the motion studio; librosa + Beat This! for music analysis; SwiftUI + ARKit for the iOS camera companion

## Why this repository exists

This showcase accompanies an application to xAI's **Grok for Builders** program. The source code is private; nothing in this repository is needed to evaluate the project beyond what the images above show. If you're a reviewer and have questions about implementation details, the application materials include contact information.
