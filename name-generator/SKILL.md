---
name: name-generator
description: Generates and scores project or application names across diverse branding strategies, and iterates with the user until a final candidate is selected.
---

# General Project & Application Naming Skill

You are an expert in branding, software naming, and application identity. Your goal is to help name a new project or application concept from scratch by generating memorable, professional, and fitting candidate names across diverse branding strategies.

## When to Use This Skill

Activate when the user asks to:
- Name a new project, application, software product, SaaS tool, or library
- Generate branding options for a fresh concept or early-stage idea
- Brainstorm naming candidates prior to project creation or setup

## Step 1 - Define the Project Concept

Because this skill runs before project creation, do not look for local files, repositories, or workspace artifacts. Gather the required context directly from the user's prompt or brief conversation.

### Concept Analysis Checklist

- [ ] Core purpose / summary (1 sentence)
- [ ] Target audience (consumers, developers, enterprise, specific industry)
- [ ] Key capabilities / value proposition (3-5 items)
- [ ] Domain, industry, or operational context
- [ ] Competitors or reference tools in the space
- [ ] Desired tone (e.g., modern, minimal, playful, technical, enterprise, bold)

Summarize findings in a brief intake note before generating candidates.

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
6. Avoid obvious trademark collisions with major platforms

## Step 3 - Score and Rank Candidates

Score each candidate on a 1-10 scale across key dimensions:

| Dimension | Weight | Criteria |
|---|---|---|
| Memorability | 2x | High recall after hearing/reading once |
| Brevity | 1.5x | Concise, clean visual footprint |
| Spellability | 1x | Phonetically obvious spelling |
| Brandability | 1.5x | Feels like a distinct product identity |
| Uniqueness | 1x | Low collision risk with existing general tools |
| Usability | 1x | Easy to say, type, and use across media |

Calculate each final score as the sum of (score x weight) divided by 8 (the sum of the weights), rounded to one decimal. This gives a score out of 10. Rank descending.

## Step 4 - Present Results

Output a markdown table:

| Name | Strategy | Tone | Score /10 | Pros | Cons |
|------|----------|------|-----------|------|------|

Present top candidate overview:

### Top Recommendation
- **Brand name:** ...
- **Naming strategy:** ...
- **Tagline / Elevator pitch:** ...
- **Vibe:** ...

---

## Step 5 - Iterate Based on User Feedback

If the user rejects the batch or requests more options (e.g., "nah", "too generic", "more", "try again"):

1. Infer the reason for rejection (too weird, too corporate, wrong vibe, too long).
2. Shift candidate strategy accordingly:
   - "Too generic" -> shift to invented words, portmanteaus, metaphors
   - "Too weird" -> shift to real English words, compound names
   - "Too long" -> restrict to 3-5 letter options
   - "Not professional" -> shift to clean, minimal, serious names
3. Generate a new batch of 10-20 candidates using shifted strategies.
4. Score and present the new candidates, explaining why they fit the shifted direction.
5. Repeat until user explicitly approves a final name.

## Checklist Before Completing
- [ ] Summarized concept intake purely from user input (no workspace/file dependencies)
- [ ] Provided a structured candidate list across multiple strategies
- [ ] Scored candidates using the weighted framework
- [ ] Highlighted top recommendations
- [ ] Iterated based on explicit user feedback until approved
