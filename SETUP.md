# AI Mission Control — Setup Guide

Plain-English setup, in order. Nothing here costs money. Do the steps in order: **1) hosting, 2) Firebase, 3) Zapier.**

The one file that matters is `index.html`. Everything (design, simulation, live listener) is inside it.

---

## Step 1 — Put the page on the internet (GitHub Pages)

1. On github.com, click the **+** (top right) → **New repository**.
2. Name it `ai-mission-control`. Leave it **Public** (Pages is free on public repos). Click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html`, click **Commit changes**.
4. Go to the repo's **Settings** tab → left sidebar → **Pages**.
5. Under "Branch," pick **main** and **/ (root)**, click **Save**.
6. Wait ~1 minute. The page shows your live link, like `https://yourname.github.io/ai-mission-control/`. Open it and press **Simulate Run** — the whole demo should play.

*(Vercel works too: vercel.com → Add New Project → import the repo → Deploy. GitHub Pages is simpler.)*

---

## Step 2 — Create the free live database (Firebase Firestore)

This is what lets the page update by itself when a ping arrives.

1. Go to **console.firebase.google.com** → **Add project** → name it `ai-mission-control` → keep clicking **Continue** (you can turn Google Analytics OFF) → **Create project**.
2. In the left sidebar: **Build → Firestore Database** → **Create database** → pick **Start in test mode** → **Create**.
   - Test mode lets the page read pings without a login for 30 days. For a personal dashboard that's fine to start; before the 30 days are up, Pepper can give you the one-line rule upgrade.
3. Get your keys: click the **gear ⚙ → Project settings**. Scroll to **Your apps** → click the **web icon `</>`** → nickname it `dashboard` → **Register app**.
4. It shows a block called `firebaseConfig`. Copy the 4 values — `apiKey`, `authDomain`, `projectId`, `appId` — into the **CONFIG section at the top of the script in `index.html`** (it's labeled with ★★★ stars, near the bottom of the file). Save, and re-upload the file to GitHub (repo → the file → pencil icon → paste → Commit). Pages updates itself in ~1 minute.
5. The badge at the top of the dashboard should now say **● Live — listening for pings**.

---

## Step 3 — Build the Zapier workflow (Slack ⚡ → AI steps → dashboard pings)

**Do not turn the Zap on until you've tested it once (step 9) — and ask Pepper before going live.**

How it works: one Zap runs the whole chain. Every AI step is wrapped in two webhook pings: a **Working** ping right before the AI runs, and a **Done** ping right after that also carries the AI's text — that's what fills the dashboard's artifact tabs.

### The Zap

1. **Trigger — Slack: "New Reaction Added"**
   - Emoji: **⚡** (type `zap` in the emoji picker)
   - Channel: **#ai-hq** (create this channel in the AI Team Slack first if it doesn't exist)
2. **Filter — "Only continue if..."** (this is what ignores bots)
   - Condition: `User Is Bot` → **(Boolean) Is false**
   - Add a second condition if available: `Bot ID` → **Does not exist**
3. **Action — Webhooks by Zapier: POST** (the "Muse is working" ping)
   - URL: `https://firestore.googleapis.com/v1/projects/YOUR_PROJECT_ID/databases/(default)/documents/events?key=YOUR_API_KEY`
   - Payload type: **JSON**. Body — use the Firestore format below, with `"agent": "Muse"`, `"status": "working"`, `"activity": "Reading the ⚡ trigger"`.
4. **Action — Webhooks by Zapier: POST** — same URL, `"agent": "Gemini"`, `"status": "working"`, `"activity": "Drafting hooks"`.
5. **Action — your Gemini step** (Google AI Studio / Gemini app in Zapier, or a Webhooks POST to the Gemini API): prompt it for the video plan draft. Its output feeds the next step.
6. **Action — Webhooks by Zapier: POST** — `"agent": "Gemini"`, `"status": "done"`, and put the Gemini output into `artifactText`, with `"artifactVersion": "v1"`, `"artifactLabel": "v1 Gemini"`.
7. **Repeat the same 3-step pattern for Claude** (working ping → Claude step → done ping with `artifactVersion: "v2"`) **and ChatGPT** (`v3`).
8. **Final Action — Webhooks by Zapier: POST** — `"agent": "Muse"`, `"status": "done"`, `artifactVersion: "final"`, `artifactLabel: "Final"`, `artifactText` = the final approved text.
9. **Test:** Zapier's test step sends one ping per action — watch the dashboard: cards should light up and tabs should appear in order. When the test looks right, **stop — ask Pepper before flipping the Zap on.**

### The exact ping body (Firestore format)

Working ping (before an AI step):

```json
{
  "fields": {
    "agent":           { "stringValue": "Gemini" },
    "status":          { "stringValue": "working" },
    "activity":        { "stringValue": "Drafting hooks" },
    "note":            { "stringValue": "Gemini is working: story draft v1" },
    "artifactVersion": { "stringValue": "" },
    "artifactLabel":   { "stringValue": "" },
    "artifactText":    { "stringValue": "" },
    "ts":              { "timestampValue": "2026-12-05T23:48:00Z" }
  }
}
```

Done ping (after the step — carries the artifact text):

```json
{
  "fields": {
    "agent":           { "stringValue": "Gemini" },
    "status":          { "stringValue": "done" },
    "activity":        { "stringValue": "v1 delivered" },
    "note":            { "stringValue": "Handoff: Gemini → Claude" },
    "artifactVersion": { "stringValue": "v1" },
    "artifactLabel":   { "stringValue": "v1 Gemini" },
    "artifactText":    { "stringValue": "PASTE THE AI'S FULL OUTPUT HERE" },
    "ts":              { "timestampValue": "2026-12-05T23:49:00Z" }
  }
}
```

Notes:
- `ts` must be a real timestamp in that exact format (Zapier can insert its own "date modified" field — map it in, or leave the value and the feed will still show your local time; the artifact tabs and cards update either way).
- In Zapier, don't type the AI's output by hand — click the field and insert the previous step's output variable. That's what makes the Done ping carry the real text.
- The dashboard listens to a Firestore collection named **`events`** — the URL above already points there. Don't rename it.

---

## What's already done vs. what's left

- ✅ `index.html` — built and tested (demo mode + Simulate Run work with zero setup).
- ⬜ Step 1: push to a GitHub repo named `ai-mission-control` — **needs your OK first** (Pepper will ask).
- ⬜ Step 2: Firebase project + paste 4 keys into the CONFIG section.
- ⬜ Step 3: build the Zap from this guide, test it, then ask before turning it on.
