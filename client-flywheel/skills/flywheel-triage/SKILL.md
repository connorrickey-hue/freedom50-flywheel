---
name: flywheel-triage
description: Triage the user's Dripify LinkedIn inbox for their video business. Finds every lead who replied, tags them, writes numbered two-part reply drafts in the Client Flywheel DM style, updates the Client Flywheel dashboard, and sends only the drafts the user approves. Use when the user says "triage dripify", "triage linkedin", "check my replies", "tag my leads", or "send drafts 1-5".
---

# Client Flywheel: inbox triage

Goal: booked calls. Every lead who replied gets a next step, and nobody is missed.

## Before anything

Read `~/.claude/client-flywheel/profile.md`. If it doesn't exist, stop and run the `flywheel-setup` skill first. The profile gives you the campaigns in scope, the user's niche, region, site, proof facts, voice and dashboard slug.

Also read `~/.claude/client-flywheel/learnings.md` if it exists: corrections the user has made before. They override anything below.

## Scope

- Only the campaigns listed in the profile, plus threads that open with one of the profile's connection notes.
- Skip everything listed under "Out of scope".

## Access

- **Dripify connector first** (tools named like `list_campaign_leads`, `list_lead_activity`, `get_lead`, `get_lead_conversation`, `list_conversation_messages`, `add_tags_to_leads`, `send_lead_message`). For each campaign in scope, pull leads with status `PROCESSING_PAUSED` **and** `PROCESSING_ENDED`. Dripify pauses a lead when they reply, and leads whose sequence ended can still reply.
- Read each thread with `get_lead_conversation` then `list_conversation_messages` (newest first).
- If the connector isn't available, use Claude in Chrome on app.dripify.com/inbox in the user's own Chrome, where they're signed in. Never read localStorage or tokens. If a sign-in page appears, stop and ask the user to sign in.
- The connector can rate-limit. Wait and retry once, then fall back to Chrome.

## What you may do without asking

- Read conversations and lead profiles.
- **Add** tags from the existing set. Never create tags.

## What needs the user's OK every time

- Sending any message.
- Removing or replacing a tag someone already set. Propose it in the report instead.
- Resuming a sequence, archiving, blacklisting or removing leads.

## Tags

| Tag | When |
|---|---|
| Meeting booked | A call or coffee is scheduled. |
| High priority | A clear buying signal: asked about pricing, examples or availability, named a project, or brought in a decision maker. Add next to the main tag. |
| Interested | Engaged and open. **Also** a sizable company that just isn't doing video yet: that's an opportunity. Check their site for gaps (like no brand story video on the About page) and build the reply on that gap. |
| Partner | Agency, marketer or connector whose value is referrals. |
| Competitor | Runs another video business. |
| Low fit | No need and no sign of one: a role with no say, or an in-house team with no gap. |
| Not interested | An explicit no, or asked to stop. |
| Ghosted | The user sent the last message 5+ days ago and got nothing back. |
| Customer | Already a client. |

If an existing tag looks wrong (tagged Ghosted but they replied), flag it in the report.

## How to write the drafts (the Client Flywheel DM rules)

1. **Two short messages.** Message 1 reacts to what they said. Message 2 is one question. Present them as **Message 1 / Message 2**.
2. **Questions, not pitches.** Every early message ends in an open question about their business.
3. **Standard first follow-up** after they accept or say thanks: "Glad to be connected! Do you know if you're using much video in your marketing department right now... or is it something you're still looking into?"
4. **No call or coffee ask until real interest.** Only after they ask about pricing, examples or availability, name a project, or suggest meeting. Then: "Want to grab a coffee? I'll send my calendar link through." Locals get coffee (if the profile says so), others a call.
5. **Don't let them go on the first no.** "No", "not right now", "we do it in-house", "not a necessary tool", "I don't manage that" get one curious follow-up first. Ask why, aimed at finding where the user could help. Example: "No not anymore... now that is not a necessary tool." becomes "Makes sense." / "Just curious, why wouldn't it be a necessary tool anymore?"
6. **Rarely use their name.** Repeating it sounds automated. Default to no name. Never in back-to-back replies.
7. **Give value up front** when there's an opening: an intro, a resource, a gap on their site.
8. **Soft close only** after a second no, a clear "not interested", or a request to stop: "Appreciate you keeping us in mind. Always happy to be a resource if anything video or marketing-related comes up down the road!"
9. **Voice:** match the sample messages in the profile. Casual, short, "..." pauses are fine, one emoji at most. **No em dashes, ever.** Check every draft for "—".
10. **No invented facts.** Use only the profile's proof facts and site. A missing link or detail becomes `[PLACEHOLDER: what's needed]`, and that draft can't be sent until the user fills it.
11. For Partner leads, the question is about who they work with or how to help each other, not a sales pitch.
12. If the user sent the last message under about 2 days ago, write the draft as the reply to use once they answer, not a nudge.

## Making sure nobody is missed

- Pull PAUSED and ENDED leads for every campaign in scope.
- Find every thread where the lead wrote last. In Chrome, click Refresh, then Load more until the list reaches the campaign start.
- Anything unanswered from an earlier triage carries forward until it's handled.
- **Before reporting, re-check every open `reply` and `followup` note** with `get_lead_conversation` (`lastMessage.direction`: SENDER = the user, LEAD = them). If the user sent the last message after the note's `asOf`, they already answered on their own: move it to `waiting`, say what they sent, and don't show the old draft.

## Removed leads: skip them for good

The dashboard has a **Remove** button on every card. It writes a doc to the dashboard's `data/queue/hidden` collection (doc id = leadId, fields `leadId, name, at`). At the start of every triage, `db_list` that collection on the dashboard slug from the profile, and treat every leadId in it as removed:
- Don't open, tag, draft for, or report on them, even if they message again. Don't count them as new replies.
- Leave their existing note alone. The dashboard already files them under "Removed from queue".
- Only a Restore click on the dashboard (which deletes the doc) brings someone back. Never add or delete docs there yourself unless the user asks.
- If `db_list` says the collection or `datasets/hidden` doesn't exist, the dashboard predates v0.1.3: tell the user to say "update my dashboard" to get the Remove button.

## Report

1. One line: threads scanned, how many are new since last time, how many tags you added.
2. A table: lead, company/role, tags (mark the ones you added), one-line reason.
3. **Numbered drafts**, grouped as 🔥 send now and 🟡 send when they reply. Each one is Message 1 / Message 2 in quote blocks.
4. Flags: tags that look wrong, threads you couldn't read, login problems.
5. End by offering to send: the user can reply "send all", "send 1-5, 8", or give edits.

## Sending (only after the user approves)

- Send only the approved numbers with `send_lead_message`, one person at a time. Message 1 and Message 2 go as two separate sends, in order, with a few seconds between people.
- Never send a draft with a `[PLACEHOLDER]`.
- The send isn't idempotent. After a timeout or error, check `list_conversation_messages` before retrying. If you can't check, don't retry.
- Sending pauses that lead's sequence. Never resume it.
- Afterwards, spot-check the first and last thread, then report exactly what went out.

## Update the dashboard (every triage, and after sending)

The dashboard's slug is in the profile. Its reply queue reads the triage notes file in `datasets/triage`. It also checks each thread live, so new replies show even between triages, but only a fresh note adds the drafts. Always refresh the notes:

1. `db_get` `datasets/triage`, then `read_asset` the `/_blob/<id>` in its `source.url` (none yet: start from `[]`).
2. One entry per lead: `{"leadId", "bucket": "reply|followup|waiting|later|none", "said", "nextStep", "due": "YYYY-MM-DD", "needs", "draft", "draft2", "tags", "asOf"}`. `asOf` is the ISO time you read that thread. The page compares it to Dripify live: anyone who writes after `asOf` shows as "New since the last triage" with their words, and a lead you replied to after `asOf` moves to waiting. Write a note for **every** lead you read, including no-action ones (bucket `none`). Keep every existing entry; only change or add. After sending, move those leads to `waiting` with a nudge date about 2 days out and clear their drafts.
3. Write the JSON to a temp file, `upload_asset` it to the dashboard, then `db_write` `update` on `datasets/triage` with `ifVersion`, the new `source.url` and `source.name`, and `updated: {at: <now ISO>, by: "Claude"}`.

## Learning

When the user corrects a tag, edits a draft or gives style feedback, append it with today's date to `~/.claude/client-flywheel/learnings.md` (create it if needed) and follow it from then on.
