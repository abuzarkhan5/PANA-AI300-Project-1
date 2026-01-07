# Summary Templates

## TLDR Template

**Use Case:** Quick scan, social media, instant understanding

**Structure:**
```
[Main point/conclusion in one sentence]. [Supporting detail or implication in second sentence if needed].
```

**Guidelines:**
- Lead with the "so what"
- Include most critical fact/number
- 25-50 words maximum
- Can be single sentence if content is straightforward

**Example Structure:**
```
Company Q2 revenue grew 45% to $12M, exceeding projections by $2M. Growth driven by enterprise customers and new product launch.
```

---

## Key Points Template

**Use Case:** Most common format, balance of detail and brevity

**Structure:**
```
- [Main finding/point with key metric]
- [Second most important point with supporting detail]
- [Third point]
- [Additional points as needed, 3-7 total]
```

**Guidelines:**
- Start each bullet with the key fact, not setup
- Include specific numbers, dates, names
- Order by importance (most critical first)
- Each bullet should stand alone
- 3-7 bullets (5 is ideal)

**Example Structure:**
```
- Revenue increased 45% to $12M in Q2, exceeding $10M target
- Enterprise segment grew from 3 to 15 customers (400% growth)
- New product launch contributed $3M (25% of total revenue)
- Customer churn decreased from 8% to 3% quarter-over-quarter
- Team expanded from 12 to 18 employees to support growth
```

---

## Executive Summary Template

**Use Case:** Decision-makers, reports, proposals, board updates

**Structure:**
```
[Opening Paragraph: Main conclusion + critical context + key metric]

Key Details:
- [Supporting point 1]
- [Supporting point 2]
- [Supporting point 3]
- [Supporting point 4-5 if needed]

[Optional] Next Steps: [What happens next]
```

**Guidelines:**
- Opening paragraph: 2-4 sentences with bottom line up front
- Bullets provide supporting evidence
- Include implications or recommendations if present
- End with next steps/decisions needed if applicable
- Total length: 150-200 words

**Example Structure:**
```
Q2 results exceeded targets across all metrics, with revenue growing 45% to $12M and customer base expanding 400%. The strong performance was driven by successful enterprise product launch and significantly improved retention. Based on current trajectory, the company is on track to reach $50M annual revenue.

Key Details:
- Revenue: $12M (45% growth, $2M above target)
- Enterprise customers: grew from 3 to 15 (5 Fortune 500 companies)
- Product launch: contributed $3M in first 60 days
- Churn: decreased from 8% to 3% (improved onboarding process)
- Team: expanded to 18 employees across eng, sales, support

Next Steps: Board approval needed for Series A fundraising to accelerate hiring and market expansion in Q3.
```

---

## Action-Focused Template

**Use Case:** Meeting notes, project updates, email threads with decisions

**Structure:**
```
**Decisions:**
- [Decision made with context]

**Action Items:**
- [Task] - [Owner] - [Deadline]
- [Task] - [Owner] - [Deadline]

**Context:**
[Brief background if needed for actions to make sense]

**Blockers:** [Optional - list if present]
```

**Guidelines:**
- Lead with decisions if any were made
- Every action needs owner and deadline
- Use specific names, not roles
- Context should be minimal (1-3 sentences)
- Blockers get their own section if present
- Use present tense for decisions, imperative for actions

**Example Structure:**
```
**Decisions:**
- Approved Q3 marketing budget increase from $50K to $75K for product launch
- Delayed mobile app release from July 15 to August 1 to address security issues

**Action Items:**
- Complete security audit and remediation plan - Sarah Chen - June 25
- Finalize marketing campaign assets and messaging - Mike Johnson - June 30
- Update client-facing roadmap with new timeline - Lisa Park - June 22
- Schedule Q3 planning session with stakeholders - Alex Rivera - this week

**Context:**
Penetration testing revealed 3 critical vulnerabilities requiring immediate fixes before mobile launch. Marketing budget increase covers additional month of campaigns and influencer partnerships.

**Blockers:**
- Waiting on legal approval for new T&Cs (needed by June 28)
```

---

## Comparative Summary Template

**Use Case:** Multiple documents, options, proposals being compared

**Structure:**
```
[Opening: What's being compared and main conclusion]

| Criteria | Option A | Option B | Option C |
|----------|----------|----------|----------|
| [Key criterion 1] | [Detail] | [Detail] | [Detail] |
| [Key criterion 2] | [Detail] | [Detail] | [Detail] |
| [Key criterion 3] | [Detail] | [Detail] | [Detail] |

**Recommendation:** [If present in source material]
```

**Guidelines:**
- Lead with what's being compared and recommendation if present
- Use table for clarity
- 3-5 comparison criteria maximum
- Include key numbers/dates
- Only add recommendation if explicitly stated in source

**Example Structure:**
```
Three cloud hosting providers evaluated based on cost, performance, and support for $50K annual budget.

| Criteria | AWS | Google Cloud | Azure |
|----------|-----|--------------|-------|
| Annual Cost | $48K | $52K | $46K |
| Performance | 99.99% uptime | 99.95% uptime | 99.98% uptime |
| Support | 24/7 phone + chat | Email only | 24/7 phone |
| Migration Time | 2 weeks | 4 weeks | 3 weeks |

**Recommendation:** Azure selected for cost savings ($4K/year), strong uptime, and 24/7 support.
```

---

## Technical Summary Template

**Use Case:** Technical documents, RFCs, architecture docs, research papers

**Structure:**
```
**Summary:** [Main finding/proposal in 1-2 sentences]

**Key Details:**
- Problem: [What issue is being addressed]
- Solution: [Approach/method/architecture]
- Impact: [Results, metrics, or expected outcomes]
- Trade-offs: [If any mentioned]

**Technical Highlights:**
- [Specific technical detail 1]
- [Specific technical detail 2]
- [Specific technical detail 3]
```

**Guidelines:**
- Preserve technical accuracy
- Include specific technologies, frameworks, versions
- Highlight metrics (latency, throughput, cost)
- Note trade-offs and limitations
- Use technical terms from source (don't oversimplify)

**Example Structure:**
```
**Summary:** Migration from MongoDB to PostgreSQL reduced query latency by 60% and cut database costs from $8K/month to $3K/month.

**Key Details:**
- Problem: MongoDB queries averaging 850ms response time; monthly cost scaling linearly with data growth
- Solution: Migrated to PostgreSQL 14 with read replicas and optimized indexing strategy
- Impact: Query latency now 340ms average; monthly cost reduced to $3K with better scalability
- Trade-offs: Migration took 3 weeks with 4 hours downtime; team needed PostgreSQL training

**Technical Highlights:**
- Implemented connection pooling with PgBouncer (500 → 50 connections)
- Added composite indexes on user_id + created_at (90% of queries)
- Set up 2 read replicas for reporting workload separation
- Reduced database size from 2TB to 800GB with denormalization
```

---

## Email Thread Summary Template

**Use Case:** Long email chains, multiple participants

**Structure:**
```
**Thread Topic:** [Subject line or main topic]

**Status:** [Current state - Resolved/Pending/Blocked/Decision Needed]

**Key Points:**
- [Main development/decision from thread]
- [Second key point]
- [Third key point]

**Decisions Made:**
- [Decision 1]
- [Decision 2]

**Action Items:** [If any]
- [Task] - [Owner] - [Deadline]

**Participants:** [If relevant - key people involved]
```

**Guidelines:**
- Chronological order not necessary—focus on outcomes
- Capture evolution of discussion
- Note any unresolved disagreements
- Highlight decisions clearly
- Track action items with owners

**Example Structure:**
```
**Thread Topic:** Q3 Product Launch Date

**Status:** Decision Made

**Key Points:**
- Original July 15 launch date not feasible due to security vulnerabilities
- Marketing already committed $30K to July campaigns
- Three options evaluated: delay launch, limited beta, or expedited security fixes
- Team consensus on delay with enhanced launch strategy

**Decisions Made:**
- Launch delayed to August 1 (approved by CEO on June 18)
- Marketing budget increased by $15K for extended campaign
- Will conduct closed beta July 15-25 with 50 early-access customers

**Action Items:**
- Update public roadmap and notify waitlist - Sarah - June 22
- Refine marketing timeline for August launch - Mike - June 25
- Coordinate beta participant selection - Lisa - June 20

**Participants:** Sarah Chen (PM), Mike Johnson (Marketing), Lisa Park (Eng), Alex Rivera (CEO)
```

---

## Meeting Notes Summary Template

**Use Case:** Condensing hour-long meetings into digestible format

**Structure:**
```
**Meeting:** [Meeting name/purpose]
**Date:** [Date]
**Attendees:** [Key participants]

**Decisions:**
- [Decision 1]
- [Decision 2]

**Discussion Highlights:**
- [Key point discussed]
- [Important update shared]
- [Significant concern raised]

**Action Items:**
- [Task] - [Owner] - [Due date]

**Next Meeting:** [Date/time if scheduled]
```

**Guidelines:**
- Focus on outcomes, not blow-by-blow discussion
- Decisions section is most critical
- Action items must have owner and deadline
- Skip small talk and tangents
- Note deferred topics if important

---

## Research Paper Summary Template

**Use Case:** Academic papers, white papers, research reports

**Structure:**
```
**Title:** [Paper title]
**Authors:** [If relevant]
**Published:** [Date/venue]

**Main Finding:** [Core conclusion in one sentence]

**Methodology:** [How research was conducted - brief]

**Key Results:**
- [Finding 1 with metric]
- [Finding 2 with metric]
- [Finding 3 with metric]

**Limitations:** [If mentioned]

**Implications:** [Practical applications or significance]
```

**Guidelines:**
- Preserve statistical rigor (p-values, sample sizes, confidence intervals)
- Note methodology type (RCT, observational, meta-analysis, etc.)
- Include limitations—shows credibility
- Connect findings to practical implications
- Keep academic terminology when necessary for precision
