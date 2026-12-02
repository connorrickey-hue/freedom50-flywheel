# Client Flywheel: install guide (Step 0)

About 15 minutes. Do it once, in order. If you get stuck, note the step number and send a screenshot.

## Before you start: checklist

- [ ] **A paid Claude plan** (Pro or higher).
- [ ] **The Claude desktop app** installed and signed in (claude.ai/download). The dashboard and the morning posts need it.
- [ ] **Dripify** account with at least one LinkedIn campaign (or you'll build one during setup).
- [ ] **Dripify connected to Claude:** in Claude, open Settings, then Connectors, find Dripify and connect it. Sign in to Dripify when asked.
- [ ] Optional: **Claude in Chrome** extension, as a backup way to read your inbox.

## 1. Open the Code tab

In the Claude desktop app, click **Code** at the top and start a new session. Any folder is fine.

## 2. Install the plugin

Type these two lines into the message box, one at a time:

    /plugin marketplace add connorrickey-hue/freedom50-flywheel
    /plugin install client-flywheel@freedom50

If `/plugin` doesn't respond, open the Terminal app on your computer and run the same thing there:

    claude plugin marketplace add connorrickey-hue/freedom50-flywheel
    claude plugin install client-flywheel@freedom50

Then start a new Code session.

## 3. Run setup

Say: **set up my flywheel**

Claude will interview you in 4 short rounds (business, who you sell to, outreach, voice and proof). Have these handy:
- your website
- 3 to 5 LinkedIn DMs you've sent that got replies
- 3 to 5 LinkedIn posts you love (screenshots are fine)

## 4. Allow Dripify on your dashboard

Claude gives you a dashboard link. The first time you open it, Claude asks if the dashboard may use Dripify. Click **Allow "Dripify"**. Until you do, the numbers show as loading. Only you can click this.

## 5. Pick your post time

Claude asks what time you want 3 post drafts each morning. Posts arrive while the Claude app is open and your computer is awake. If it was closed, they arrive the next time you open it.

## Using it day to day

- **"triage dripify"**: Claude reads every reply, tags leads, and writes reply drafts. Reply "send all" or "send 1-5" to send. Nothing goes out without your OK.
- **"daily posts"**: 3 fresh post drafts any time. Claude never posts to LinkedIn for you.
- Give feedback on any draft ("too pushy", "don't use their name") and Claude remembers it.

## Updating

When there's a new version, run `/plugin marketplace update freedom50` (or `claude plugin marketplace update freedom50` in Terminal), then start a new session.

## Common snags

| Problem | Fix |
|---|---|
| Dashboard numbers stuck on loading | Open the dashboard and click Allow "Dripify". Reload the page. |
| "Dripify connector not found" | Settings, then Connectors, connect Dripify, then start a new session. |
| No posts this morning | The app was closed or the computer was asleep. Open Claude, or say "daily posts". |
| Claude says no profile | Say "set up my flywheel". |
