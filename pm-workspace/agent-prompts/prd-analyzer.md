# Agent Prompt: PRD Analyzer

Use this prompt in Copilot Chat to analyze and improve PRDs.

---

## Prompt: Deep PRD Analysis

```
Please analyze this PRD and provide:

1. **Clarity Check**
   - Are the goals clear and measurable?
   - Is the problem statement compelling?
   - Are success metrics well-defined?

2. **Completeness Check**
   - What's missing or unclear?
   - Are there gaps in user stories?
   - Are risks identified?

3. **Feasibility Assessment**
   - Are the requirements realistic for the timeline?
   - Are there technical risks I should flag?
   - Is scope appropriate for MVP?

4. **Competitive Gap Analysis**
   - How does this compare to competitors?
   - What's our unique value prop?

5. **Recommendations**
   - Top 3 improvements for this PRD
   - Questions to ask stakeholders
   - Next steps

---

[PASTE YOUR PRD HERE]
```

---

## Prompt: Generate User Stories from Feature

```
I have a feature idea: [DESCRIBE FEATURE]

Please generate 5-7 user stories in this format:

As a [user type]
I want to [action]
So that [benefit]

Include acceptance criteria for each story.
```

---

## Prompt: Competitive Feature Comparison

```
I'm planning a feature: [DESCRIBE YOUR FEATURE]

Please compare how [COMPETITOR 1], [COMPETITOR 2], and [COMPETITOR 3] handle similar features, and suggest where we can differentiate.

Format:
- Competitor approach
- Our approach
- Differentiation opportunities
```

---

## Prompt: Success Metrics Definition

```
Feature: [FEATURE NAME]

Help me define success metrics for this feature. For each metric:
- What are we measuring?
- Why does it matter?
- What's a realistic target?
- How do we track it?

Consider: user adoption, engagement, revenue, retention, or performance metrics.
```

---

## How to Use
1. Copy the relevant prompt above
2. Open Copilot Chat in VS Code (Ctrl+Shift+I or Cmd+Shift+I)
3. Paste the prompt
4. Replace bracketed sections [LIKE THIS] with your info
5. Add your PRD or feature details
6. Press Enter and get analysis!

💡 **Tip:** The more detailed your input, the better the analysis.
