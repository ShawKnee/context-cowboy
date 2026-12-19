# Context Cowboy

A skill that digs through your scattered AI conversations (chats, pasted transcripts, session logs) and writes them up as one professional report, so you can see what was decided, what got built, and what's still open. Use it when you say things like "pull everything we did on X into a report" or "go through my chats about Y and write it up."

## What makes it different from "summarize this chat"

- It separates what you **decided** from what the assistant only **suggested**. A suggestion you reacted well to is reported as a proposal, not a decision.
- It sweeps wide before writing: several searches, not one, and it lists any gaps it couldn't close.
- It picks the report shape from the evidence (project status, decision log, SOP) and leaves out sections with nothing real in them.
- It names the sources it mined, so you can check the work.

## Example

**Input.** A made-up exchange (no personal data), both sides shown, typos left in — so you can see the skill read an actual back-and-forth and tell the host's decisions apart from the assistant's suggestions.

> **Me:** ok were locking in the hootenanny for the 3rd saturday in sept, backyard, rain plan is the garage
>
> **Assistant:** Got it — third Saturday in September, backyard, garage if it rains. Want me to keep track of the open logistics (sound, food, parking) as they come up?
>
> **Me:** yeah. marcus said hed bring the PA but idk if its loud enough for like 40 ppl
>
> **Assistant:** For ~40 people outdoors a small PA can come up short. You could rent a 500W powered speaker for the day as a backup — want me to look at options?
>
> **Me:** maybe, havent decided. potluck not catered, im doing a signup sheet so we dont end up w 9 potato salads
>
> **Assistant:** A signup sheet split by category (mains, sides, dessert, drinks) keeps the potato salads down. I can draft one.
>
> **Me:** got the string lights up n tested, 2 strands reach the deck. need 1 more for the fence. still no idea on parking, neighbors were grumpy last year
>
> **Assistant:** Parking's worth settling early after last year. A few options: ask guests to carpool, reserve the church lot two blocks over, or give the neighbors a heads-up in advance. Which do you want to go with?
>
> **Me:** dunno yet

**Output.** The report the skill produces from the exchange above — nothing added that the conversation doesn't support:

> ### Summary
> The backyard "hootenanny" is locked for the third Saturday in September, garage as the rain plan, and food is settled as a potluck with a signup sheet. Two things are still open: whether the borrowed PA covers the crowd, and parking, which caused friction with neighbors last year.
>
> ### Current state
> | Item | Status | Notes |
> | --- | --- | --- |
> | Date & venue | Decided | Third Saturday in September, backyard; garage is the rain plan |
> | Food | Decided | Potluck with a category signup sheet (mains / sides / dessert / drinks) |
> | String lights | Partly done | Two strands up and tested; one more needed for the fence |
> | Sound / PA | Open | Marcus offered his PA; unsure it covers ~40 people |
> | Parking | Open | No plan yet; neighbors were unhappy last year |
>
> ### Decisions (made by the host)
> - Date, venue, and rain plan are set.
> - Food will be a potluck with a signup sheet.
>
> ### Proposed, not decided (assistant's ideas, not yet taken up)
> - Rent a 500W powered speaker as a sound backup — host said "maybe, havent decided."
> - Parking options raised (carpool, reserve the church lot, or notify neighbors) — none chosen yet.
>
> ### Open questions
> - Will Marcus's PA cover ~40 people, or is the rental needed?
> - Which parking option will the host pursue?

## Install

**Claude Code:** copy the `context-cowboy` folder (it holds `SKILL.md` and a `references/` folder) into `~/.claude/skills/`, then restart Claude Code once. Call it with `/context-cowboy`, or just ask for a report from your chats and it should load on its own.

Other tools that read the same `SKILL.md` format can use the same folder.

## Files

- `context-cowboy/SKILL.md`: the skill
- `context-cowboy/references/report-structure.md`: the report sections and quality checklist the skill points to
