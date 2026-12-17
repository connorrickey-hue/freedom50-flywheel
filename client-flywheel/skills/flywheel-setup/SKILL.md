---
name: flywheel-setup
description: One-time setup for the Client Flywheel. Interviews the user about their video business, niche, region, Dripify campaigns, proof and voice, writes their profile, builds their Client Flywheel dashboard, and schedules their daily IMPACT posts. Also upgrades an existing dashboard to the latest template. Use when the user says "set up my flywheel", "set up client flywheel", "update my flywheel profile", "update my dashboard", or when another Client Flywheel skill finds no profile.
---

# Client Flywheel setup

Get the user from zero to a working flywheel in one sitting: a profile, a live dashboard, and daily posts on a schedule. Be warm and quick. Ask a few questions at a time, never a wall of 20.

Paths used below:
- `PLUGIN` = two folders up from this skill's base directory (it holds `templates/`).
- `HOME_DIR` = `~/.claude/client-flywheel/` (create it, plus `examples/` inside it).

If `HOME_DIR/profile.md` already exists, this is an update: read it, show what's there in a short summary, ask what changed, edit only that, and skip the steps that are already done (an existing dashboard slug means don't build another).

### Updating an existing dashboard ("update my dashboard")

Use this after a plugin update, or when the triage skill says the dashboard is out of date. Keep the same dashboard and all its data; only the page and any missing datasets change.
1. Read the dashboard slug from the profile. `db_get` its `files/index.html` and copy two values out of it: the eyebrow text (inside `<div class="bx-eyebrow"><span>…</span>`) and the campaigns array (the JSON after `window.flyCamps = `). Don't guess them.
2. Fill `PLUGIN/templates/dashboard.html` with those two values, exactly as in Step 4 below, and check that no `__` token is left.
3. If `datasets/hidden` doesn't exist, create it (see Step 4). Leave `datasets/triage`, `datasets/posts` and the campaign datasets alone.
4. `db_write` `set` on `files/index.html` with `{"text": <the filled template>}`.
5. Check the page as in Step 4 (`db_whoami`, then `data/users/<id>/check` and `runs`), fix anything that failed, and tell the user to reload the dashboard. Say what's new: a Remove button on each card, and a "Removed from queue" list with Restore.

## Step 1: Check the tools

Check quietly, then report in one short list what's ready and what's missing:

1. **Dripify connector.** Call `list_campaigns`. If the tool doesn't exist, Dripify isn't connected. It isn't in Claude's connector list: they add it as a custom connector in the Claude desktop app (Customize, Connectors, Add, Add custom connector), named `Dripify`, server `https://app.dripify.com/api/v1/mcp`, Authentication "No sign-in", and a required request header `X-Api-Key` holding their Dripify API key (Dripify Settings, Integrations, API Key; it starts with `dp_`). Point them to step 1 of STUDENT-INSTALL.md, tell them never to paste the key into this chat, and have them start a new session once it's added. Nothing works without it.
2. **Artifact tools** (`guide`, `create_from_type`, `db_write`, `upload_asset`, `db_get`). Needed for the dashboard. If missing, say the dashboard needs the Claude desktop app or claude.ai with artifacts on, and continue with the profile.
3. **Scheduled tasks** (`create_scheduled_task`). Needed for posts that arrive every morning. If missing, they can still say "daily posts" by hand. Mention that.
4. **Claude in Chrome** (optional). It's a backup for reading the inbox if the connector rate-limits.

## Step 2: Interview

Use `templates/profile-template.md` as the checklist. Ask in four short rounds. Use multiple-choice questions where they fit, and fill in what you can find yourself first.

**Round 1: business.** Name, business name, website, email to share in DMs, city or region. Then fetch their website and pre-fill proof facts (projects, reviews, awards, clients, testimonials). Show what you found and ask them to confirm or correct it. Never keep a fact they didn't confirm.

**Round 2: who they sell to.** Niche, job titles, why that niche needs video. If they're unsure, suggest niches with budget and a reason to need video (manufacturing, trades and construction, healthcare, forestry and land management, credit unions, professional services) and help them pick one.

**Round 3: outreach.** Show the campaigns from `list_campaigns` and ask which are in scope. Ask for the connection note they use, and anything to ignore. If they have no campaign yet, help them write a connection note and first follow-up (Step 1 and Step 2 of the playbook):
- Note: "Hey [First name], I run a video production company based here in [city]. I'd love to be a resource for you when the time comes. Excited to connect! -[Name]"
- First follow-up: "Glad to be connected! Do you know if you're using much video in your marketing department right now... or is it something you're still looking into?"

Then tell them to create the campaign in Dripify and come back with its name, or continue and add it later.

**Round 4: voice and proof.** Offer to read their recent sent LinkedIn messages in Dripify (`list_conversation_messages` on a few threads in scope) and pull 3 to 5 that sound like them, or have them paste some. Ask for their origin story in 3 lines and why they do this work. Ask whether they offer coffee to locals, and their go-to spot.

Ask them to drop 3 to 5 LinkedIn posts they love (screenshots or text) into `HOME_DIR/examples/`. Say it's optional but makes the posts sound much better.

## Step 3: Write the profile

Write `HOME_DIR/profile.md` from the template with everything confirmed. Set the rotation start date to today. Show a short summary and ask if anything is off.

## Step 4: Build the dashboard

1. Call `guide` with `intent: "other"` to find the **Dashboard** artifact type. Create one with `create_from_type`: that type's slug, and title "`<Business name>` Client Flywheel". Read the instructions it returns and follow them where they add to these steps.
2. Upload two starter files with `upload_asset`: `triage-notes.json` and `posts.json`, each containing `[]`. Note each returned `/_blob/<id>` url.
3. Build the page from `PLUGIN/templates/dashboard.html`, replacing two tokens:
   - `__EYEBROW__`: "`<City, ST>` · LinkedIn outreach" (plain text, no `<` or `&`).
   - `__CAMPAIGNS_JSON__`: a JSON array, one entry per campaign in scope, `[{"key": "c1", "name": "<campaign name>"}, ...]`. Keys are `c1`, `c2`... (letters and digits only). The name is the short label shown on the page.

   Check that no `__` token is left.
4. Write everything in one `db_write`. If it's over about 60 KB, split it: the page in one call, the datasets in another.
   - `dash/meta`: `set` `{"title": "<Business name> Client Flywheel"}`.
   - Per campaign key `k` with Dripify id `ID` and name `NAME`:
     - `datasets/k_stats`: `{"title": "NAME campaign stats", "description": "Lifetime numbers for the NAME campaign in Dripify.", "source": {"kind": "call", "connector": "Dripify", "tool": "get_campaign_statistics", "args": {"campaignId": ID}}}`
     - `datasets/k_replied`: `{"title": "NAME replies", "description": "Leads paused in the NAME campaign, which Dripify does when someone replies.", "source": {"kind": "call", "connector": "Dripify", "tool": "list_campaign_leads", "args": {"campaignId": ID, "status": "PROCESSING_PAUSED", "limit": 100}}}`
     - `datasets/k_ended`: `{"title": "NAME sequence ended", "description": "NAME leads whose sequence finished without a reply.", "source": {"kind": "call", "connector": "Dripify", "tool": "list_campaign_leads", "args": {"campaignId": ID, "status": "PROCESSING_ENDED", "limit": 100}}}`
   - `datasets/triage`: `{"title": "Triage notes", "description": "Claude's read of each lead from the latest inbox triage: group, what they said, next step and a two-part draft.", "schedule": "Updated each time you ask Claude to triage Dripify.", "source": {"kind": "file", "url": "<triage blob url>", "name": "triage-notes.json", "format": "json"}, "updated": {"at": "<now ISO>", "by": "Claude"}}`
   - `datasets/posts`: `{"title": "Daily LinkedIn posts", "description": "Three post drafts a day from the IMPACT framework, kept as an archive.", "schedule": "Claude adds three new posts every morning.", "source": {"kind": "file", "url": "<posts blob url>", "name": "posts.json", "format": "json"}, "updated": {"at": "<now ISO>", "by": "Claude"}}`
   - `datasets/hidden`: `{"title": "Removed from queue", "description": "Leads the user removed from the reply queue with the Remove button.", "source": {"kind": "store", "path": "data/queue/hidden"}}`
   - `files/index.html`: `{"text": "<the filled template>"}`

   Use the connector name exactly as claude.ai lists it, without any prefix your session adds. "Dripify" is the usual name.
5. Give the user the dashboard link and tell them: the first time it opens, Claude asks whether this dashboard may use Dripify. They should click **Allow "Dripify"** (only they can do this; never click it for them). Until they do, the numbers show as loading.
6. Check the page as the type's instructions describe (`db_whoami`, then read `data/users/<id>/check` and `runs`). Fix anything that failed, then save the slug and URL into the profile.

## Step 5: Schedule daily posts

Ask what time they want posts each morning (default 6:00 AM). Create a scheduled task with `create_scheduled_task`:
- taskId `client-flywheel-daily-posts`, title "Client Flywheel daily posts", the cron for that local time.
- Prompt: "Run the flywheel-daily-posts skill from the client-flywheel plugin: write today's 3 IMPACT posts and add them to my Client Flywheel dashboard. Never post to LinkedIn. If a tool is unavailable, stop and say which one."

Tell them it runs while the Claude app is open and the computer is awake. Otherwise it runs the next time they open it.

## Step 6: First run

Offer both right away:
1. "Want your first 3 posts now?" If yes, run `flywheel-daily-posts`.
2. "Want me to triage your Dripify inbox now?" If yes, run `flywheel-triage`.

## Hand-over

End with the dashboard link and these lines:
- "triage dripify": I check every reply, tag leads, draft replies, and send the ones you approve.
- "daily posts": a fresh set of 3 any time (they also arrive every morning).
- "update my flywheel profile": change your niche, proof, campaigns or voice.
- Give feedback on any draft ("too pushy", "don't use their name") and I'll remember it.
