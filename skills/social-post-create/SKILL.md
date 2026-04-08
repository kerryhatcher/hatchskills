---
name: social-post-create
description: Create social media post series from topics and source material using an agent team. Takes topics, source locations, date range, and daily composition. Researches sources, plans the series arc, writes posts, and self-reviews against campaign guidelines and AI-detection standards. Use when asked to create, write, draft, or generate social media posts, campaign posts, or a post series.
allowed-tools: Bash(find:*) Bash(wc:*) Bash(ls:*) Bash(date:*) Read Edit Write Glob Grep Agent WebSearch WebFetch
---

# Social Media Post Creator

Agent-team pipeline that researches topics, plans a series arc, writes posts, and self-reviews them before delivery. Produces dated folders of publication-ready markdown posts.

## Step 0: Gather parameters from the user

Collect the following. If not provided, ask before proceeding:

| Parameter | Required | Example |
|-----------|----------|---------|
| **Topics** | Yes | `"school vouchers, literacy funding, property tax caps"` |
| **Source location** | Yes | `/path/to/sources/` (local directory with research files) |
| **Output location** | Yes | `/path/to/posts/` (where dated folders will be created) |
| **Start date** | Yes | `2026-04-22` or `"tomorrow"` |
| **Duration** | Yes | Number of days OR an end date |
| **Daily composition** | Yes | See composition options below |
| **Candidate info** | If not in existing posts | Name, office, election date |

### Daily composition options

The user specifies one of these patterns (or a custom one):

- **`3-per-topic`** (default): 3 posts per day, all on a single topic. Post 1 = teaser (~200 words), Post 2 = policy detail (~350 words), Post 3 = deep dive/action (~300 words)
- **`4-multi-topic`**: 4 posts per day across 2 topics. Posts 1-2 cover topic A, Posts 3-4 cover topic B
- **`2-per-topic`**: 2 posts per day. Post 1 = overview (~300 words), Post 2 = action/CTA (~250 words)
- **`single`**: 1 substantial post per day (~400 words)
- **Custom**: The user describes their own structure

If topics outnumber available days, ask the user to prioritize or combine topics. If days outnumber topics, suggest follow-up angles or recap posts.

## Step 1: Load reference materials

Read both reference documents:

- [Post Guidelines](references/post-guidelines.md) — campaign rules, fact-check tiers, legal compliance, writing standards, frontmatter format, pre-publish checklist
- [AI Writing Guide](references/ai-writing-guide.md) — avoiding AI-detectable patterns

Extract and hold in context:
- The complete banned words and phrases lists
- The writing voice description
- The frontmatter template
- The source tier definitions
- The key verified figures table (for fact-checking during writing)
- The campaign disclaimer text
- The pre-publish checklist

## Step 2: Dispatch the Research Agent

Launch an agent to gather source material for all topics.

### Research Agent

Prompt must include: the full topic list, the source location path, and instructions to search both local files and the web.

Instructions:
- Read every file in the source location directory. For each file, extract: key claims, statistics, bill numbers, proper names, dollar figures, and dates
- For each topic, compile a research brief containing:
  - **Verified facts**: claims that can be attributed to a specific source document, with the source file path
  - **Key figures**: dollar amounts, percentages, enrollment numbers, dates — each with its source
  - **Bill tracking**: bill number, title, status (passed/failed/pending), key provisions
  - **Proper names**: legislators, schools, organizations — verified spellings
  - **Quotes**: any direct quotes from public officials, pinned to meeting/date
  - **Open questions**: facts that couldn't be verified from available sources
- Search the web for each topic to find:
  - Recent news coverage (last 30 days) not already in the source files
  - Official government sources for bill text and status
  - Any counter-arguments or opposing positions that posts should preempt
- Output: one structured research brief per topic, plus a combined "Key Figures" reference table

## Step 3: Dispatch the Series Planner Agent

After research completes, launch an agent to plan the series structure.

### Series Planner Agent

Prompt must include: all research briefs from Step 2, the daily composition pattern, the date range, and the topic list.

Instructions:
- Assign topics to days based on:
  - Logical narrative flow (build from context-setting to specific policy to action)
  - News peg timing (if a bill has an upcoming deadline, schedule that topic to land before it)
  - Variety (don't stack similar topics on consecutive days)
- For each day, define:
  - The day's topic title (compelling, specific, not generic)
  - Post types and their focus within the topic (per the composition pattern)
  - The key claim or stat that anchors each post
  - The position to take (what does the candidate think?)
  - The CTA for the day's final post
  - Which source files support each post
- Plan the narrative arc across the full series:
  - Day 1 should set context and hook the audience
  - Middle days go deep on individual issues
  - Final day should tie threads together and drive election-day action
- Flag any day where source material seems thin and more research may be needed
- Output: a structured series plan as a markdown document

## Step 4: User checkpoint

Present the series plan to the user for approval before writing. Show:

```
## Series Plan: [Start Date] – [End Date]

| Day | Date | Topic | Post 1 | Post 2 | Post 3 | Key Stat |
|-----|------|-------|--------|--------|--------|----------|

### Narrative arc
[Brief description of how the series builds]

### Source coverage
[Which topics have strong sourcing vs. thin sourcing]
```

Wait for user approval. They may:
- Approve as-is
- Reorder topics
- Swap a topic out
- Adjust the composition for specific days
- Ask for more research on a thin topic

Do not proceed to writing until the user confirms the plan.

## Step 5: Dispatch the Writing Team

Launch **one writing agent per day** in parallel (up to 5 concurrent; batch remaining days after each wave completes). Each agent writes all posts for its assigned day.

### Writing Agent (one per day)

Prompt must include:
- That day's plan from Step 3 (topic, post types, key stats, position, CTA, source files)
- The research brief for that day's topic
- The FULL banned words and phrases lists
- The voice description from the post guidelines
- The frontmatter template
- The campaign disclaimer
- One example post from existing posts (if available in the output directory) so the agent matches the established style

Instructions for each post:
- Start with the frontmatter block:
  ```yaml
  ---
  day: [number]
  date: [YYYY-MM-DD]
  topic: "[Day title]"
  bills: ["SB XX", "HB XX"]
  post_type: [teaser | overview | policy_detail | deep_dive | action]
  candidate: [name]
  office: [office]
  election_date: [date]
  status: draft
  word_count: [actual count of Copy-Paste Ready section only]
  ---
  ```
- Write a heading: `# Day N — [Topic Short Name] — Post X of Y`
- Write `## Copy-Paste Ready` followed by the post body
- **Voice rules** (enforce strictly):
  - Use contractions: don't, can't, it's, won't, we're
  - Start sentences with And, But, So, Because
  - Mix sentence lengths aggressively: a 3-word sentence, then 30 words, then a fragment
  - Take clear positions — no "there are various perspectives"
  - Show the math first, then the opinion, and label which is which
  - Address the reader directly: you, your, ask yourself
  - Read the draft aloud mentally — if it sounds monotone, restructure
- **Banned vocabulary** (zero tolerance):
  - Words: delve, tapestry, landscape, multifaceted, nuanced, robust, leverage, utilize, seamless, foster, pivotal, paramount, holistic, innovative, streamline, transformative, moreover, furthermore, additionally, nevertheless, consequently, accordingly
  - Phrases: "It's important to note that," "In today's rapidly evolving," "cannot be overstated," "embark on a journey," "It's not just X, it's Y"
  - No em dashes (—). Use periods, commas, or semicolons instead.
  - No "stakeholders" — say families, parents, the community, Bibb residents
- **Formatting rules**:
  - End the Copy-Paste Ready section with hashtags (core: `#BibbBOE #Post7 #Hatcher2026` plus topic-specific tags)
  - Add campaign disclaimer on its own line: `Paid for by Committee to Elect Kerry Hatcher`
  - Add `---` divider then `## Sources` section listing all source files used (relative paths for local, full URLs for web)
- **Word count targets** (for Copy-Paste Ready section only, excluding hashtags/disclaimer/sources):
  - teaser: ~200 words
  - overview: ~300 words
  - policy_detail: ~350 words
  - deep_dive: ~300 words
  - action: ~300 words
- After writing, update the `word_count` frontmatter field with the actual count
- Include election dates (early voting April 27, Election Day May 19) in at least one post per day
- Every factual claim must trace to a source in the Sources section. No unsourced statistics.
- Do NOT end posts with filler like "More later today" or "Full breakdown coming this afternoon" — each post stands alone

Output: the complete markdown content for each post file for that day.

## Step 6: Write files to disk

After each writing agent completes:

1. Create the dated folder: `[output_location]/[Month]_[Day]/` (e.g., `April_22/`)
2. Write each post as `post_1.md`, `post_2.md`, etc.
3. Report progress to the user: "Day N written: [topic] — 3 posts"

## Step 7: Self-review pass

After all days are written, launch three review agents in parallel for a quality gate:

### AI-Detection Scanner

Scan every post for:
- Any banned word or phrase (list them all)
- Em dashes
- 3+ consecutive sentences within 5 words of each other in length
- Latinate words with simpler alternatives
- Formulaic paragraph structures

### Fact Consistency Checker

Cross-reference every post against the research briefs:
- Flag any number that doesn't match a source
- Flag any bill number/name mismatch
- Flag any claim not traced to the Sources section
- Verify the disclaimer is present on every post

### Voice Spot-Check

Read 1 post per day (randomly selected) for:
- Does it sound like the candidate's voice?
- Are positions clear?
- Is sentence length varied?
- Would you want to keep reading after the first two lines?

## Step 8: Fix and deliver

Compile all self-review findings. For each flagged issue:
- If it's a banned word, em dash, or missing disclaimer: fix it automatically in the file
- If it's a factual concern or voice issue: list it for the user

Present the delivery summary:

```
## Post Series Complete

**Created:** [N] days × [M] posts = [total] posts
**Output:** [output_location]
**Date range:** [start] – [end]

### Auto-fixed
- [count] banned words replaced
- [count] em dashes replaced
- [count] missing disclaimers added

### Needs your review
| Day | Post | Issue | Details |
|-----|------|-------|---------|

### Series overview
| Day | Date | Topic | Post Types | Words |
|-----|------|-------|------------|-------|
```

Also write two supporting files to the output directory:
- `_research_notes.md` — the combined research briefs from Step 2
- `_series_plan.md` — the approved series plan from Step 4

Remind the user they can run the `social-post-review` skill on the output directory for a deeper multi-agent review pass.
