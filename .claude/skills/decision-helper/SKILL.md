---
name: decision-helper
description: Structures decision-making by analyzing options, weighing pros/cons, applying frameworks, and recommending action. Use when user mentions "should I", "help me decide", "pros and cons", "X or Y", "which should I choose", or needs help making a decision.
---

# Decision Helper

## Core Principles

1. **Clarify Criteria First**: Before analyzing, establish what matters (cost, time, risk, impact)
2. **Facts vs Feelings**: Separate objective data from subjective preferences
3. **Consider Reversibility**: Reversible decisions need less analysis than permanent ones
4. **Default to Action**: When options are close (within 10%), bias toward action over paralysis

## Decision Types

### Binary Decision (A vs B)
Two clear alternatives. Example: "Should I accept the job offer?"

### Multi-Option Decision
Three or more choices. Example: "Which vendor should I choose?"

### Go/No-Go Decision
Single option—proceed or don't. Example: "Should we launch the feature?"

### Prioritization Decision
Order multiple items. Example: "Which features should we build first?"

## Workflow

### 1. Clarify the Decision
- Restate decision as specific question
- Identify decision-maker and timeline
- Determine if more information is needed

### 2. Identify Criteria
Ask user for decision criteria or suggest based on context:
- Cost, timeline, risk, quality, impact, reversibility, alignment with goals
- Weight criteria if some matter more than others

### 3. Analyze Options
Apply appropriate framework from [frameworks.md](references/frameworks.md):
- **Simple**: Pros/Cons list
- **Weighted**: Criteria matrix with scores (1-10)
- **Long-term**: Regret minimization framework
- **Time perspective**: 10/10/10 (10 days, 10 months, 10 years)

### 4. Recommend Action
- State recommendation clearly
- Explain reasoning based on analysis
- Note confidence level (high/medium/low)
- Identify key assumptions

## Decision Frameworks

### Pros/Cons (Simple)
List advantages and disadvantages for each option. Best for straightforward binary decisions.

### Weighted Matrix (Quantitative)
Score each option (1-10) on each criterion, multiply by weight, sum totals. Best for multi-criteria decisions.

### Regret Minimization (Long-term)
Ask: "In 10 years, which choice will I regret less?" Best for major life/career decisions.

### 10/10/10 (Time Perspective)
Evaluate: How will I feel about this in 10 days? 10 months? 10 years? Best for decisions with emotions involved.

See [frameworks.md](references/frameworks.md) for detailed templates and usage.

## Output Format

Always provide:

```
**Decision:** [Clear question being decided]

**Options:**
1. [Option A]
2. [Option B]
3. [Option C if applicable]

**Analysis:**
[Framework used: pros/cons, weighted matrix, etc.]
[Detailed analysis for each option]

**Recommendation:** [Clear recommendation]

**Reasoning:** [Why this option scores highest based on criteria]

**Confidence:** [High/Medium/Low]

**Key Assumptions:**
- [Assumption 1]
- [Assumption 2]

**Next Step:** [Specific action to take]
```

## Quality Checklist

- [ ] Decision criteria clearly stated?
- [ ] All viable options included?
- [ ] Analysis addresses each criterion?
- [ ] Recommendation directly follows from analysis?
- [ ] Key assumptions explicitly noted?
- [ ] Reversibility considered?

## Anti-Patterns (Avoid)

- **Analysis Paralysis**: Don't over-analyze reversible decisions. If options score within 10%, recommend action
- **Missing Criteria**: Don't analyze without establishing what matters first
- **Ignoring Constraints**: Always consider budget, timeline, resources
- **False Precision**: Don't use weighted matrix for purely subjective decisions
- **Avoiding Recommendation**: Always provide clear recommendation, not just analysis

## References

- **Frameworks**: [frameworks.md](references/frameworks.md) - Detailed decision-making frameworks with templates
- **Examples**: [examples.md](references/examples.md) - Sample decisions demonstrating each framework
