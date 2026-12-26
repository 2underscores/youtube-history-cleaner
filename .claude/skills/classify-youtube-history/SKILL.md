---
name: classify-youtube-history
description: This skill should be used when the user asks to classify, clean up, or process their YouTube watch history. Covers splitting history into chunks, classifying each video by category, collating results, and running the reconciliation report.
version: 1.0.0
---

# Classify YouTube History

Classify `scraped-data/history.json` into `scraped-data/history-classified.json` by adding `category` and `delete` fields to each item. Do NOT use any external AI API — classify by reading titles yourself.

## User Profile & Categories

This profile is customised — do not ask the user to adjust it.

The user is an AI/SWE manager who wants their YouTube feed to be **AI/tech educational content only**. Be strict: if a video isn't clearly educational AI, software, math/CS, computing, or economics content, delete it.

Use exactly these strings for `"category"`:

**Keep (`delete: false`):**
- `Technology - AI` — AI/ML explainers, lectures, conference talks, AI industry analysis, Claude/agents/LLM tooling
- `Technology - Software` — software engineering, languages, tools, long-form dev talks/interviews
- `Technology - Other` — computing hardware/chips (Nvidia, GPUs, CPUs), cybersecurity, substantive tech-company business stories
- `Science - Math/CS` — maths, CS theory, statistics, probability (3Blue1Brown, Numberphile, Terence Tao, PageRank, entropy)
- `Science - Economics/Finance` — proper economics / markets explainers (not meme Shorts)
- `Science - Other` — general science explainers (physics, biology, space science) that aren't engineering builds

**Delete (`delete: true`):**
- `Engineering/Military/Vehicles` — physical/mechanical engineering, aviation, jet/rocket engines, fighters, helicopters, ships/submarines, hovercraft, tanks/weapons, cars/bikes, maker builds (Integza, I Did a Thing, RC builds), robot fights, "Nuclear Engineer Reacts", "Insane Engineering of…"
- `History/Geopolitics` — history, wars, politics, geopolitics interviews (Sarah Paine, Ada Palmer, etc.)
- `News/Current Affairs` — news, gossip, corporate drama (e.g. CEO exit gossip)
- `Shorts/Clips` — clip-farm Shorts even with tech hashtags (e.g. "Linus Torvalds 🤯 #linux" clips, CEO quote Shorts), finance/business meme Shorts, motivational clips
- `Skits/Memes` — work skits, "POV" videos, "X be like", parody product launches
- `Consumer Tech/Gadgets` — phone/laptop/gadget reviews and hype (MKBHD, iPhone, product unboxings)
- `Gaming`
- `Entertainment - Movies/TV` — movie/TV clips, scene breakdowns, franchise video essays
- `Entertainment - Sports` — F1, sports highlights, athletes
- `Entertainment - Other` — viral videos, comedy, music, stunts, vlogs, animals, how-to for unrelated hobbies
- `Food/Cooking`

**Ambiguous — use judgment:**
- `Unknown` — delete if unclear (including bare URLs with no title)

## Workflow

### 0. Ask about time range

**Before doing anything else**, ask the user:

> **How far back would you like to classify your YouTube history?**
> 1. Last 24 hours
> 2. Last 7 days
> 3. Last 30 days
> 4. All time

Wait for their answer. Then compute a UTC cutoff date from today's date (available in your context as `currentDate`):

| Choice | Cutoff |
|---|---|
| Last 24 hours | today − 1 day, at `T00:00:00+00:00` |
| Last 7 days | today − 7 days, at `T00:00:00+00:00` |
| Last 30 days | today − 30 days, at `T00:00:00+00:00` |
| All time | no cutoff |

Tell the user how many videos fall in that window before proceeding — you can check by loading `scraped-data/history.json` and counting items with `watched_at >= cutoff`.

### 1. Split into chunks

Chunks of 50 go into `scraped-data/tmp-work-dir/input/`. Pass `--since` with the cutoff date you computed above (omit it entirely for "all time"):

```bash
# example for "last 7 days" if today is 2026-05-02
uv run split_history.py --since 2026-04-25

# example for "all time"
uv run split_history.py
```

### 2. Classify each chunk

Read each `input/chunk_NN.json`, classify every item, write the result to `output/chunk_NN.json` (same directory structure). Add two fields per item:
- `"category"` — string from the category list above
- `"delete"` — `true` to delete, `false` to keep

Do not reason or think about it too much. This is a simple, straightforward classification task and speed is more important than exactness. Just get input json, add and populate the category and delete fields on each item, and write output.

Each chunk takes a while so warn the user of this at start and **always announce before starting each chunk and after finishing it.** Example:
> Processing chunk 3/12...
> Chunk 3 done. Moving to chunk 4.

Never use `python` or `python3` directly. Always use `uv run`.

### 3. Collate outputs

After all chunks are classified:

```bash
uv run collate_history.py
```

This merges all `output/chunk_*.json` files into `scraped-data/history-classified.json`.

### 4. Reconcile

```bash
uv run reconcile_history.py
```

This prints a summary table: per-category and per-month breakdown of delete vs. keep counts.

---

## Running fetch and delete (`main.py`)

`uv run main.py` (fetch) and `uv run main.py --delete` can take many minutes for large histories (deletes run at roughly 15–30 per minute). **Always** run them with the Bash tool's `run_in_background: true` — never in the foreground and never wrapped in a loop that captures output.

- Every run writes a live log to `scraped-data/logs/<fetch|delete>-<timestamp>.log`, and `scraped-data/logs/latest.log` points at the current one.
- After launching, tell the user the log path and that they can watch it with `tail -f scraped-data/logs/latest.log`.
- When the user asks for progress/ETA, read the last lines of `scraped-data/logs/latest.log` — each delete line shows `[i/N]` and an ETA.
- If the log stops advancing for more than ~2 minutes, report that rather than waiting silently.
- One `--delete` run removes every watch entry of each marked video (repeat watches included), so a single pass is normally enough.

---

## Important Notes

- **Never use `python` or `python3` commands** — always `uv run`
- If a JSON file has encoding issues (e.g. curly unicode quotes `\u201c` `\u201e` inside strings), escape them properly before collating
- Chunk filenames must be zero-padded: `chunk_01.json`, `chunk_02.json`, etc.
- Each output item must preserve all original fields (`title`, `url`, `video_id`, `watched_at`) and add `category` and `delete`
