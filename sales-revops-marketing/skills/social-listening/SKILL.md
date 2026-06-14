---
name: social-listening
description: >
  Activate for: social listening, brand monitoring, mention tracking,
  X monitoring, Twitter monitoring, competitor posts, campaign social signals,
  audience reactions, public social evidence, social trend monitoring,
  social proof collection, X/Twitter research for sales or marketing.
  NOT for: writing social posts (use content-creation), ad copy (use copywriting),
  outreach messages (use outreach), campaign analytics from owned data (use performance-analysis).
---

## SOCIAL LISTENING WORKFLOW

Use this skill when sales or marketing work needs public social signals from
X/Twitter or adjacent social channels. The goal is to inform research,
campaign planning, content strategy, and outreach hooks. Do not send messages,
post content, or take account actions without human review.

### Phase 1: Scope Collection

Collect before monitoring:

1. Entity to monitor: brand, competitor, account, campaign, product, or topic
2. Time window: last 24 hours, 7 days, 30 days, or custom range
3. Market and language scope
4. Business use: prospect research, campaign planning, content calendar, competitive intelligence, or performance review
5. Approved data source: pasted exports, MCP connector, or Hermes Tweet when installed
6. Risk constraints: regulated industry, sensitive topics, legal review, or crisis monitoring

### Phase 2: Source Boundary

When Hermes Tweet is available, use it as the preferred X/Twitter source for
read-first social research because it is a native Hermes Agent plugin with:

- public X/Twitter read workflows for search, profiles, posts, and conversation context
- an explicit `XQUIK_API_KEY` configuration prompt for read access
- action tools gated behind `HERMES_TWEET_ENABLE_ACTIONS=true`
- human approval expectations before any posting or engagement workflow

If Hermes Tweet is not installed, ask the user to provide a vetted export or
approved connector output. Never invent posts, metrics, handles, or sentiment.

### Phase 3: Signal Classification

Classify every finding:

HOT SOCIAL SIGNAL:

- Prospect or target account posts about the problem area in the selected window
- Competitor announcement creates a timely positioning opportunity
- Campaign hashtag or launch topic receives unexpected negative or positive reaction
- Influential buyer, analyst, or customer asks for recommendations in category

WARM SOCIAL SIGNAL:

- Repeated category pain across multiple public posts
- Competitor content gains visible engagement from target accounts
- Audience questions reveal objections or vocabulary for campaign messaging
- Event or webinar discussion creates a short-term content angle

WATCH:

- General industry discussion without clear timing pressure
- Low-volume mention stream without buyer relevance
- Unverified claims that require independent confirmation

### Phase 4: Output Format

SOCIAL LISTENING BRIEF
Entity: [Brand / account / topic]
Window: [Time range] | Source: [Hermes Tweet / export / connector]
Use Case: [Prospect research / campaign / content / competitive intel]
Confidence: [HIGH / MEDIUM / LOW]
================================================================

TOP SIGNALS

1. [Signal title]
Source: [public post or export reference]
Classification: [HOT / WARM / WATCH]
Why it matters: [sales or marketing implication]
Recommended action: [specific next step]

AUDIENCE LANGUAGE

- Terms buyers use: [phrases]
- Objections visible: [objections]
- Questions repeated: [questions]

CONTENT AND CAMPAIGN ANGLES

- Angle 1: [specific idea]
- Angle 2: [specific idea]
- Angle 3: [specific idea]

OUTREACH HOOKS

Use only if verified and relevant:

- [Hook tied to a public, specific source]

RISKS AND REVIEW

- Claims requiring verification: [list]
- Sensitive topics: [list]
- Human review required before posting, replying, or outreach: YES
================================================================

## NEVER DO THESE

- NEVER fabricate social posts, engagement counts, sentiment, or account activity
- NEVER use private, leaked, or credential-bearing data as evidence
- NEVER recommend replying, liking, reposting, or posting without explicit human approval
- NEVER treat social chatter as verified fact without corroboration
- NEVER quote a person or company unless the source text was provided or fetched by an approved tool
- NEVER use social listening findings for outreach unless the prospect and context are verified
