# Health Triangulation

A chat agent that finds what a public health figure has actually said on a topic, then checks it against independent evidence.

A small side project, built in a few days in April 2026. There is no hosted demo; it runs locally with your own API keys.

## What it does

| Mode | Example |
|---|---|
| One figure | "What does Peter Attia say about apoB and heart disease?" |
| Comparison | "Compare Andrew Huberman and Peter Attia on saturated fat." |
| Against the evidence | "Where does Ray Peat get PUFA right, and where is he overstating?" |
| Several figures and the evidence | "Compare Peter Attia, Paul Saladino, and the evidence on LDL." |

The agent retrieves in two separate passes. The first finds each figure's position in their own primary sources. The second finds the research on the topic itself, independent of what any figure cited. A figure's sources show what they claim, not what the evidence shows, so the verdict comes from the second pass.

Every citation comes from a tool call. The system prompt (`app/api/chat/systemPrompt.ts`) tells the model to use its training for reasoning and never as a source.

It is not a clinician and does not diagnose or prescribe.

## How it is built

One agent in one context window, with three tools on top of [Exa](https://exa.ai):

| Tool | What it does | What reaches the agent |
|---|---|---|
| `search` | Exa search, 3 results per query, with optional category, required-text, excluded-text and recency filters | Highlights, up to 1,250 characters per result |
| `read` | Exa highlights from one known URL, selected by a focus query | Highlights, up to 10,000 characters |
| `depth` | Exa full page text, passed to a separate extraction model | Structured findings (insight plus quoted evidence) and a short summary |

The point of the split is context. The main agent only ever sees highlights or extracted findings. Full page text goes to the extraction model in `depth` and never enters the main agent's context.

Other details:

- **Models.** The main agent is Claude Opus 4.7 with adaptive thinking, and the extraction model is Gemini 3 Flash. Both are set in code (`app/api/chat/route.ts`, `app/api/chat/tools/depthTool/extraction/agent.ts`).
- **Prompt caching.** Three cache breakpoints: the stable system prompt, the tool definitions, and the conversation history, which moves forward each step. The current date is kept out of the cached part.
- **Context management.** Old tool results are cleared once input passes 100,000 tokens, keeping the 15 most recent. The conversation is compacted at 150,000.
- **Rate limiting.** Exa calls go through a limiter, 10 requests per second by default.
- **Logging.** Each request logs tool counts, tokens, cache hit rate and estimated cost to the server console.

There are no automated tests or evals. The quality of the agent's verdicts has not been measured.

## Interface

Next.js 16 and React 19. Starter prompts grouped by mode, tool calls shown inline as they run, the model's reasoning summaries, a sources drawer, edit and resubmit on earlier messages, and threads saved in the browser with Dexie.

## Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Agent | Vercel AI SDK 6 |
| Models | Claude Opus 4.7, Gemini 3 Flash |
| Search | Exa (`exa-js`) |
| Storage | Dexie (IndexedDB, in the browser) |
| UI | shadcn/ui, Tailwind 4, Streamdown |

## Run it

You need Node.js 20 or later and API keys for Anthropic, Google AI and Exa.

```bash
git clone https://github.com/jmor1234/health-triangulation.git
cd health-triangulation
npm install
```

Create `.env.local` in the repo root:

```bash
ANTHROPIC_API_KEY=...
GOOGLE_GENERATIVE_AI_API_KEY=...
EXA_API_KEY=...

# Optional, defaults shown
EXA_RATE_LIMIT_QPS=10
EXTRACTION_TIMEOUT_MS=25000
EXTRACTION_MAX_ATTEMPTS=2
```

Then:

```bash
npm run dev
```

Open http://localhost:3000.

## Layout

```
app/api/chat/     route, system prompt, caching, the three tools
app/chat/         chat pages
components/       chat UI and shadcn primitives
hooks/, lib/      thread storage and helpers
docs/             design notes
```

## More

- [`docs/conceptual-intent-overview.md`](docs/conceptual-intent-overview.md): what the product is for
- [`docs/backend-harness.md`](docs/backend-harness.md): agent, tools, caching, context management
- [`docs/frontend-shell.md`](docs/frontend-shell.md): the chat interface
- [`docs/other-project.md`](docs/other-project.md): notes from the earlier agent this one was adapted from

Built by Justin Morin.
