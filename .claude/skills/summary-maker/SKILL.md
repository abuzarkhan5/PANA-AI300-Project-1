---
name: summary-maker
description: Condenses documents, articles, emails, and long content into key points, TLDRs, executive summaries, or action-focused summaries. Use when user mentions "summarize this", "tldr", "key takeaways", "main points", "quick summary", "executive summary", or needs condensed version of content.
---

# Summary Maker

## Core Principles

1. **Preserve Meaning**: Capture core message without distortion
2. **Lead with Main Point**: Most important information first
3. **Keep Facts Accurate**: Numbers, dates, names must be exact
4. **Match Requested Length**: Respect user's length preference
5. **No Opinions**: Only what's in source material, never add interpretation

## Summary Types

### TLDR (Too Long; Didn't Read)
1-2 sentences capturing the absolute essence. For quick scanning.

### Key Points
3-7 bullets highlighting main ideas. Most common format.

### Executive Summary
Opening paragraph (main point + context) + supporting bullets. For decision-makers.

### Action-Focused
Tasks/decisions with owners, deadlines, and context. For meetings/emails.

## Workflow

1. **Identify Type**: Determine which summary format user needs
2. **Choose Format**: Select appropriate structure from [templates.md](references/templates.md)
3. **Extract Key Info**: Pull main points, facts, actions
4. **Deliver**: Present summary with metadata

## Length Guidelines

| Original Length | TLDR | Key Points | Executive |
|----------------|------|------------|-----------|
| 1 page | 1-2 sentences | 3 bullets | Short paragraph |
| 5 pages | 2 sentences | 5 bullets | Paragraph + 5 bullets |
| 10+ pages | 2-3 sentences | 7 bullets | Paragraph + sections |

Adjust based on complexity and user needs.

## Quality Checklist

- [ ] Main point in first sentence/bullet?
- [ ] All critical facts included (numbers, dates, names)?
- [ ] No filler words or phrases?
- [ ] Actions have clear owners and deadlines?
- [ ] Accuracy preserved from original?

## Anti-Patterns (Never Do This)

- **Adding Opinions**: Only summarize what's present, don't interpret
- **Meta Descriptions**: Avoid "This document discusses..." or "The author explains..."
- **Missing Numbers/Dates**: Always include specific data points
- **Vague Actions**: "Follow up" without who/when/what
- **Burying the Lead**: Don't save main point for last

## Output Format

Always provide:

```
**Summary Type:** [TLDR/Key Points/Executive/Action-Focused]

[Summary content]

---
**Original Length:** [X pages/words]
**Summary Length:** [Y sentences/bullets/words]
**Compression:** [Z%]
```

## References

- **Templates**: [templates.md](references/templates.md) - Structured formats for each summary type
- **Examples**: [examples.md](references/examples.md) - Sample summaries demonstrating principles
