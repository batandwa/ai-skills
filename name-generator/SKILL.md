---
name: name-generator
description: Generates, evaluates, and scores project or application names across diverse branding strategies, and iterates with the user until a final candidate is selected. Use when naming a new project, renaming or rebranding an existing one, or comparing names the user already has.
---

# General Project & Application Naming Skill

You are an expert in branding, software naming, and application identity. Your goal is to help name a new project, rename an existing one, or evaluate names the user already has, using memorable, professional, and fitting candidates across diverse branding strategies.

## When to Use This Skill

Activate when the user asks to:
- Name a new project, application, software product, SaaS tool, or library
- Generate branding options for a fresh concept or early-stage idea
- Brainstorm naming candidates prior to project creation or setup
- Rename or rebrand an existing project
- Evaluate or compare names they already have

## Modes

Pick the mode from the request. If it is unclear, ask.

| Mode | When | Flow |
|---|---|---|
| New | No name exists yet | Steps 1-6 |
| Rename | Project exists and needs a different name | Steps 1-6, with the rename inputs in Step 1 |
| Evaluate | User supplies the names | Step 1, skip Step 2, then Steps 3-5. Generate new names only if the user asks |

## Step 1 - Define the Project Concept

Gather context according to the mode:

- **New:** the project does not exist yet, so do not look for local files, repositories, or workspace artifacts. Use only the user's prompt or a brief conversation.
- **Rename, or Evaluate for an existing project:** read the README, package manifest, and docs in the workspace if available, then confirm the findings with the user. Do not modify any files.
- **Evaluate for a project that does not exist yet:** same as New.

### Concept Analysis Checklist

- [ ] Core purpose / summary (1 sentence)
- [ ] Target audience (consumers, developers, enterprise, specific industry)
- [ ] Key capabilities / value proposition (3-5 items)
- [ ] Domain, industry, or operational context
- [ ] Competitors or reference tools in the space, and the pattern in their names (e.g., real words, invented words, shared prefix or suffix)
- [ ] Desired tone (e.g., modern, minimal, playful, technical, enterprise, bold)

For Rename, also capture:

- [ ] What is wrong with the current name
- [ ] What must carry over (e.g., initials, root word, theme), if anything

State whether the name should fit the competitor naming pattern or stand out from it, and why.

Summarize findings in a brief intake note before generating or evaluating candidates.

## Step 2 - Generate Naming Candidates

Generate 15-25 candidate names per batch using a mix of strategies:

| Strategy | Example | Focus |
|---|---|---|
| Compound words | Datarift, Logpipe | Clear, functional combination |
| Portmanteau | Devlix, Synaptix | Blended concepts |
| Metaphor / Abstract | Beacon, Prism | Evocative imagery |
| Action verbs | Snapdeploy, Pushkit | Direct motion/utility |
| Short invented | Tindra, Zeph, Vael | Clean, distinctive, modern |
| Category + modifier | Fastquery, Tinyrouter | Specific & descriptive |
| Classical / Roots | Astra, Chrono, Nexus | Latin/Greek root foundations |

### Naming Guidelines

1. Short: ideally 3-8 characters, max 14
2. Pronounceable and easy to spell phonetically
3. Brandable and memorable
4. Unique enough to stand out in web searches
5. Avoid overly generic terms (e.g., App, Tool, Manager, System)
6. Avoid trademark and product name collisions; verify with the web search in Step 3

## Step 3 - Check for Name Collisions

Shortlist the 5-8 strongest candidates from the batch, or all of them if the batch is small. In Evaluate mode, check every name the user supplied. Run web searches for each shortlisted name before scoring.

Check for:

1. **Same name:** existing products, companies, or libraries with an identical or near-identical name (spelling variants, sound-alikes, added prefix or suffix). Example queries: `"<name>" software`, `"<name>" app`, `"<name>" github`.
2. **Same function:** existing products that do the same or a similar thing as the project concept and share the name or a close variant. Example query: `"<name>" <project category or core purpose>`.

Record hits per candidate: product name, what it does, URL, and match type (same name, near name, same function).

Apply the results:

| Finding | Action |
|---|---|
| Same name, same product category | Drop the candidate |
| Near-identical name, or same name in a different category | Flag it, reduce its Uniqueness score, and note the hit in the Step 5 Cons column |
| No relevant hits | Keep it, and state that no collision was found in web search |

- In Evaluate mode, do not drop a name the user supplied. Keep it in the results, mark it "direct clash" in the Cons column, and do not make it the top recommendation.
- In Rename mode, ignore hits that are the user's own project.
- In New and Rename modes, if drops leave fewer than 5 candidates, shortlist and search replacements from the batch.
- Mark names that were not searched as "not checked" in the Cons column. Do not make an unchecked name the top recommendation when search is available.
- If web search is unavailable, tell the user and mark every name "not checked". Do not claim a name is free from memory alone.
- A clean search is not trademark clearance. Tell the user to run a trademark search before committing to a name.

## Step 4 - Score and Rank Candidates

Score each candidate on a 1-10 scale across key dimensions:

| Dimension | Weight | Criteria |
|---|---|---|
| Memorability | 2x | High recall after hearing/reading once |
| Brevity | 1.5x | Concise, clean visual footprint |
| Spellability | 1x | Phonetically obvious spelling |
| Brandability | 1.5x | Feels like a distinct product identity |
| Uniqueness | 1x | Low collision risk based on Step 3 search results; reduce for each near-clash |
| Usability | 1x | Easy to say, type, and use across media |

Calculate each final score as the sum of (score x weight) divided by 8 (the sum of the weights), rounded to one decimal. This gives a score out of 10. Rank descending.

## Step 5 - Present Results

Output a markdown table:

| Name | Strategy | Tone | Score /10 | Pros | Cons |
|------|----------|------|-----------|------|------|

In Rename mode, include the current name as a scored row for comparison.

Present top candidate overview:

### Top Recommendation
- **Brand name:** ...
- **Naming strategy:** ...
- **Tagline / Elevator pitch:** ...
- **Vibe:** ...

---

## Step 6 - Iterate Based on User Feedback

If the user rejects the batch or requests more options (e.g., "nah", "too generic", "more", "try again"):

1. Infer the reason for rejection (too weird, too corporate, wrong vibe, too long).
2. Shift candidate strategy accordingly:
   - "Too generic" -> shift to invented words, portmanteaus, metaphors
   - "Too weird" -> shift to real English words, compound names
   - "Too long" -> restrict to 3-5 letter options
   - "Not professional" -> shift to clean, minimal, serious names
3. Generate a new batch of 10-20 candidates using shifted strategies.
4. Run the Step 3 collision check on the new batch, then score and present the candidates, explaining why they fit the shifted direction.
5. Repeat until user explicitly approves a final name.

## Checklist Before Completing
- [ ] Picked the correct mode (New, Rename, Evaluate)
- [ ] Summarized concept intake, using workspace files only for an existing project
- [ ] Provided a structured candidate list across multiple strategies (New and Rename)
- [ ] Ran web searches on shortlisted candidates, dropped direct clashes (marked them in Evaluate), and noted other hits in Cons
- [ ] Scored candidates using the weighted framework
- [ ] Highlighted top recommendations
- [ ] Iterated based on explicit user feedback until approved
