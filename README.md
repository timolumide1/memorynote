# MemoryNote

**Give Claude a persistent memory using Google NotebookLM.**

Claude is brilliant but forgetful — every session starts from zero. NotebookLM never forgets but can't think or act. MemoryNote bridges them: Claude queries your notebooks for past context, and saves session logs back to NotebookLM automatically. Your research, decisions, and insights accumulate over time and stay accessible across every Claude session.

---

## What it does

**Context loader** — at the start of a session, ask Claude what it knows about your project. It queries your NotebookLM notebook and returns a synthesis of everything you've previously saved — past decisions, key insights, next steps.

**Wrap-up logger** — at the end of a session, one prompt saves a structured log to your notebook. Future sessions pick up exactly where you left off.

**Full notebook access** — list notebooks, add URL sources, ask questions, generate podcasts, briefing docs, study guides, and more — all from within Claude Co-work.

---

## Demo

### List and query your notebooks
```
/memorynote how many notebooks do I have

→ You have 22 notebooks. Here are the most recently updated:
   1. 💼 Job Search and Skills (9 sources)
   2. 💻 UTAUT Analysis of Teachers Technology Acceptance (72 sources)
   3. 👨‍🏫 UTAUT and TAM Related Sources (84 sources)
   ...and 19 more.
```

### Generate a research report from a notebook
```
/memorynote I need a detailed but concise report on my
            Validation of the Technology Measure notebook

→ [Generates a fully formatted Word document including:]
   - Executive Summary with five key takeaways
   - Theoretical foundation (Davis 1989, TAM in education)
   - Source overview table — all 12 sources with roles
   - Five key themes with cross-source synthesis
   - Methodological approaches (CFA/SEM patterns)
   - Research gaps and instrument design recommendations
   - Full APA references
```
> One prompt. 12 sources. Formatted Word document with APA references — in under a minute.

### Generate a full workshop package from notebook research
```
/memorynote provide engaging workshop materials, including a study guide,
            for preservice teachers in secondary science

→ [Generates four professional deliverables grounded in notebook sources:]
   - Participant Study Guide — 10-page workbook with TAM vocabulary,
     reflection prompts, and a personal action plan
   - Facilitator Guide — timing, facilitation notes, discussion prompts,
     and troubleshooting tips
   - Activity Sheets — Tech Comfort Meter, Case Study Carousel,
     Lesson Design Sprint template
   - Slide Deck — 18 slides in a science palette with speaker notes
```
> All four deliverables grounded in Davis, Granić & Marangunić, Al Darayseh,
> and Kong et al. — pulled directly from your notebook without re-uploading anything.

### Save a session log
```
/memorynote save this session to my UTAUT Analysis notebook

→ Session saved ✓ — source count: 72 → 73
   Saved as: "UTAUT Analysis Hub: Teacher Technology Acceptance Logging"
```

---

## Requirements

- **Claude Co-work** (desktop app) — [download here](https://claude.ai/download)
- **Claude in Chrome extension** — installed and connected
- **Google account** — signed in to Chrome, with access to notebooklm.google.com

MemoryNote works by injecting authenticated JavaScript into your live Chrome tab via the Claude in Chrome extension. No cookies are extracted, no credentials are stored — Chrome handles Google auth automatically because you're already signed in.

---

## Installation

**1. Download the skill file**

Download [`MemoryNote_Skill.md`](./MemoryNote_Skill.md) from this repo.

**2. Add it to Claude Co-work**

- Open Claude Co-work
- Go to **Settings → Skills**
- Click **Add skill** and upload `MemoryNote_Skill.md`

**3. Connect Claude in Chrome**

- Install the [Claude in Chrome extension](https://chrome.google.com/webstore/detail/claude-in-chrome)
- Click the extension icon and confirm it shows **Connected**
- Make sure you're signed into Google in Chrome

**4. Test it**

Open Co-work and type:
```
/memorynote how many notebooks do I have
```

If you see your notebooks listed, you're ready to go.

---

## Usage

### List your notebooks
```
/memorynote how many notebooks do I have
/memorynote list my notebooks
```

### Query a notebook
```
/memorynote what are the key themes in my [notebook name]
/memorynote summarize my [notebook name]
/memorynote ask my [notebook name]: [your question]
```

### Load context at session start
```
/memorynote load context from my [notebook name]
/memorynote what do I know about [topic]
/memorynote continue where we left off on [project]
```

### Save a session log
```
/memorynote save this session to my [notebook name]
/memorynote remember what we discussed
/memorynote log this conversation
```

### Add sources
```
/memorynote add this URL to my [notebook name]: https://...
```

### Generate assets
```
/memorynote generate a podcast from my [notebook name]
/memorynote create a briefing doc from my [notebook name]
/memorynote make a study guide from my [notebook name]
```

---

## How it works

NotebookLM's web app uses internal Google RPC APIs. MemoryNote installs a small JavaScript client (`window._nlm`) in your Chrome tab that calls those same APIs via `fetch()` with `credentials: 'include'` — so Chrome attaches your existing Google session cookies automatically.

The build label (`bl=`) that Google rotates regularly is extracted dynamically from the NotebookLM page on every session, so the skill never goes stale overnight.

When saving session logs, MemoryNote uses NotebookLM's Studio notes API (more reliable than the text source API) and falls back to UI automation if needed.

> **Note:** This uses NotebookLM's unofficial internal API. Google can change it without warning. If something breaks, re-run the setup block in Co-work — the skill will re-fetch current tokens automatically. Check the [Issues](../../issues) tab for known breakages and fixes.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Request timed out: addApprovedOauthToken` | Disconnect and reconnect Claude in Chrome in Co-work settings. Wait 2–3 minutes between attempts. |
| `window._nlm is not defined` | The Chrome tab reloaded — re-run the setup block |
| `Not signed into Google` | Sign into Google at notebooklm.google.com in Chrome |
| Calls fail after working | Re-run setup — `getTokens()` auto-fetches the current build label |
| Wrap-up logger returns null | Note RPC changed — skill falls back to UI automatically |

---

## Roadmap

- [ ] Verify `addNote` RPC IDs via network intercept for fully automated wrap-up logging
- [ ] Auto-trigger context loader at session start when a notebook is mentioned
- [ ] Multi-notebook session logging (save to multiple notebooks at once)
- [ ] Claude Code support (for users preferring terminal over Co-work)

---

## Built by

Timothy Olumide — PhD researcher in Educational Technology at Mississippi State University, AI educator, and builder of tools at the intersection of research and AI.

Also check out [NotebookLM to Zotero](https://chrome.google.com/webstore/detail/notebooklm-to-zotero) — exports your NotebookLM sources directly to your Zotero library.

---

## License

MIT — free to use, modify, and share. If you improve it, consider opening a pull request.

---

## Contributing

Found a broken RPC? Discovered a new NotebookLM API endpoint? Open an issue or PR — this skill stays useful through community maintenance.
