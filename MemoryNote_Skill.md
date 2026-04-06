---
name: memorynote
description: >
  MemoryNote — bridges Claude and Google NotebookLM for persistent memory.
  Saves Claude sessions to NotebookLM (wrap-up logger) and loads prior context
  at session start (context loader). Uses the Claude in Chrome browser extension
  to make authenticated API calls through the user's existing Google session.

  Trigger whenever the user mentions NotebookLM, wants to save this conversation,
  load prior context, manage research notebooks, add sources, ask questions to a
  notebook, generate podcasts or reports, or says things like "remember this",
  "save our session", "what did we discuss before", "load my notebook context",
  "add this to NotebookLM", or "create a podcast from these sources".
---

# MemoryNote Skill

Bridges Claude and Google NotebookLM — Claude thinks and acts, NotebookLM
remembers. Saves Claude sessions as structured notes in NotebookLM, and loads
prior context at the start of new sessions so Claude never starts from zero.

Uses the Claude in Chrome extension to inject authenticated JavaScript into the
user's live Chrome tab. No cookie extraction, no CLI, no session expiry issues —
Chrome handles Google auth automatically.

## Prerequisites

Before starting any operation, verify:
1. The user has the **Claude in Chrome extension** installed and connected
2. The user is **signed into Google** in Chrome (visible at notebooklm.google.com)

If either is missing, explain what's needed before proceeding.

---

## Setup — Run at the Start of Every Session

Every time this skill is used (or if `window._nlm` seems missing), run these
two steps first.

**Step 1 — Navigate to NotebookLM:**
Use `mcp__Claude_in_Chrome__tabs_context_mcp` to get a tab ID, then
`mcp__Claude_in_Chrome__navigate` to go to `https://notebooklm.google.com/`.

**Step 2 — Install the JS client** via `mcp__Claude_in_Chrome__javascript_tool`:

```javascript
window._nlm = {
  _tokens: null, _tokenTime: 0,

  async getTokens() {
    if (this._tokens && Date.now() - this._tokenTime < 300000) return this._tokens;
    const resp = await fetch('https://notebooklm.google.com/', { credentials: 'include' });
    const html = await resp.text();
    if (html.includes('accounts.google.com/signin')) throw new Error('Not signed into Google in Chrome');
    this._tokens = {
      csrf:    html.match(/"SNlM0e"\s*:\s*"([^"]+)"/)?.[1],
      session: html.match(/"FdrFJe"\s*:\s*"([^"]+)"/)?.[1],
      bl:      html.match(/boq_labs-tailwind-frontend_[\d.]+_p\d+/)?.[0] || 'boq_labs-tailwind-frontend_20250327.08_p0'
    };
    this._tokenTime = Date.now();
    return this._tokens;
  },

  parseChunked(text) {
    const lines = text.replace(/^\)\]\}'\s*\n/, '').split('\n');
    const chunks = []; let i = 0;
    while (i < lines.length) {
      const line = lines[i].trim();
      if (!line) { i++; continue; }
      if (!isNaN(parseInt(line)) && i + 1 < lines.length) {
        try { chunks.push(JSON.parse(lines[i + 1])); } catch(e) {}
        i += 2;
      } else { i++; }
    }
    return chunks;
  },

  extractResult(chunks, rpcId) {
    for (const chunk of chunks) {
      const items = (chunk && Array.isArray(chunk[0])) ? chunk : [chunk];
      for (const item of items) {
        if (!Array.isArray(item) || item.length < 3) continue;
        if (item[0] === 'wrb.fr' && item[1] === rpcId && item[2])
          return JSON.parse(item[2]);
      }
    }
    return null;
  },

  async rpc(method, params, sourcePath = '/') {
    const { csrf, session, bl } = await this.getTokens();
    const inner = [method, JSON.stringify(params), null, 'generic'];
    const body = `f.req=${encodeURIComponent(JSON.stringify([[inner]]))}&at=${encodeURIComponent(csrf)}&`;
    const url = `https://notebooklm.google.com/_/LabsTailwindUi/data/batchexecute` +
      `?rpcids=${method}&source-path=${encodeURIComponent(sourcePath)}` +
      `&f.sid=${session}&bl=${bl}` +
      `&hl=en&soc-app=1&soc-platform=1&soc-device=1&_reqid=${Date.now()}&rt=c`;
    const r = await fetch(url, {
      method: 'POST', credentials: 'include',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded;charset=UTF-8' },
      body
    });
    return this.extractResult(this.parseChunked(await r.text()), method);
  },

  async listNotebooks() {
    const result = await this.rpc('wXbhsf', [null, 1, null, [2]]);
    if (!result) return [];
    const raw = Array.isArray(result[0]) ? result[0] : result;
    return raw.sort((a, b) => (b[4] || 0) - (a[4] || 0)).map(nb => ({
      title: nb[0],
      id: nb[2],
      emoji: nb[3] || '',
      sourceCount: Array.isArray(nb[1]) ? nb[1].length : 0,
      sources: Array.isArray(nb[1]) ? nb[1].map(s => ({ id: s[0]?.[0], title: s[1] })) : []
    }));
  },

  async createNotebook(title) {
    return await this.rpc('CCqFvf', [title, null, null, [2], [1]]);
  },

  async addUrlSource(notebookId, url) {
    return await this.rpc('izAoDd',
      [[[null, null, [url], null, null, null, null, null]], notebookId, [2], null, null],
      `/notebook/${notebookId}`);
  },

  async addTextSource(notebookId, title, text) {
    return await this.rpc('izAoDd',
      [[[null, null, null, null, null, null, null, null, [title, text]]], notebookId, [2], null, null],
      `/notebook/${notebookId}`);
  },

  async listArtifacts(notebookId) {
    const result = await this.rpc('gArtLc', [notebookId, null, [2]], `/notebook/${notebookId}`);
    if (!result) return [];
    const items = Array.isArray(result[0]) ? result[0] : result;
    return items.map(a => ({ id: a[0]?.[0], title: a[1], type: a[2], status: a[3] }));
  },

  async generateAudio(notebookId, instructions) {
    return await this.rpc('R7cb6c',
      [notebookId, [1, instructions || '', null, null, [1]], null, [2]],
      `/notebook/${notebookId}`);
  },

  async generateReport(notebookId, format) {
    return await this.rpc('R7cb6c',
      [notebookId, [5, null, null, null, [1], format || 1], null, [2]],
      `/notebook/${notebookId}`);
  },

  async addNote(notebookId, text) {
    // Saves text as a Studio note, then converts it to a source.
    // This is more reliable than addTextSource (izAoDd) whose API format
    // changes frequently and returns error code 4 unpredictably.
    // Step 1: create the note
    const created = await this.rpc('wMDVaf',
      [notebookId, text, null, [2]],
      `/notebook/${notebookId}`);
    if (!created) return null;
    // Step 2: convert note to source so it becomes queryable
    const noteId = Array.isArray(created) ? created[0] : created;
    const converted = await this.rpc('GnuBif',
      [notebookId, noteId, [2]],
      `/notebook/${notebookId}`);
    return { noteId, converted };
  },

  async ask(notebookId, question, sourceIds, conversationId) {
    const { csrf, session, bl } = await this.getTokens();
    const convId = conversationId || crypto.randomUUID();
    const sourcesArray = sourceIds ? sourceIds.map(id => [[id]]) : [];
    const params = [sourcesArray, question, null, [2, null, [1], [1]], convId, null, null, notebookId, 1];
    const body = `f.req=${encodeURIComponent(JSON.stringify([null, JSON.stringify(params)]))}&at=${encodeURIComponent(csrf)}&`;
    const QUERY_URL = 'https://notebooklm.google.com/_/LabsTailwindUi/data/' +
      'google.internal.labs.tailwind.orchestration.v1.LabsTailwindOrchestrationService/GenerateFreeFormStreamed';
    const url = `${QUERY_URL}?bl=${bl}&hl=en&_reqid=${Date.now()}&rt=c&f.sid=${session}`;
    const r = await fetch(url, {
      method: 'POST', credentials: 'include',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded;charset=UTF-8' },
      body
    });
    let answer = '';
    for (const line of (await r.text()).replace(/^\)\]\}'\s*\n/, '').split('\n')) {
      if (!line.trim() || !isNaN(parseInt(line.trim()))) continue;
      try {
        const chunk = JSON.parse(line);
        const items = Array.isArray(chunk[0]) ? chunk : [chunk];
        for (const item of items)
          if (Array.isArray(item) && item[0] === 'wrb.fr' && item[2]) {
            const d = JSON.parse(item[2]);
            if (d?.[0]) answer += d[0];
          }
      } catch(e) {}
    }
    return { answer, conversationId: convId };
  }
};
'MemoryNote client ready ✓'
```

Confirm installation succeeded (should return `'MemoryNote client ready ✓'`).
If you see "Not signed into Google", ask the user to sign in at notebooklm.google.com.

---

## Core Operations

### List Notebooks
```javascript
(async () => {
  const nbs = await window._nlm.listNotebooks();
  return JSON.stringify(nbs.map(n => ({
    title: n.emoji ? `${n.emoji} ${n.title}` : n.title,
    id: n.id,
    sources: n.sourceCount
  })));
})()
```
Present as a readable numbered list — title, ID (first 8 chars is fine), source count.
Results are sorted by most recently updated first.

### Find a Notebook by Name
When the user refers to a notebook by name, call `listNotebooks()` first, then
do a case-insensitive partial match on `title`. If multiple match, ask for
clarification. Remember the resolved `id` for the rest of the conversation.

### Create a Notebook
```javascript
(async () => {
  const result = await window._nlm.createNotebook('TITLE HERE');
  return JSON.stringify(result);
})()
```

### Add a URL Source
```javascript
(async () => {
  const result = await window._nlm.addUrlSource('NOTEBOOK_ID', 'https://...');
  return JSON.stringify(result);
})()
```
Tell the user processing takes about 1 minute before the source is ready for chat.

### Ask a Question (Chat)

**IMPORTANT**: Always use `ask()` via JavaScript. Do NOT navigate to the
notebook page or interact with the NotebookLM chat UI directly.

```javascript
(async () => {
  const result = await window._nlm.ask('NOTEBOOK_ID', 'QUESTION HERE');
  return JSON.stringify({ answer: result.answer, conversationId: result.conversationId });
})()
```
For follow-up questions in the same thread, pass the prior `conversationId` as
the fourth argument. Present the answer directly — no need to show the ID.

### List Artifacts
```javascript
(async () => {
  const artifacts = await window._nlm.listArtifacts('NOTEBOOK_ID');
  return JSON.stringify(artifacts);
})()
```

### Generate a Podcast (Audio Overview)
```javascript
(async () => {
  const result = await window._nlm.generateAudio('NOTEBOOK_ID', 'INSTRUCTIONS');
  return JSON.stringify(result);
})()
```
Generation takes 10–20 minutes. Offer to check artifact status via `listArtifacts()`.

### Generate a Report
```javascript
(async () => {
  // format: 1 = briefing doc, 2 = study guide, 3 = blog post
  const result = await window._nlm.generateReport('NOTEBOOK_ID', 1);
  return JSON.stringify(result);
})()
```

---

## MemoryNote Features

### Wrap-up Logger (save this session to NotebookLM)

Triggered when the user says "save this session", "log this conversation",
"remember what we discussed", or similar.

**Step 1 — Ask which notebook to save to** (or use the one already in context):
```javascript
(async () => {
  const nbs = await window._nlm.listNotebooks();
  return JSON.stringify(nbs.map(n => ({ title: n.title, id: n.id })));
})()
```

**Step 2 — Generate a structured summary** of the current conversation.
Keep the total summary under 400 words — be concise, not comprehensive.
Format it as:

```
SESSION LOG — [Date]
Topic: [one-line topic]

KEY DECISIONS
- [decision 1] (one line each, max 3)
- [decision 2]

KEY INSIGHTS
- [insight 1] (one line each, max 3)
- [insight 2]

NEXT STEPS
- [action 1] (one line each, max 3)
- [action 2]

CONTEXT FOR NEXT SESSION
[2 sentences max — what Claude must know to continue this work]
```

**Step 3 — Save as a note** using `addNote`, which creates a Studio note and
converts it to a searchable source in one operation:
```javascript
(async () => {
  const text = `[PASTE STRUCTURED SUMMARY HERE]`;
  const result = await window._nlm.addNote('NOTEBOOK_ID', text);
  return JSON.stringify(result);
})()
```
If `result` is null, the note RPC may have changed — fall back to the UI:
navigate to the notebook, click "Add note" in the Studio panel, paste the
summary, then click "Convert to source". Confirm to the user once the source
count increments.

Confirm to the user that the session has been saved and is searchable in their
NotebookLM notebook.

---

### Context Loader (load prior context at session start)

Triggered when the user says "load my context", "what do you remember about X",
"continue where we left off", or at the start of a session when a notebook is
mentioned.

**Step 1 — Find the relevant notebook** (by name match or ask the user).

**Step 2 — Query for prior context**:
```javascript
(async () => {
  const result = await window._nlm.ask(
    'NOTEBOOK_ID',
    'Summarize the most recent session logs and key decisions. What should I know to continue working on this project?'
  );
  return JSON.stringify({ answer: result.answer });
})()
```

**Step 3** — Present the summary naturally, then continue the conversation with
that context in mind. Do not show raw JSON to the user.

---

## Keeping Context Across a Conversation

Once a notebook ID is resolved, keep it for the rest of the conversation —
don't look it up again unless the user switches notebooks. The JS client caches
auth tokens for 5 minutes. If a call fails with a token error, the client
re-fetches automatically on the next call. If the Chrome tab was closed or
reloaded, re-run the full setup block.

---

## Error Handling

| Symptom | Likely Cause | Fix |
|---|---|---|
| `window._nlm is not defined` | Tab reloaded | Re-run setup block |
| `Not signed into Google` | User not logged in | Sign in at notebooklm.google.com |
| `null` from `rpc()` | Wrong notebook ID or API change | Verify ID with `listNotebooks()` |
| `null` from `addNote()` | Note RPC format changed | Fall back to UI: Add note → Convert to source |
| Error code 4 from any source API | API format changed by Google | Use `addNote()` instead of `addTextSource` |
| Empty answer from `ask()` | API response format changed | Check raw response; re-run setup |
| Generation never completes | Google rate limit | Wait 5–10 min and retry |
| Chrome tab not found | Extension not connected | Click Connect in the extension popup |
| Calls fail after working fine | `bl=` build label rotated | Re-run setup — `getTokens()` auto-fetches current label |
