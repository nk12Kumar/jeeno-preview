# Jeeno — public preview

**A small, local-first AI assistant for Windows 11.** One portable `.exe`, no account, no server; your chats,
memory, tasks and the key all stay on your own machine.

**[Live page](https://nk12Kumar.github.io/jeeno-preview/)** · **[Download 0.13.0](https://github.com/nk12Kumar/jeeno-preview/releases/latest/download/Jeeno-Portable-0.13.0.exe)** (portable, ~108 MiB, no install)

![The opening screen](shots/welcome.png)

---

## What it does

| | |
|---|---|
| **Talks, remembers** | Notes and preferences carried into every conversation; the last four chats named so "carry on from yesterday" works |
| **Learns how you want answers** | "keep it shorter", "cite the source", "no bullet lists" become rules you can see and delete |
| **Thinks before answering** | A private deliberation step, then research, then the answer — and a self-check that repairs a draft once |
| **Researches properly** | Two or three phrasings per search, the strongest page read, sources named, disagreements reported |
| **Computes instead of guessing** | A short Python cell in a temp folder, ten seconds, so arithmetic and data are calculated not recalled |
| **Reads documents** | Attach a PDF or text file; it answers from it, quotes it, and says when the answer isn't in there |
| **Acts on the PC** | Open programs, sites and folders, media keys, volume, lock, screenshot — five safe actions, one switch |
| **Personality** | Four personas (Jeeno, TARS, CASE, Chitti), four dials (humour, honesty, confidence, detail), four languages (English, தமிழ், Tanglish, Deutsch) |
| **Speaks** | Answers read aloud in a Windows voice, pitched to the persona |
| **Scores itself** | Twelve fixed, machine-checkable questions — `npm run eval` |

![A conversation with the tool lines shown](shots/chat.png)

## Screens

| | |
|---|---|
| ![Brief on the welcome screen](shots/brief.png) | ![Tasks with a reply after ticking one off](shots/reaction.png) |
| **It speaks first** — what is waiting, what it learned, where you left off | **Small replies** — "Clean sheet." in brass, gone in seconds |
| ![The four dials](shots/dials.png) | ![Memory with a learned note](shots/learned.png) |
| **Dials, not prompts** — called out like settings on a machine | **Learned notes, in the open** — every one visible and deletable |

![Settings](shots/settings.png)

## Getting started

1. Download `Jeeno-Portable-0.13.0.exe` from [releases](https://github.com/nk12Kumar/jeeno-preview/releases).
2. Run it. Unsigned build: **More info → Run anyway** the first time.
3. Settings → **01 Service** → pick a provider. Free options are listed: **Google Gemini free tier**,
   **Groq free tier**, **OpenRouter** (`:free` models) and **Ollama** (no key, offline). Paste a key and press
   *Test connection*.

Your data lives in `%APPDATA%\Jeeno` — copy that folder to back everything up.

## What it is not

Not a general-purpose chatbot clone and not a replacement for a frontier model. It is a shell around one
model — the loop, memory, tools, prompts and checks are what belong to it. It deliberately cannot delete,
move or rename files, and the Python cell is a scratch cell rather than an OS sandbox; both are stated in the
app where the switch lives.

## Credits

Jeeno is named after the household robot in Sujatha's *En Iniya Iyanthira* (1980) and *Meendum Jeeno* (1981).
An unofficial tribute by [Neeraj Kumar N](https://github.com/nk12Kumar); not affiliated with the author's
estate.
