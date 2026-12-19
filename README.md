# Context Cowboy

A skill that reads through your AI chats (and pasted or exported transcripts) and writes them up as one clear report — what was decided, what got built, and what's still open. Use it when you want to pull one or more conversations into a single write-up instead of rereading them all.

## Example

**The chat I gave it** (made-up, no personal info):

> **Me:** locking the hootenanny for the 3rd sat in sept, backyard, garage if it rains
>
> **Assistant:** Got it. Want me to track the open stuff — sound, food, parking?
>
> **Me:** yeah. marcus has a PA but idk if its loud enough for 40 ppl. doing a potluck w a signup sheet. parking still a mess, neighbors were grumpy last year
>
> **Assistant:** Could rent a 500W speaker as a backup if the PA's short. For parking, carpool or reserve the church lot?
>
> **Me:** maybe on the speaker, havent decided. dunno on parking yet

**What it produced:**

> - **Decided:** date, venue, and garage rain plan; potluck with a signup sheet.
> - **Proposed, not decided:** rent a 500W speaker; parking options (carpool or church lot).
> - **Still open:** whether the PA covers 40 people, and which parking plan to use.

## Install

**Claude Code:** copy the `context-cowboy` folder (it holds `SKILL.md` and a `references/` folder) into `~/.claude/skills/`, then restart Claude Code once. Call it with `/context-cowboy`, or just ask for a report from your chats.

Any tool that reads the same `SKILL.md` format can use the same folder.
