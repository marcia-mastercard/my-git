# Agent Prompt: Design Brief & Prototype Helper

Use this prompt in Copilot Chat to help create design briefs and prototype plans.

---

## Prompt: Generate Design Brief

```
I need a design brief for this feature: [FEATURE NAME]

**Feature Overview:** [1-2 SENTENCE DESCRIPTION]

**User Story:**
As a [USER TYPE]
I want to [ACTION]
So that [BENEFIT]

**Key Requirements:**
- [Requirement 1]
- [Requirement 2]
- [Requirement 3]

**Constraints:**
- [Timeline/Technical/Design constraints]

Please generate a design brief that includes:
1. Problem statement
2. User scenarios and flows (2-3 different use cases)
3. Key design principles
4. Wireframe description (text-based, what screens/components needed)
5. User interactions and flows
6. Edge cases to handle
7. Success criteria for design
8. Questions for design team

Make it actionable for designers.
```

---

## Prompt: Create User Flow Outline

```
I need to map out the user flow for: [FEATURE NAME]

**Entry Point:** [HOW DO USERS DISCOVER THIS?]

**Goal:** [WHAT DOES THE USER WANT TO ACCOMPLISH?]

**Current State:** [HOW DO THEY DO IT TODAY, IF AT ALL?]

**Key Steps User Must Take:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

Please create:
1. Step-by-step user flow (with decision points)
2. All screens/pages needed
3. Key components for each screen
4. Navigation between screens
5. Edge cases (errors, empty states, etc.)
6. Accessibility considerations
7. Mobile vs desktop differences (if any)

Format as a detailed description, not code.
```

---

## Prompt: Prototype Planning Guide

```
I want to create a prototype for: [FEATURE NAME]

**Scope:** MVP only - just the core user flow

**Users to Test:** [WHO WILL WE TEST WITH?]

**Key Questions:** [WHAT DO WE WANT TO LEARN?]

Please help me plan:
1. What screens/flows to include (MVP scope)
2. What to leave out of the prototype
3. Fidelity level recommendation (wireframe, lo-fi mockup, hi-fi)
4. Tools to use (Figma, Adobe XD, etc.)
5. Time estimate for build
6. Testing approach (5-7 user tests)
7. Success criteria for prototype testing

Keep it realistic - we need this quickly.
```

---

## Prompt: Interaction Design Specifications

```
I need detailed interaction specs for: [COMPONENT/FEATURE]

**What the user does:** [DESCRIBE INTERACTION]

**Context:** [WHERE IS THIS IN THE APP?]

**Goals:** [WHY IS THIS INTERACTION IMPORTANT?]

Please specify:
1. Click/tap targets (what's clickable?)
2. State changes (before/during/after)
3. Animations/transitions (if any)
4. Loading states
5. Error states (what if something goes wrong?)
6. Empty states (what if there's no data?)
7. Keyboard navigation
8. Mobile touch interactions
9. Accessibility requirements
10. Edge cases

Make it detailed enough for engineering to build.
```

---

## Prompt: Design Review Checklist

```
Please create a design review checklist for: [FEATURE NAME]

**Who's reviewing:** [ENGINEERS, PRODUCT, DESIGN]

**Key focus areas:** [WHAT'S MOST IMPORTANT?]

Please include:
1. Usability checks
   - Is the flow intuitive?
   - Are labels clear?
   - Is it accessible?

2. Consistency checks
   - Matches design system?
   - Consistent with existing patterns?

3. Technical feasibility
   - Can we build this?
   - Performance considerations?

4. Edge cases
   - Empty states covered?
   - Error states covered?
   - Edge cases handled?

5. Metrics & Analytics
   - Are we tracking the right metrics?
   - Do we know what success looks like?

Format as a checklist teams can use.
```

---

## How to Use
1. Copy the prompt that matches your design task
2. Open Copilot Chat (Ctrl+Shift+I on Windows, Cmd+Shift+I on Mac)
3. Paste and fill in the brackets
4. Share the output with design team
5. Iterate - ask follow-ups like:
   - "What about mobile?"
   - "Add error handling for..."
   - "Make this more specific for engineering"

💡 **Pro Tip:** Use these outputs as brief documents to share with your design and engineering teams before detailed design work begins.
