# Decision-Making Examples

## Example 1: Binary Decision - Job Offer

**Decision:** Should I accept the job offer at TechCorp?

**Options:**
1. Accept TechCorp offer
2. Stay at current company

**Analysis:** Pros/Cons Framework

### Option 1: Accept TechCorp Offer

**Pros:**
- $160K salary (30% increase from $123K)
- Stock options: 10,000 shares (0.1% of company)
- Manager title (promotion from Senior Engineer)
- Work on cutting-edge ML projects
- Remote-first culture (no commute)

**Cons:**
- Unknown team dynamics
- Startup risk (Series B, 18-month runway)
- Health insurance less comprehensive
- Would reset vesting schedule
- 3-year stock option vesting

### Option 2: Stay at Current Company

**Pros:**
- Known team and culture
- Fully vested 401(k) ($45K)
- Strong health benefits
- Promotion to Staff Engineer likely in 6 months
- Stable Fortune 500 company

**Cons:**
- Current salary $123K (below market)
- Limited ML work (maintenance-focused)
- Hybrid policy (office 3 days/week)
- Slower career progression
- RSUs only 5% annual growth

**Recommendation:** Accept TechCorp offer

**Reasoning:**
- 30% salary increase ($37K annually) significantly outweighs 401(k) vesting loss
- Manager role accelerates career trajectory (2+ years faster than current path)
- ML work aligns with 5-year career goal (build ML expertise)
- Startup risk mitigated by 18-month runway + Series B validation
- Remote work adds 10 hours/week (commute elimination)

**Confidence:** High

**Key Assumptions:**
- TechCorp Series B indicates product-market fit
- ML experience will increase future earning potential
- Current company promotion timeline is accurate (6 months)

**Next Step:** Accept offer by Friday. Negotiate start date for 3-week transition period.

---

## Example 2: Multi-Option Decision - Marketing Channel Investment

**Decision:** Where should we invest $100K marketing budget for Q3?

**Options:**
1. Google Ads (search + display)
2. LinkedIn Ads (B2B targeting)
3. Content marketing (SEO + blog)
4. Conference sponsorships

**Analysis:** Weighted Decision Matrix

| Criteria | Weight | Google Ads | Weighted | LinkedIn | Weighted | Content | Weighted | Conference | Weighted |
|----------|--------|------------|----------|----------|----------|---------|----------|------------|----------|
| Lead Volume | 9 | 8 (500 leads) | 72 | 6 (200 leads) | 54 | 4 (100 leads) | 36 | 5 (150 leads) | 45 |
| Lead Quality | 10 | 6 (30% qualified) | 60 | 9 (70% qualified) | 90 | 8 (60% qualified) | 80 | 7 (50% qualified) | 70 |
| Speed to Results | 7 | 9 (immediate) | 63 | 9 (immediate) | 63 | 3 (6+ months) | 21 | 5 (3 months) | 35 |
| Cost per Lead | 8 | 7 ($200/lead) | 56 | 5 ($500/lead) | 40 | 6 ($1K/lead) | 48 | 6 ($667/lead) | 48 |
| Brand Building | 5 | 4 (low) | 20 | 6 (moderate) | 30 | 9 (high) | 45 | 8 (high) | 40 |
| Scalability | 6 | 9 (highly scalable) | 54 | 7 (scalable) | 42 | 5 (slow scale) | 30 | 3 (limited events) | 18 |
| **TOTAL** | | | **325** | | **319** | | **260** | | **256** |

**Recommendation:** Google Ads with 70% budget ($70K), LinkedIn Ads with 30% ($30K)

**Reasoning:**
- Google Ads scores highest (325) with best balance of volume, speed, and scalability
- LinkedIn has superior lead quality (70% qualified) but lower volume and higher cost
- Hybrid approach: Google for top-of-funnel volume, LinkedIn for bottom-of-funnel quality
- Content and conferences score lower due to slower results (Q3 is 3 months away)
- $70K Google generates ~350 leads (30% qualified = 105 qualified)
- $30K LinkedIn generates ~60 leads (70% qualified = 42 qualified)
- Combined: 147 qualified leads vs 150 from Google-only approach, but higher quality mix

**Confidence:** Medium-High

**Key Assumptions:**
- Lead volume and quality estimates based on Q1/Q2 performance
- Q3 market conditions similar to Q2
- Sales team can handle 150 leads/quarter

**Next Step:** Allocate $70K to Google Ads and $30K to LinkedIn. Set up weekly reporting on lead volume, quality, and cost per acquisition. Re-evaluate after 4 weeks.

---

## Example 3: Go/No-Go Decision - Product Launch

**Decision:** Should we launch the mobile app on July 15 as planned?

**Context:**
- App is 85% feature-complete
- Beta testing completed with 200 users
- Marketing campaign scheduled for July 15 ($40K committed)
- 3 critical bugs and 12 minor bugs outstanding

**Analysis:** Pre-Mortem Framework

**Pre-Mortem Scenario:**
"It's August 15, one month after launch. The mobile app launch failed and we're dealing with fallout."

**Failure Modes:**
1. Critical bugs caused crashes for 30% of users → 1-star reviews, brand damage - **Likelihood: High**
2. Incomplete features confused users → poor retention (only 15% return after day 1) - **Likelihood: Medium**
3. Server infrastructure couldn't handle load → downtime during launch day - **Likelihood: Low**
4. App Store rejection due to policy violation → missed launch date, wasted marketing - **Likelihood: Low**

**Mitigation Analysis:**

**Failure Mode 1 (Critical Bugs):**
- Current status: 3 critical bugs (payment processing, login on iOS 16, data sync)
- Fix timeline: 2 weeks if prioritized (requires pulling 2 engineers from other projects)
- Risk if not fixed: 25-30% of users on iOS 16 can't log in (25% of user base)
- Mitigation cost: 2 engineers × 2 weeks = $20K opportunity cost

**Failure Mode 2 (Incomplete Features):**
- Missing: push notifications, offline mode, social sharing
- User impact: Reduces engagement but doesn't prevent core functionality
- Fix timeline: 4-6 weeks post-launch
- Mitigation: Launch without these features, add in v1.1 (communicate as "coming soon")

**Failure Mode 3 (Server Load):**
- Current capacity: 10K concurrent users
- Expected launch day: 3K users
- Risk: Low, but load testing only done at 5K users
- Mitigation: Additional load test at 15K users (3 days, $5K)

**Failure Mode 4 (App Store):**
- Pre-submission review completed, no major flags
- Risk: Low
- Mitigation: Submit for review today (7-day review period)

**Risk Assessment:**
- **Unmitigated high-likelihood risks:** Critical bugs (30% user impact)
- **Cost of mitigation:** $25K (engineering time + load testing)
- **Cost of NOT mitigating:** Brand damage, negative reviews, 3-6 months to recover
- **Residual risk after mitigation:** Low (minor bugs and incomplete features acceptable for v1.0)

**Recommendation:** Delay launch to August 1 (2-week delay)

**Reasoning:**
- Critical bugs affecting 25-30% of users is unacceptable launch risk
- 2-week delay allows bug fixes + load testing
- Marketing cost: Can repurpose $40K campaign for August 1 (negotiated with agency)
- Benefit of delay: Launch with stable core experience vs. rushing buggy product
- Historical data: Poor launches take 3-6 months to recover reputation

**Confidence:** High

**Key Assumptions:**
- Critical bugs can be fixed in 2 weeks (engineering team confirms)
- Marketing campaign can be rescheduled without losing budget
- Market conditions similar in mid-July vs early August

**Next Step:** Communicate delay to stakeholders today. Pull 2 engineers to focus on critical bugs. Schedule load testing for next week. Confirm August 1 date with marketing.

---

## Example 4: Career Decision - Regret Minimization

**Decision:** Should I quit my job to travel the world for a year?

**Context:**
- Age 28, single, no dependents
- $65K saved (enough for 12-month budget of $4K/month)
- Software engineer at stable company, $95K salary
- Always wanted to do extended travel, feeling "now or never"

**Analysis:** Regret Minimization Framework

**Option A: Quit and Travel**

If I choose this and it "fails":
- Worst case: Burn through savings, struggle to find job upon return, career setback
- Financial regret: Lose $95K salary + career momentum
- Personal regret: Limited, even if challenging, would have tried

If I DON'T choose this:
- Career continues on current path
- Financial stability maintained
- **Deep regret: Would always wonder "what if I had traveled when I was young and free?"**
- Regret compounds: Gets harder at 30, 35, 40 with more responsibilities

**Option B: Stay at Job**

If I choose this:
- Continue earning $95K, savings grow to $100K+
- Career progression likely (senior engineer track)
- Can take 2-3 week vacations annually
- **Regret: "I played it safe and missed the window for extended adventure"**

If I DON'T choose this:
- Give up guaranteed income and career stability
- Risk job market has changed when I return

**80-Year-Old Self Perspective:**

At 80, looking back:
- Will I care about the $95K I didn't earn at age 28-29? **No**
- Will I care about 1-year career delay? **Minimal - careers are 40+ years**
- Will I regret not traveling when young, healthy, and unburdened? **Yes, significantly**
- Will the memories and experiences matter? **Yes, foundational life experiences**

**Common Regrets of the Dying (research-based):**
1. "I wish I'd had the courage to live a life true to myself"
2. "I wish I hadn't worked so hard"
3. "I wish I'd had the courage to express my feelings"
4. "I wish I had stayed in touch with friends"
5. "I wish I had let myself be happier"

Staying at job to maintain "safe" path aligns with regret #1 and #2.

**Recommendation:** Quit and travel for 1 year

**Reasoning:**
- Inaction regret ("I never did it") is far more painful than action regret ("I tried and it was hard")
- Age 28 is optimal window: old enough to have savings, young enough to have minimal responsibilities
- Career impact minimal: 1-year gap at 28 is easily explained; software engineering skills remain relevant
- Financial risk is acceptable: $65K covers 12-month travel budget; can return and find work if needed
- No dependents or major obligations limiting future opportunity
- Even worst-case (difficult travel, challenging return) provides growth and no long-term regret

**Confidence:** High

**Key Assumptions:**
- Software engineering job market remains strong (historically resilient)
- Physical health allows for travel (currently healthy)
- Can return to similar salary range upon return ($85-100K)

**Next Step:** Give 4-week notice (beyond 2-week minimum for good reference). Create 12-month travel budget and itinerary. Set up auto-payments for remaining bills. Book first 2 months of travel.

---

## Example 5: Prioritization Decision - Feature Roadmap

**Decision:** We have 8 feature requests and can only build 3 this quarter. Which should we prioritize?

**Context:**
- Engineering team: 5 developers
- Quarter capacity: 3 major features
- Revenue target: $500K new ARR this quarter

**Analysis:** Eisenhower Matrix + Weighted Impact

**Features:**

1. **SSO Integration** - Enterprise customers require it for security compliance
2. **Mobile App** - #1 requested feature (65 customer requests)
3. **Dark Mode** - Requested by 20 customers
4. **API Rate Limiting** - Current system has no limits, occasional abuse
5. **Advanced Reporting** - 5 enterprise prospects need it for purchase
6. **Slack Integration** - Requested by 15 customers
7. **Two-Factor Auth** - Security feature requested by 8 customers
8. **Bulk Import** - Requested by 3 large customers (combined $200K ARR)

**Eisenhower Matrix Classification:**

| Feature | Important? | Urgent? | Quadrant | Notes |
|---------|-----------|---------|----------|-------|
| SSO Integration | YES (blocks $300K deals) | YES (3 deals waiting) | Q1 | Do First |
| Advanced Reporting | YES (blocks $250K deals) | YES (5 prospects) | Q1 | Do First |
| Bulk Import | YES ($200K ARR at risk) | YES (customers threatening churn) | Q1 | Do First |
| API Rate Limiting | YES (platform health) | NO (abuse rare) | Q2 | Schedule |
| Mobile App | MAYBE (nice-to-have) | NO (no revenue tied) | Q2 or Q3 | Schedule later |
| Two-Factor Auth | YES (security) | NO (no breaches yet) | Q2 | Schedule |
| Slack Integration | NO (small impact) | NO (small customer requests) | Q3 | Deprioritize |
| Dark Mode | NO (cosmetic) | NO (no revenue impact) | Q4 | Eliminate/Defer |

**Weighted Impact Analysis (for Q1 candidates):**

| Feature | Revenue Impact | Customer Impact | Strategic Value | Effort (weeks) | Score |
|---------|---------------|----------------|-----------------|----------------|-------|
| SSO Integration | $300K (3 deals) | 15 enterprise customers | 9/10 (blocker) | 4 weeks | **27/10** |
| Advanced Reporting | $250K (5 prospects) | 5 enterprise prospects | 8/10 | 5 weeks | **25.5/10** |
| Bulk Import | $200K (retention) | 3 customers threatening churn | 7/10 | 3 weeks | **21/10** |
| API Rate Limiting | $0 direct | Platform stability | 6/10 | 2 weeks | **6/10** |

**Recommendation:** Build SSO Integration, Advanced Reporting, and Bulk Import

**Reasoning:**

1. **SSO Integration** (Priority 1)
   - Unblocks $300K in enterprise deals currently in legal review
   - 15 enterprise customers require it for compliance
   - Common enterprise requirement; future deals will also need it
   - 4-week timeline achievable

2. **Advanced Reporting** (Priority 2)
   - Unblocks $250K in prospect pipeline
   - Differentiates from competitors in enterprise segment
   - 5-week timeline fits within quarter
   - Upsell opportunity for existing customers

3. **Bulk Import** (Priority 3)
   - Prevents $200K churn (3 customers threatening to leave)
   - Fastest to build (3 weeks)
   - Retention > acquisition in importance
   - Can deliver earliest, allowing team to move to Q2 priorities

**Features NOT Chosen:**
- **Mobile App**: High requests but no revenue directly tied; defer to Q2
- **API Rate Limiting**: Important for platform health but not urgent; Q2
- **Two-Factor Auth**: Security important but no current incidents; Q2
- **Slack Integration, Dark Mode**: Low impact; Q3/Q4 or eliminate

**Total Effort:** 4 + 5 + 3 = 12 weeks (2.4 weeks per developer over 12-week quarter with buffer)

**Expected Revenue Impact:** $300K new ARR + $250K pipeline + $200K retained = **$750K total impact**

**Confidence:** High

**Key Assumptions:**
- SSO and Advanced Reporting actually close the deals (confirmed with sales)
- Bulk Import satisfies churn-risk customers (confirmed with CSM)
- Engineering estimates accurate (includes buffer)

**Next Step:** Communicate roadmap to sales, customer success, and customers. Begin SSO integration immediately. Schedule Bulk Import for weeks 2-4 (quick win). Start Advanced Reporting in week 5.

---

## Example 6: Personal Decision - 10/10/10 Framework

**Decision:** Should I end my 3-year relationship?

**Context:**
- Together 3 years, living together for 1 year
- Frequent arguments about future (marriage, kids, location)
- Partner wants to stay in hometown; I want to move for career
- Love each other but fundamental incompatibility emerging

**Analysis:** 10/10/10 Framework

**Option A: End the Relationship**

**In 10 minutes:**
- Devastated, heartbroken, questioning the decision
- Immediate pain and regret
- Fear of being alone
- Guilt about hurting partner

**In 10 months:**
- Healing underway, emotional pain subsiding
- Clarity about incompatibility (distance provides perspective)
- Possibly dating again or exploring career move
- Relief from constant arguments about future
- Miss the companionship but recognize it was necessary

**In 10 years:**
- Likely in different relationship aligned on life goals
- Career path may have followed desired trajectory (moved to SF for tech job)
- Grateful made hard decision when I did (vs. 5 more years of incompatibility)
- Recognize 10-minute pain was temporary; staying would have been permanent

---

**Option B: Stay in the Relationship**

**In 10 minutes:**
- Relief, comfort, familiar
- Avoid difficult conversation and immediate pain
- Continue relationship, avoid disruption

**In 10 months:**
- Arguments about future intensified (still no resolution)
- Growing resentment about career sacrifice or partner's unwillingness to move
- Relationship quality degrading
- Feeling trapped by sunk cost ("3 years invested")

**In 10 years:**
- Potentially married with kids in hometown (partner's path)
- Career compromised (stayed local instead of pursuing opportunities)
- Deep regret about sacrificing life goals for incompatible relationship
- Resentment toward partner (unfair to them)
- OR divorced after years of incompatibility, wish had ended sooner

**Analysis:**

The three timeframes tell a clear story:
- **10 minutes:** Staying is easier (avoids pain)
- **10 months:** Problems persist and intensify
- **10 years:** Ending now prevents decade of incompatibility or regret

The 10-minute perspective (emotional pain) is the least important for a life decision. The 10-month and 10-year perspectives align: incompatibility on major life decisions (location, timeline for marriage/kids) doesn't resolve with time.

**Recommendation:** End the relationship

**Reasoning:**
- Fundamental incompatibility (life goals, location) won't resolve
- 10-year perspective: Will either regret staying and sacrificing goals, or end it later after more time invested
- Short-term pain (10 minutes, even 10 months) is temporary
- Long-term misalignment (10 years) compounds into major life regret
- Kind to both people: allows each to find compatible partner

**Confidence:** Medium-High (emotionally difficult but logically clear)

**Key Assumptions:**
- Incompatibility is fundamental (not solvable through compromise)
- Partner feels similar doubts about future alignment
- Both people deserve relationships aligned with life goals

**Next Step:** Have honest conversation about future incompatibility. End relationship with kindness and respect. Take 1-3 months before dating again to heal and gain clarity on life goals.

---

## Example 7: Investment Decision - Opportunity Cost

**Decision:** Should I invest $200K in rental property or index funds?

**Context:**
- $200K available for investment
- Goal: Retirement in 20 years (age 65)
- Willing to manage property or hands-off investment

**Analysis:** Opportunity Cost Framework

**Limited Resource:** $200K investable capital

**Option A: Rental Property ($200K down payment on $800K property)**

**Direct Cost:**
- Down payment: $200K (25%)
- Mortgage: $3,600/month ($600K at 6.5% for 30 years)
- Expenses: $800/month (taxes, insurance, maintenance, vacancies)
- Total monthly: $4,400

**Direct Benefit:**
- Rental income: $5,000/month
- Net monthly cash flow: $600/month ($7,200/year)
- Property appreciation: 4% annually (historical average) = $32K/year
- Total annual return: $7,200 + $32K = $39,200 (19.6% of $200K down payment)

**Time Cost:**
- Property management: 5 hours/month (tenant issues, maintenance)
- Value of time: 60 hours/year × $100/hour = $6,000/year

**Opportunity Cost:**
- Give up stock market returns: 10% annually on $200K = $20K/year
- Give up liquidity (hard to sell property quickly)
- Give up diversification (single asset vs. market)

**20-Year Projection:**
- Property value: $800K → ~$1.75M (assuming 4% appreciation)
- Equity built: $1.75M value - $400K remaining mortgage = $1.35M
- Cash flow collected: $7,200/year × 20 = $144K
- Total gain: $1.35M + $144K - $200K initial = **$1.29M profit**
- Time invested: 1,200 hours over 20 years

---

**Option B: Index Funds ($200K in S&P 500)**

**Direct Cost:**
- Initial investment: $200K
- Annual expense ratio: 0.03% (~$60/year, grows with balance)

**Direct Benefit:**
- Expected return: 10% annually (historical average)
- Year 1: $20K
- Compounds over 20 years

**Time Cost:**
- Zero time (passive investment)
- No property management, tenant issues, repairs

**Opportunity Cost:**
- Give up rental cash flow ($7,200/year)
- Give up leverage (not using borrowed money to amplify returns)
- Give up tangible asset (stocks are paper, property is physical)

**20-Year Projection:**
- $200K at 10% annually for 20 years = **$1.35M**
- Total gain: $1.35M - $200K = **$1.15M profit**
- Time invested: ~2 hours/year to rebalance = 40 hours total

---

**Comparison:**

| Factor | Rental Property | Index Funds | Difference |
|--------|----------------|-------------|------------|
| 20-year profit | $1.29M | $1.15M | +$140K for property |
| Time invested | 1,200 hours | 40 hours | +1,160 hours for property |
| Hourly return on time | $1,075/hour | $28,750/hour | Index funds better |
| Liquidity | Low (months to sell) | High (sell in 1 day) | Index funds better |
| Diversification | Single asset | 500+ companies | Index funds better |
| Leverage | Yes (4x via mortgage) | No | Property better |
| Cash flow | $7,200/year | $0 (until sold) | Property better |
| Tax benefits | Depreciation deductions | Long-term capital gains | Property better |

**Recommendation:** Index Funds

**Reasoning:**
- Property generates $140K more profit but requires 1,160 more hours (value: $116K @ $100/hr)
- Net benefit of property after time cost: $140K - $116K = $24K advantage over 20 years
- $24K advantage over 20 years = $1,200/year = negligible
- Index funds provide superior liquidity (can access money if needed)
- Index funds provide diversification (lower risk than single property)
- Property involves risk of bad tenants, major repairs, vacancy periods (not modeled above)
- Index funds are passive (no 3am calls about broken water heaters)

**Alternative Consideration:**
If you VALUE property management time (enjoy real estate, find it fulfilling), property is viable. But if treating time as cost, index funds are superior risk-adjusted return.

**Confidence:** High

**Key Assumptions:**
- Stock market returns 10% annually (historical average; past ≠ future)
- Property appreciates 4% annually (historical average for this market)
- Your time is worth $100/hour opportunity cost
- No major property disasters (foundation issues, natural disasters beyond insurance)

**Next Step:** Open brokerage account, invest $200K in low-cost S&P 500 index fund (VFIAX or VOO). Set up automatic quarterly rebalancing. Review annually.

---

## Example 8: Quick Decision - Default to Action

**Decision:** Should I apply to speak at the industry conference?

**Context:**
- Deadline: Tomorrow
- Topic: ML deployment best practices (I have expertise)
- Audience: 500+ attendees
- Time commitment: 8 hours to prepare talk
- Fear: What if I'm rejected? What if I mess up?

**Analysis:** 10-Minute Framework (Reversibility Test)

**Reversibility Check:**
- Can I reverse this decision? **Yes** - Can decline if accepted but realize I can't prepare
- What's the worst outcome? Rejection (no cost) or awkward presentation (non-fatal)
- Is this a one-time opportunity? **No** - Conference is annual; can apply again next year

**Pros/Cons (Quick):**

**Pros of Applying:**
- Potential speaking opportunity (career boost, visibility)
- Forces me to crystallize knowledge into talk (learning benefit)
- Networking with conference attendees
- Company gets brand visibility
- 5 minutes to submit application

**Cons of Applying:**
- Might be rejected (ego hit, but no real cost)
- If accepted, 8 hours to prepare (but I have time in next 6 weeks)
- Fear of public speaking (real but can prepare)

**Decision Rule: When Close, Default to Action**

This decision scores:
- Low stakes (reversible, worst case is rejection or mediocre talk)
- High potential upside (visibility, learning, network)
- Small time investment to apply (5 minutes now)
- Options are close in value

**Rule:** When a decision is:
1. Reversible
2. Low cost to try
3. Potential upside exists
4. Options are within 10% of each other in value

→ **Default to action** (apply, try, send, ask)

**Recommendation:** Apply to speak

**Reasoning:**
- Inaction guarantees no opportunity; action creates possibility
- 5 minutes to apply vs. potential career benefit = asymmetric payoff
- Rejection has zero cost (only ego, which is not real cost)
- Preparing talk (if accepted) is valuable even beyond conference
- Fear of speaking can be addressed through practice
- This is reversible (can decline if accepted and circumstances change)

**Confidence:** High

**Next Step:** Submit speaker application now (5 minutes). If accepted, block 2 hours/week for 4 weeks to prepare. Practice talk 3x before conference.

---

## Key Patterns Across Examples

1. **Use appropriate framework for decision type**
   - Binary → Pros/Cons
   - Multi-option → Weighted Matrix
   - Life/Career → Regret Minimization
   - Emotional → 10/10/10

2. **Consider reversibility**
   - Reversible decisions: default to action
   - Irreversible decisions: analyze thoroughly

3. **Separate facts from feelings**
   - 10-minute emotional reaction vs 10-year perspective
   - Quantify when possible (ROI, time, cost)

4. **Make assumptions explicit**
   - List what must be true for recommendation to hold
   - Identify which assumptions are most critical
   - Note confidence level

5. **Provide clear next step**
   - Don't end with "it depends"
   - Give specific action even if confidence is medium
   - Better to decide and adjust than to remain stuck
