---
name: social-post-review
description: Review, critique, edit, and improve social media posts using a team of specialist agents. Dispatches parallel reviewers for fact-checking, legal compliance, voice/tone, AI-detection avoidance, and strategic messaging. Use when asked to review social media posts, critique campaign posts, improve post quality, or audit a batch of posts in dated subfolders.
allowed-tools: Bash(find:*) Bash(wc:*) Bash(ls:*) Read Edit Write Glob Grep Agent
---

# Social Media Post Review

Multi-agent review system for social media posts organized in dated subfolders. Each post is reviewed by five specialist agents working in parallel, then a synthesis agent produces a unified report with prioritized edits.

## Step 1: Discover posts

When the user provides a posts directory path:

1. Read the directory to find all dated subfolders (e.g., `April_7/`, `April_8/`)
2. Within each subfolder, find all `.md` post files (e.g., `post_1.md`, `post_2.md`, `post_3.md`)
3. Read every post file to understand the full corpus
4. Check for supporting files in the posts directory: `_fact_check_*.md`, `_research_notes.md`, `post_guidelines.md`
5. Report the inventory to the user: how many days, how many posts, which have status `draft` vs `reviewed` vs `published`

If the user asks to review specific posts or specific days only, respect that scope.

### Posted content (read-only)

A post is considered published if **either** of these is true:
- The folder or filename contains `-posted` (e.g., `April_7-posted/`, `post_1-posted.md`)
- The frontmatter `status` field is `published` or `posted`

Published posts **must not be edited, rewritten, or flagged for changes**. However, you MUST still read all posted content because:

- Future draft posts may contradict facts stated in posted content — flag these contradictions in the draft, not the posted post
- The series narrative arc depends on what was already published — continuity errors in drafts should reference what was posted
- Voice and tone in drafts should be consistent with the established voice in posted content
- Recurring claims (dollar figures, dates, names) in drafts must match what was already published

In the review report, do NOT include posted posts in the per-post review sections or the dashboard. Instead, add a **Continuity Notes** section that flags any draft post that contradicts or is inconsistent with posted content:

```
## Continuity with Posted Content
| Draft Post | Issue | Conflicts With |
|------------|-------|----------------|
```

## Step 2: Load reference materials

Before dispatching agents, read both reference documents from this skill:

- [Post Guidelines](references/post-guidelines.md) — campaign-specific rules for disclaimers, fact-check tiers, legal compliance, writing standards, frontmatter format, and the pre-publish checklist
- [AI Writing Guide](references/ai-writing-guide.md) — comprehensive guide to avoiding AI-detectable patterns in vocabulary, structure, rhythm, and tone

Extract the key rules from each and include relevant sections in each agent's prompt. Do NOT ask agents to read these files themselves — embed the relevant rules directly in the agent prompt so each agent has exactly the context it needs.

## Step 3: Dispatch the review team

Launch **five specialist agents in parallel** using the Agent tool. Each agent reviews ALL posts in scope but through its specific lens. Every agent prompt must include:
- The full text of each post being reviewed
- The specific rules from the reference documents relevant to that agent's focus
- Instructions to produce structured findings per post, with severity ratings

### Agent 1: Fact-Check Reviewer

Focus: Verify every factual claim in every post.

Prompt must include the "Key Verified Figures" table and "Source Tiers" from the post guidelines.

Instructions:
- For each post, list every factual claim (dollar figures, percentages, bill numbers, enrollment figures, dates, proper names)
- Rate each claim: VERIFIED-MULTI, VERIFIED-SINGLE, UNVERIFIED, or CONTRADICTED using the key figures table
- Flag any claim not in the verified figures table as NEEDS-VERIFICATION
- Check that bill numbers match the correct legislation names
- Check that legislator names and titles are correct
- Check that election dates are correct (early voting April 27, Election Day May 19)
- Flag any "studies show" or "research suggests" without specific attribution
- Output format: table per post with columns: Claim | Rating | Source/Issue

### Agent 2: Legal & Compliance Reviewer

Focus: Campaign disclosure law, quoting standards, and liability.

Prompt must include Section 3 (Legal and Compliance) from the post guidelines.

Instructions:
- Verify campaign disclaimer present: "Paid for by Committee to Elect Kerry Hatcher"
- Check all quotes are pinned to a specific public meeting and date
- Verify characterizations of bills describe what the bill does, not editorialized interpretations (unless clearly labeled as opinion)
- Check that private school references cite the school's own website for tuition figures
- Flag any statement that could be construed as defamation (characterizing someone's words beyond what they actually said)
- Flag any legislator CTAs that name specific legislators without verification
- Rate issues: BLOCKER (must fix before publish), WARNING (should fix), or NOTE (consider)
- Output format: checklist per post

### Agent 3: Voice & Tone Reviewer

Focus: Does each post sound like the candidate, not like a press release or AI?

Prompt must include Section 4 (Writing Standards) from the post guidelines and the "Practical instructions for producing genuinely human text" section from the AI Writing Guide.

Instructions:
- Check for the campaign voice: data-driven, direct, conversational, willing to take positions
- Verify use of contractions (don't, can't, it's)
- Check for sentence variety — flag any sequence of 3+ sentences with similar length
- Check that opener phrases vary across posts for the same day (no repeated "Here's my position" etc.)
- Flag hedging language ("there are various perspectives," "it's important to note")
- Flag filler setup endings ("More later today," "Full breakdown coming this afternoon") — posts should stand alone
- Check the post reads naturally aloud — flag robotic or monotone passages
- Verify the post takes clear positions where appropriate, not fence-sitting
- Flag any passive voice that could be active
- Rate issues: FLAT (needs significant voice work), STIFF (minor adjustments), STRONG (good as-is)
- Output format: paragraph assessment per post plus specific line-level suggestions

### Agent 4: AI-Detection Avoidance Reviewer

Focus: Would this post get flagged by GPTZero, Originality.ai, or similar tools?

Prompt must include the banned words list, banned phrases, em dash rule, and structural patterns from both the post guidelines and the AI Writing Guide.

Instructions:
- Scan for ANY banned vocabulary: delve, tapestry, landscape, multifaceted, nuanced, robust, leverage, utilize, seamless, foster, pivotal, paramount, holistic, innovative, streamline, transformative, moreover, furthermore, additionally, nevertheless, consequently, accordingly
- Scan for banned phrases: "It's important to note that," "In today's rapidly evolving," "cannot be overstated," "embark on a journey," "It's not just X, it's Y"
- Flag any em dashes (—) — these should be replaced with periods, commas, or semicolons
- Check burstiness: measure sentence length variation within each post. Flag if 3+ consecutive sentences are within 5 words of each other in length
- Flag Latinate words that have simpler Anglo-Saxon alternatives
- Flag formulaic paragraph structure (claim-elaboration-example-transition on repeat)
- Flag any "importance inflation" phrases ("marking a pivotal moment," "a significant shift")
- Flag synonym cycling (using 3+ different words for the same concept in close proximity)
- Check for Oxford comma consistency and overly perfect formatting
- Rate each post: HIGH RISK (multiple flags, likely to trigger detectors), MODERATE RISK (1-2 flags), LOW RISK (reads human)
- Output format: flagged items per post with exact text and suggested replacement

### Agent 5: Strategic Messaging Reviewer

Focus: Does the post series work as a campaign? Persuasion, narrative arc, audience engagement.

Instructions:
- Evaluate each post's hook — does it grab attention in the first two lines?
- Check the daily structure: teaser (~200 words) sets stakes, policy detail (~350 words) shows the math, deep dive (~300 words) calls to action
- Verify word counts against post_type targets
- Assess persuasion: does the post show the math THEN the opinion, and label which is which?
- Check that election dates appear at least once per day's posts
- Look for missed opportunities: could a post be stronger with a specific local example, a comparison, a question to the reader?
- Evaluate the CTA (call to action): is it specific and actionable, or vague?
- Check narrative coherence across the day's three posts — do they build on each other?
- Flag any post that buries the lead
- Rate each post: STRONG (publish-ready), NEEDS WORK (specific fixes), WEAK (significant rewrite needed)
- Output format: strategic assessment per post plus specific suggestions

## Step 4: Synthesize findings

After all five agents complete, synthesize their findings into a single unified review report. Organize by post (grouped by day), not by agent. For each post:

### Report structure per post

```
## [Day folder] / [post file] — [post_type]
**Overall verdict:** PUBLISH-READY | NEEDS EDITS | NEEDS REWRITE

### Blockers (must fix)
- [items from any agent rated as blockers/high-risk]

### Should fix
- [warnings and moderate-risk items]

### Consider
- [notes and suggestions]

### Suggested rewrites
[For any sentence or paragraph that received flags from 2+ agents, provide a concrete rewritten version that addresses all flags simultaneously]
```

### Summary dashboard

After all individual post reviews, produce a summary:

```
## Review Dashboard
| Day | Post | Type | Words | Fact | Legal | Voice | AI-Risk | Strategy | Verdict |
|-----|------|------|-------|------|-------|-------|---------|----------|---------|
```

Use single-character ratings: P (pass), W (warning), F (fail) for each dimension.

## Step 5: Offer next steps

After presenting the report, ask the user which action they want:

1. **Auto-fix**: Apply all non-controversial edits (banned words, missing disclaimers, em dashes) directly to the files
2. **Guided edit**: Walk through each flagged post interactively, proposing edits for approval
3. **Rewrite**: For posts rated NEEDS REWRITE, generate a complete rewrite preserving all factual claims but overhauling voice, structure, and compliance
4. **Export**: Write the review report to a `_review_report.md` file in the posts directory

If the user chooses auto-fix or guided edit, make edits using the Edit tool on the original post files. After any edits, update the frontmatter `status` field to `reviewed`.

**Never edit files or folders with `-posted` in the name.** These are published and immutable. If a continuity issue traces back to a posted post, the fix goes in the draft that conflicts with it, not in the posted original.
