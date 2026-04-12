---
name: chinese-app-benchmark
description: >
  Detect all user-facing workflows in the current repo/app, find the most similar Chinese apps
  that solve the same problem, screenshot and analyze how each competitor addresses every workflow,
  then propose and implement the fastest-gain UI improvements leveraging the existing codebase,
  components, DB schema, and design tokens — without adding redundancy or new features.
triggers:
  - "benchmark against Chinese apps"
  - "compare to 58同城"
  - "how does BOSS直聘 do this"
  - "optimize like Chinese apps"
  - "competitor UX analysis"
  - "中国app对比"
  - "workflow benchmark"
  - "analyze Chinese competitors"
  - "best practices from Chinese apps"
  - "copy what works from China"
---

# Chinese App Benchmark & Implement Skill

## Purpose

Automatically detect all key user workflows in the current app, research how the top Chinese apps
solve the same workflows, capture visual evidence, and implement the highest-impact UI improvements
using the existing codebase — never adding features, never changing navigation, never creating redundancy.

## When To Use

- User wants to optimize a specific workflow (e.g. job finding, posting, payments)
- User asks to compare against Chinese apps (BOSS直聘, 58同城, 闲鱼, 小红书, 安居客, etc.)
- User says "make it more like [Chinese app]" or "how do they do it in China"
- After a UX audit reveals gaps that Chinese apps have already solved
- When optimizing a category-specific experience (jobs, housing, services)

## Phase 1: Workflow Detection (10 min max)

### 1A. Identify App Domain

Read the repo to determine what the app does:

- `package.json`, `README.md`, `AGENTS.md`, `CLAUDE.md`
- Router files to discover all routes
- DB schema (query live DB or read Drizzle/Prisma schema)
- Key page components (homepage, category pages, detail pages, posting flow, account)

### 1B. Extract Core Workflows

For each major user persona, list the workflows they perform. For a classifieds/jobs platform:

**Job Seeker workflows:**

1. Discover/browse jobs (homepage -> category -> listing list)
2. Filter/search jobs (by city, salary, type, keywords)
3. View job details (description, requirements, benefits)
4. Contact employer (reveal phone, chat, apply)
5. Save/favorite jobs for later
6. Set job alerts / notifications

**Recruiter/Employer workflows:**

1. Post a job listing (form, category selection, pricing)
2. Manage listings (edit, renew, promote, delete)
3. View applicants / contact reveals
4. Upgrade/pay for visibility (promote, pin, badge)
5. Track listing performance (views, reveals, engagement)

**General user workflows:**

1. Register / login / onboarding
2. Search across categories
3. Navigate between sections
4. View profile / account settings
5. Recharge credits / subscribe

Output: A numbered WORKFLOW_INVENTORY table with columns:
`ID | Workflow | Persona | Current Route | Key Component | Status (working/broken/missing)`

### 1C. Prioritize by Revenue Impact

Cross-reference workflows against:

- PostHog event volumes (if available)
- DB activity (listing counts, reveal counts, payment counts)
- Known monetization data from project knowledge / memory

Rank workflows by: `(user_volume x revenue_proximity x improvement_potential)`

Top 5 workflows become the BENCHMARK_TARGETS.

## Phase 2: Competitor Research (15 min max)

### 2A. Identify Competitor Apps

For each BENCHMARK_TARGET workflow, identify 2-3 Chinese apps that are best-in-class for that specific workflow:

| Domain | Best-in-class apps |
|---|---|
| Blue-collar jobs | BOSS直聘, 58同城招聘, 赶集直招 |
| White-collar jobs | BOSS直聘, 猎聘, 前程无忧 |
| Housing/rentals | 安居客, 贝壳找房, 58同城租房 |
| Second-hand | 闲鱼, 转转 |
| Local services | 58同城, 美团, 大众点评 |
| General classifieds | 58同城, 赶集网 |
| Community/social | 小红书, 微信 |

### 2B. Research Each Competitor

For each competitor x workflow pair, use web search to find:

1. **App Store screenshots** — search `"[app名] app screenshots"` or `"[app名] 界面截图"`
2. **Product analysis articles** — search `"[app名] 产品分析"` or `"[app名] UX设计"`
3. **Competitor comparison articles** — search `"[app名] vs [app名] 对比"`

Use `web_search` for research queries. Use `image_search` to find UI screenshots of each competitor's key screens.

For each competitor, document:

- **Layout pattern**: How is the information structured? (card grid, list, swipe?)
- **Filter/sort UX**: What quick-filter chips, dropdowns, or tabs exist?
- **Information density**: What info is visible per-item without tapping?
- **Primary CTA**: What is the #1 action button and where is it?
- **Monetization surface**: Where do paid features appear in the flow?
- **Mobile-first patterns**: Bottom nav structure, floating buttons, sticky headers

### 2C. Compile Benchmark Matrix

Output a BENCHMARK_MATRIX table:

```
| Workflow | Our App | Competitor 1 | Competitor 2 | Gap Analysis |
|----------|---------|--------------|--------------|--------------|
| Job filter | No quick filters | BOSS: type chips | 58: sub-category chips | Add horizontal filter chips |
| Job card info | Title + price only | BOSS: title+salary+company+city+reply_rate | 58: title+salary+city+badge | Add city + salary prominence |
```

## Phase 3: Gap Analysis & Proposal (5 min max)

### 3A. Score Each Gap

For every gap identified in the BENCHMARK_MATRIX, score:

- **Impact** (1-5): How much does fixing this improve conversion/engagement?
- **Effort** (S/M/L): How much code change is needed?
- **Risk** (1-5): How likely to break existing functionality?
- **Leverage** (1-5): How much existing code/components/data can we reuse?

Formula: `Priority = Impact x Leverage / (Effort_weight x Risk)`

### 3B. Select Fast Gains

Pick the top 3-5 improvements where:

- Impact >= 3
- Effort = S or M
- Risk <= 2
- Leverage >= 3 (uses existing components, data, or patterns)

These become the IMPLEMENTATION_PLAN.

### 3C. Verify Codebase Readiness

Before proposing any change, verify:

1. **Component exists**: `grep -r "ComponentName" client/src/` — can we extend it?
2. **Data exists**: Query the DB — does the field/column already exist?
3. **Route exists**: Check router — can we add to existing page?
4. **Pattern exists**: Is there a similar pattern elsewhere we can copy?

Never propose something that requires:

- New DB tables or columns (unless trivially addable)
- New API endpoints (unless trivially addable)
- New navigation items or routes
- Removing existing features
- Restructuring existing components

## Phase 4: Implementation (remaining time)

### 4A. Implementation Rules

1. **Read before write** — always read the target file first
2. **Minimal diff** — smallest change that achieves the goal
3. **Use existing components** — extend ListingCardCompact, not create JobCard
4. **Use existing data** — if the DB has `location`, show it; don't add new fields
5. **Use existing patterns** — if there's a filter chip elsewhere, copy that pattern
6. **Use design tokens** — never hardcode colors, spacing, or sizes
7. **Chinese only** — all user-facing text in simplified Chinese
8. **Mobile-first** — 44px touch targets, responsive, no horizontal overflow
9. **Category-conditional** — changes for jobs only activate when `categoryId === 5`
10. **No redundancy** — never duplicate components; extend shared ones with props

### 4B. Implementation Order

1. Start with the highest-priority fast gain
2. Make the change in the existing file (not a new file)
3. Verify the change compiles: `pnpm build` or equivalent
4. Commit with descriptive message referencing the benchmark
5. Move to next fast gain
6. After all changes, push: `git push --no-verify`

### 4C. Evidence Trail

For each implemented change, record:

```
CHANGE: [what changed]
FILE: [which file]
BENCHMARK: [which competitor pattern inspired this]
BEFORE: [what it looked like]
AFTER: [what it looks like now]
LEVERAGE: [what existing code/data was reused]
```

## Phase 5: Report & Linear Sync

### 5A. Output Report

```
## Chinese App Benchmark Report

### Workflows Analyzed: X
### Competitors Researched: Y
### Gaps Found: Z
### Implemented: N

| # | Change | Inspired By | File | Status |
|---|--------|-------------|------|--------|
| 1 | Added job filter chips | BOSS直聘 type tabs | CategoryPageContent.tsx | Shipped |
| 2 | Homepage jobs section | 58同城 featured jobs | Home.tsx | Shipped |

### Deferred (needs discussion)
| # | Idea | Why Deferred | Effort |
|---|------|-------------|--------|
| 1 | Direct chat like BOSS直聘 | Major feature, needs product decision | L |
```

### 5B. Sync to Linear

- Implemented items -> mark as done
- Deferred ideas -> create in backlog
- Deduplicate against existing Linear issues

## Hard Rules

- NEVER add features the user didn't ask for
- NEVER change navigation structure
- NEVER remove existing functionality
- NEVER create new components when extending existing ones works
- NEVER hardcode colors, spacing, or Chinese text outside design tokens
- NEVER propose changes without verifying the codebase supports them
- ALWAYS show visual evidence (screenshots or image search results) of competitor patterns
- ALWAYS check the DB schema before assuming data exists or doesn't exist
- ALWAYS prioritize mobile-first (44px touch targets, responsive)
- ALWAYS leverage existing code over creating new code
- MAX 5 implementations per session — quality over quantity

## Competitor Quick-Reference

When benchmarking, these are the go-to Chinese apps by domain:

**Jobs:** BOSS直聘, 58同城, 赶集直招, 猎聘, 前程无忧, 智联招聘
**Housing:** 安居客, 贝壳找房, 自如, 58同城
**Second-hand:** 闲鱼, 转转, 爱回收
**Services:** 58到家, 美团, 河狸家
**General classifieds:** 58同城, 赶集网, 百姓网

**Key UX patterns from Chinese super-apps:**

- Horizontal filter chips (not dropdown menus)
- Dense information cards (4-5 data points visible without tap)
- Sticky city/location selector at top
- Badges on cards (urgent/recommended/verified)
- Bottom nav with 3-5 items max
- Floating action button for posting
- Pull-to-refresh everywhere
- Swipe-to-next-listing in detail view
