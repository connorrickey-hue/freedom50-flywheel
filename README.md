# Freedom50 Client Flywheel (Claude plugin)

The Client Flywheel turns LinkedIn into booked calls for your video business:

- **flywheel-setup**: a one-time interview. It writes your profile, builds your live dashboard and schedules your daily posts.
- **flywheel-triage**: say "triage dripify". Claude checks every reply, tags leads, writes two-part reply drafts in the Flywheel style, updates your dashboard, and sends only what you approve.
- **flywheel-daily-posts**: 3 LinkedIn post drafts every morning from the IMPACT framework (Insight, Mindset, Proof, Authority, Connection, Transition), with an archive on your dashboard.

## What you need
- A Claude plan with the Claude desktop app (for the dashboard and the morning schedule)
- Dripify on the Advanced plan, added to Claude as a custom connector with your Dripify API key (step 1 of [STUDENT-INSTALL.md](STUDENT-INSTALL.md))
- Optional: Claude in Chrome, as a backup way to read your inbox

## Install
Full step-by-step guide: [STUDENT-INSTALL.md](STUDENT-INSTALL.md).

In the Claude desktop app's Code tab, run these two commands:

    /plugin marketplace add connorrickey-hue/freedom50-flywheel
    /plugin install client-flywheel@freedom50

Then say: **"set up my flywheel"**.

## Where your stuff lives
- `~/.claude/client-flywheel/profile.md`: your business, niche, campaigns, proof and voice. Every skill reads it.
- `~/.claude/client-flywheel/examples/`: LinkedIn posts you love. The daily posts copy their style.
- `~/.claude/client-flywheel/learnings.md`: feedback you give Claude, remembered for next time.

Nothing is ever posted to LinkedIn for you, and no DM is sent without your OK.
