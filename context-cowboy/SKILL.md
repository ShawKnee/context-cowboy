---
name: context-cowboy
description: Mine conversation threads (past Claude chats, pasted or exported transcripts, Codex and other AI session logs, email/Slack threads) and turn what's in them into a thorough, professional, document-style report. Use this whenever the user asks to summarize, consolidate, audit, document, or write up what was discussed or built across one or more conversations, even if they only say things like "pull everything we did on X into a report", "what's the full history of this project", "go through my chats about Y and write it up", "turn these threads into an SOP/spec/status report", or "make a decision log from our conversations". Also use for recurring or scheduled report runs over conversation history.
---

# Context Cowboy

Turn scattered conversation threads into one authoritative, professional document. People talk through a project across dozens of chats, and the real state of it (what was decided, what was built, what's still open) lives nowhere in one place. This skill digs it out and writes it up so a reader who never saw the threads can act on it.

## Why the process matters

Conversations are messy evidence. Ideas get floated and dropped, an assistant suggests something and the person never adopts it, a bug gets fixed three chats later, early plans are superseded. A report that treats every sentence as fact is confidently wrong. A report that only skims the first search hit misses most of the story. So the work has two halves: a wide, honest sweep of the sources, then careful synthesis that separates what was decided from what was merely said.

## Step 1: Pin down the scope (briefly)

Work out three things from the request. Only ask if the answer isn't recoverable from the request or the context; when you do ask, ask once and keep it short.

- **Subject**: the project, topic, or time window to mine.
- **Sources**: past Claude chats, files the person attached or pointed to, session logs on their computer, connected apps. Default to everything that plausibly holds the subject.
- **Audience and purpose**: who reads it and what they do with it (their own records, a teammate, a customer, a hiring manager). This sets tone and depth. If unstated, write for a capable reader who wasn't there.

If the person is clearly away or this is a scheduled run, take the most reasonable reading, say which one at the top of the report, and carry on.

## Step 2: Sweep the sources widely

Do a genuinely wide sweep. Checking one or two searches and calling it thorough is the most common failure here; a report is only as complete as the evidence behind it.

**Past Claude chats** (conversation_search, recent_chats, read_conversation):
- Run several searches with different content words: the project name, its components, tools and part names, error messages, nicknames. Chats about one project rarely share one vocabulary.
- Use recent_chats with time windows when the anchor is "last week" or "everything from the fall", and paginate as the tool allows.
- For each relevant hit, open the chat once at the hit's page_token. Read a second page only when something essential is cut off at the edge. Reading every page of every chat is slow and rarely adds anything.
- Keep a running source list as you go: chat title or URL, rough date, what it contributed. The report cites these.

**Files the person provides** (transcripts, JSON/markdown/txt exports, PDFs, docx):
- Read the actual file rather than assuming its structure. Chat exports vary: look at the first records before writing a parser.
- For big files or many files, write a short script to extract and normalize messages (speaker, timestamp, text) into one working file, then work from that. Don't paste huge transcripts into the conversation.
- Treat attachments as originals: work on copies.

**Session logs from other AI tools** (Codex sessions, similar):
- These live on the person's computer. If the device bridge is available, list the folder, stage the files, and parse them in the workspace. If no folder is connected, request access to the specific folder once with a clear reason, or ask the person to add it.
- Session folders are often named by date or a random id, which says nothing about content. Identify sessions by skimming their opening messages and file contents, not by folder name.

**Pasted text and other AI tools' exports** (Gemini, ChatGPT):
- Treat pasted text and .txt exports as full sources. Speaker labels may be missing or odd, so work out who said what before attributing decisions.
- Share links (for example chatgpt.com/share) are often client-rendered and unreadable by fetch. Don't work around it: say the link couldn't be read and ask for the text pasted or exported.
- Claims made by another AI that you can't verify stay marked as unverified in the report.

**Existing reports on the same subject**: before writing a new one, check for earlier reports or docs on the subject. If they exist, compare them, reconcile conflicts (counts, dates, who graded or decided what), and update the existing doc in place rather than creating a second one. List each discrepancy and how it was resolved.

**Connected apps** (Slack, email, Drive): search the registry/connectors for the one that fits and use it; carry on with the other sources if none is connected.

Stop sweeping when new searches stop surfacing new facts, not after a fixed count. If you stop with known gaps (a source you couldn't reach, a period with no data), say so in the report.

## Step 3: Extract and classify the evidence

Build a working notes file (for example `notes.md` in the workspace) as you read. For each meaningful item, record what it is, where it came from, and its status. Use these categories because they map straight onto a good report:

- **Decisions**: the person explicitly chose or committed to something.
- **Built / done**: work completed, with specifics (files, parts, versions, settings).
- **Open items**: unresolved questions, blockers, things started and not finished.
- **Rejected or abandoned**: approaches tried and dropped, with the reason. These save the reader from repeating dead ends.
- **Facts and specs**: dimensions, materials, parameters, commands, configurations, numbers.
- **Procedures**: repeatable steps that emerged.
- **Ideas parked**: discussed but never acted on.

**Provenance rules** (these keep the report honest):
- Attribute by speaker. A decision requires the person actually stating or accepting it. Something the assistant suggested and the person merely reacted well to is a suggestion, and the report says so ("proposed", not "decided").
- Brainstorms and hypotheticals stay hypothetical.
- When threads conflict, the later one usually wins, but say so explicitly rather than silently picking. If two sources genuinely disagree and you can't tell which is current, flag it as an open question.
- Do not invent specifics to make a section feel complete. If a number, date, or name isn't in the evidence, leave it out or mark it unknown.
- Dates: use them when the source gives them, and present the story in logical order. Name things for what they are, not by when they were discussed.

## Step 4: Choose the report shape

Pick the structure from what the evidence actually contains, mixing in sections as needed. A single mining job often covers several report types at once, so don't force one template. Common shapes:

- **Project history and status**: where things stand, the arc of how it got there, what's built, what's open.
- **Topic deep-dive**: everything known about a subject, organized by theme.
- **Decision and action log**: decisions with rationale, open questions, next steps with owners if known.
- **Technical write-up or SOP**: procedures, specs, configurations, troubleshooting, written so someone can follow them cold.

Read `references/report-structure.md` for the full section set, the order that works, and the quality checklist. Use only the sections the evidence supports; an empty section is worse than no section.

## Step 5: Write it like a professional document

The reader wasn't in the conversations and shouldn't need to be. Lead with the conclusion, then support it.

- Open with an executive summary: what this report covers, the current state, and the three to five things the reader most needs to know or do.
- Write in clear, confident prose with specifics. Use tables for specs, comparisons, decision logs, and action items, where the reader will scan. Use numbered steps for procedures.
- Strip conversational debris: no "as we discussed", no chat-style hedging, no meta-commentary about the process. The document stands on its own.
- Keep the person's own terminology for their parts, tools, and project names so it reads as theirs.
- Include a short "Sources and method" section listing which threads or files were mined (title and link where available) and any gaps. It lets the reader verify and lets a future run extend the report.
- Name the document for what it is about ("Hydraulic Lift Table Build: Project History and Open Items"), never for the date it was produced.

Don't quote long passages from third-party sources found along the way; summarize them. Quoting the person's own words from their chats is fine in short pieces when the exact wording matters.

## Step 6: Deliver

Call the artifact tool's list_types first. When a Docs type is listed, create the report from it (the person asked for a document they'll keep, edit, and share, and the Docs artifact exports to Word or PDF from there). Create it early with title and outline, then fill it section by section as material is ready, following the type's own instructions. Revisions go into the same doc, not a new one. If the person names another format (a .docx, a PDF), build that instead with the matching skill and send the file. If no artifact tool exists, build a .docx and send it.

Finish with a short message: what the report covers, the two or three most important findings, and any gaps you couldn't close. Don't recap the steps.

## Step 7: Check before delivering

Reread the finished report against the notes. Every decision should trace to something the person said. Every spec and number should match its source. The executive summary should agree with the body. Tables should render cleanly. Confirm that nothing was presented as decided that was only suggested.

## Sensitive material

Conversations mix in personal details (health, money, family, legal matters). Include only what the report's purpose needs. If a thread is tangential and personal, leave it out rather than dragging it into a professional document, unless the person asked for it. Never include credentials, account numbers, or ID numbers that turn up in threads; refer to them generically.

## Repeat and autonomous runs

If the person wants this to run on a schedule or as an agent, the report must be extendable: keep the "Sources and method" section precise (what was mined, up to what point), and on later runs mine only new threads, then update the existing report instead of starting over. Say in the summary what changed since the last version. Use the session's scheduling tools to set up recurrence, and describe it to the person as a scheduled task.
