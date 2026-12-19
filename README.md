# Context Cowboy

A skill that digs through your scattered AI conversations (chats, pasted transcripts, session logs) and writes them up as one professional report, so you can see what was decided, what got built, and what's still open. Use it when you say things like "pull everything we did on X into a report" or "go through my chats about Y and write it up."

## What makes it different from "summarize this chat"

- It separates what you **decided** from what the assistant only **suggested**. A suggestion you reacted well to is reported as a proposal, not a decision.
- It sweeps wide before writing: several searches, not one, and it lists any gaps it couldn't close.
- It picks the report shape from the evidence (project status, decision log, SOP) and leaves out sections with nothing real in them.
- It names the sources it mined, so you can check the work.

## Example

**Input.** The first 30 turns of one real chat about a fabrication-software side project. Typos left in. The assistant's replies are left out here for length, but the skill reads them too.

> **Me:** what should forge draft b doing better what stuck out to you.. becauese im gpt through browser so i can edit it
>
> **Me:** it was jus supposed to b a logo it spit out this
>
> **Me:** haha i didnt notice i jus copied and shared *(after the assistant caught "DESION" in a tagline)*
>
> **Me:** i do have a gpt model that is set up for it jus doesnt have much run or usage jus us testing it out that one night it defintiely could b a thing id think for sure
>
> **Me:** my dad runs apire for 3d relief cutting and it gave him step b y step walkthrough on all the settings
>
> **Me:** jus uplaod image itll prolly tell you to gray scale it but i can give u all the digits and info

**Output.** An excerpt of the report this input produces, in the skill's format:

> ### Executive summary
> Forge Draft is a GPT-based fabrication assistant that exists and works in a small way, but has seen little use. In the one test described, it walked a family member through the settings for 3D relief cutting in Aspire from an uploaded image. A logo and marketing flyer for it were generated in the same session. No product decisions were made in this excerpt.
>
> ### Current state
> | Item | Status | Notes |
> | --- | --- | --- |
> | Forge Draft GPT | Built, lightly used | Tested for one night; little usage since |
> | Aspire walkthrough | Worked in the test | Upload an image, get step-by-step settings; may suggest grayscale first |
> | Logo | Done | A typo ("DESION") in the tagline was caught in review and fixed in the next version |
> | Marketing flyer | Near-ready | Layout was tightened with a revised prompt; hero text size, preview labels and icon consistency still to adjust |
>
> ### Decisions
> None stated. The assistant proposed expanding the tool to produce the files themselves (toolpaths, cut lists, G-code) rather than only explaining steps. That is a **proposal**, not a decision.
>
> ### Open questions
> - What is the first thing a new user does when opening it? (Asked, not answered in this excerpt.)
> - Does it cover software other than Aspire? (Asked, not directly answered.)

## Install

**Claude Code:** copy the `context-cowboy` folder (it holds `SKILL.md` and a `references/` folder) into `~/.claude/skills/`, then restart Claude Code once. Call it with `/context-cowboy`, or just ask for a report from your chats and it should load on its own.

Other tools that read the same `SKILL.md` format can use the same folder.

## Files

- `context-cowboy/SKILL.md`: the skill
- `context-cowboy/references/report-structure.md`: the report sections and quality checklist the skill points to
