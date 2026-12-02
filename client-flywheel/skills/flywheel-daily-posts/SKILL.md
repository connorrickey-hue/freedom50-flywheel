---
name: flywheel-daily-posts
description: Writes the user's 3 daily LinkedIn post drafts with the IMPACT framework (Insight, Mindset, Proof, Authority, Connection, Transition) and adds them to the Daily posts section and archive of their Client Flywheel dashboard. Use when the user says "daily posts", "write my LinkedIn posts", "new posts", or when the flywheel daily-posts scheduled task runs.
---

# Client Flywheel: daily IMPACT posts

Every day, write 3 new LinkedIn post drafts and add them to the dashboard. The user picks one, edits it and posts it themselves. **Never post anything to LinkedIn.**

## Before writing

1. Read `~/.claude/client-flywheel/profile.md`. No profile → stop and run `flywheel-setup`.
2. Read `~/.claude/client-flywheel/learnings.md` if it exists. Its corrections win.
3. Read `style-notes.md` in this skill's folder.
4. Open every image and text file in `~/.claude/client-flywheel/examples/` (the posts the user chose as their style). Copy their structure, rhythm and moves, never their words or stories. If the folder is empty, use the style notes alone and mention once in your summary that adding 3 to 5 favorite posts there will sharpen the style.

## Who the posts are for

The profile's audience: decision makers in the user's niche and region who could hire a video business. Every post should make one of them think "this person gets it, I should talk to them." The goal is booked calls, not likes.

## The IMPACT framework

| Pillar | Objective | Formats | Desired reaction |
|---|---|---|---|
| **Insight** | Educate the ideal client with something actionable. | How-tos, breakdowns, industry insight, common mistakes, frameworks | "I learned something valuable from this person." |
| **Mindset** | Shift the beliefs they need before they buy. | Contrarian takes, limiting beliefs, misconceptions, paradigm shifts | "I've never thought about it that way." |
| **Proof** | Show it works. | Case studies, testimonials, client stories, before/after, results | "If they did it, maybe I could too." |
| **Authority** | Establish expertise. | Behind-the-scenes process, methodology, accomplishments, audits, lessons | "This person knows what they're talking about." |
| **Connection** | Humanize the user. | Personal stories, failures, values, business life, local life, mission | "I relate to this person." |
| **Transition** | Turn attention into calls. | Coffee or call invites, consultation offers, DM-a-keyword CTAs | "I want to take the next step." |

**Rotation.** Count days from the profile's rotation start date (day 0). Even days: Insight, Mindset, Proof. Odd days: Authority, Connection, Transition. If no start date is set, use today as day 0 and write it into the profile.

## Facts

Use **only** the profile's proof facts, notable projects, origin story and site. What their DM leads commonly say (from the dashboard's triage notes, never naming anyone) is great Insight and Mindset material. No invented clients, numbers, quotes or stories. A detail you don't have becomes `[PLACEHOLDER: what's needed]`, one per post at most. Prefer posts that need none.

## Style

- Hook first line. Short, specific, makes them click "see more".
- One idea per line, lots of white space, paragraphs of 1 to 3 lines.
- Use at least one move from `style-notes.md` per post, and name it in the post's `angle`.
- End with a question, a soft invite or a P.S.
- 80 to 220 words (a 2-line Connection post now and then is fine). 0 to 2 hashtags. A few emojis at most.
- **No em dashes.** Check every post for "—" and rewrite.
- Run every draft through the checklist at the end of `style-notes.md`.

## Avoid repeats

Read the archive first. Don't reuse a hook, angle or example from the last 14 days. Vary formats within a pillar.

## Saving to the dashboard

The dashboard slug is in the profile. Posts live in `datasets/posts`, a JSON file of rows:

```
{"date": "YYYY-MM-DD", "slot": 1, "pillar": "Insight", "hook": "first line", "angle": "the move it borrows, and the idea", "body": "full post text with \n line breaks"}
```

1. `db_get` `datasets/posts`, then `read_asset` the `/_blob/<id>` in its `source.url` for the current rows (none: start from `[]`).
2. If today's date (local) already has rows, stop. Don't double up.
3. Write 3 rows for today, slots 1 to 3, in rotation order.
4. Append them to the existing rows (keep every old row: that's the archive). Write the JSON to a temp file, `upload_asset` it, then `db_write` `update` on `datasets/posts` with `ifVersion`, the new `source.url` and `source.name`, and `updated: {at: <now ISO>, by: "Claude"}`.
5. Reply with 3 lines: pillar and hook for each.

If a tool you need isn't available, stop and say which one. Don't work around it.
