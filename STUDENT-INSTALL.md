# Client Flywheel: install guide (Step 0)

About 20 minutes. Do it once, in order. If you get stuck, note the step number and send a screenshot.

## Before you start: checklist

- [ ] **A paid Claude plan** (Pro or higher).
- [ ] **The Claude desktop app** installed and signed in (claude.ai/download). The Dripify connection, the dashboard and the morning posts all need it.
- [ ] **Dripify on the Advanced plan**, with at least one LinkedIn campaign (or you'll build one during setup). You need Advanced for tags, the account safety limits and the Claude connection.
- [ ] Optional: **Claude in Chrome** extension, as a backup way to read your inbox.

## 1. Connect Dripify to Claude

Dripify isn't in Claude's list of connectors, so you add it yourself as a custom connector. This takes about 5 minutes and only works in the Claude desktop app.

**Get your Dripify API key**

1. In Dripify, go to **Settings**, then **Integrations**, then **API Key**.
2. Generate a key if you don't have one. It starts with `dp_`.
3. Treat it like a password. Never paste it into a chat, an email or a screenshot.

**Add the connector**

1. In the Claude desktop app, open **Customize**, select **Connectors**, click **Add**, then **Add custom connector**.
2. Name it exactly `Dripify`. Your dashboard looks for that name.
3. For the server address, enter `https://app.dripify.com/api/v1/mcp` and click **Continue**.
4. Under **Authentication**, select **No sign-in**.
5. Under **Request headers**, add a header named `X-Api-Key`, spelled exactly like that. Paste your API key as the value, mark the header **Required**, and finish setup.
6. Dripify now shows under **Customize**, then **Connectors**, then **Yours**.
7. Set its permissions. Set read-only tools (list campaigns, list lead lists, search lead) to **Always allow**. Set tools that change data, like uploading leads, to **Needs approval**.

**Don't see a Request headers section?** That part of the screen is still in beta, so some accounts don't have it yet. Send Connor a screenshot of the screen you see before you go on.

## 2. Open the Code tab

In the Claude desktop app, click **Code** at the top and start a new session. Any folder is fine.

Check the connection by typing: **list my Dripify campaigns**. You should see your campaigns. If you don't, check that the key is pasted in full (including `dp_`) and the header is named `X-Api-Key`, then restart Claude.

## 3. Install the plugin

Type these two lines into the message box, one at a time:

    /plugin marketplace add connorrickey-hue/freedom50-flywheel
    /plugin install client-flywheel@freedom50

If `/plugin` doesn't respond, open the Terminal app on your computer and run the same thing there:

    claude plugin marketplace add connorrickey-hue/freedom50-flywheel
    claude plugin install client-flywheel@freedom50

Then start a new Code session.

## 4. Run setup

Say: **set up my flywheel**

Claude will interview you in 4 short rounds (business, who you sell to, outreach, voice and proof). Have these handy:
- your website
- 3 to 5 LinkedIn DMs you've sent that got replies
- 3 to 5 LinkedIn posts you love (screenshots are fine)

## 5. Allow Dripify on your dashboard

Claude gives you a dashboard link. The first time you open it, Claude asks if the dashboard may use Dripify. Click **Allow "Dripify"**. Until you do, the numbers show as loading. Only you can click this.

## 6. Pick your post time

Claude asks what time you want 3 post drafts each morning. Posts arrive while the Claude app is open and your computer is awake. If it was closed, they arrive the next time you open it.

## Using it day to day

- **"triage dripify"**: Claude reads every reply, tags leads, and writes reply drafts. Reply "send all" or "send 1-5" to send. Nothing goes out without your OK.
- **"daily posts"**: 3 fresh post drafts any time. Claude never posts to LinkedIn for you.
- Give feedback on any draft ("too pushy", "don't use their name") and Claude remembers it.

## Updating

When there's a new version, run `/plugin marketplace update freedom50` (or `claude plugin marketplace update freedom50` in Terminal), then start a new session.

Some updates change the dashboard page. After updating, say **"update my dashboard"** and Claude rebuilds your page from the new template. Your triage notes, posts and campaign numbers stay as they are.

### What's new
- **v0.1.3:** a **Remove** button on every reply card. Removed people move to a "Removed from queue" list (with Restore) and every future triage skips them, even if they message again. Triage now also re-checks old drafts, so anyone you already answered yourself moves to "Waiting on them". Say "update my dashboard" to get the button.

## Common snags

| Problem | Fix |
|---|---|
| Dashboard numbers stuck on loading | Open the dashboard and click Allow "Dripify". Reload the page. |
| "Dripify connector not found" | Do step 1. If Dripify is already under Customize, Connectors, Yours, check it's named `Dripify`, then start a new session. |
| Dripify gives an authorization error | Copy your API key again, including `dp_`, and check the header is named exactly `X-Api-Key`. |
| No Dripify tools show up | Quit and reopen Claude. It loads connectors when it starts. |
| No posts this morning | The app was closed or the computer was asleep. Open Claude, or say "daily posts". |
| Claude says no profile | Say "set up my flywheel". |
