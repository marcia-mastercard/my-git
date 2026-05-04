# Quick Start Guide - Using Agents for PM Work

Welcome! Here's how to start using AI agents in VS Code to supercharge your PM workflow.

---

## 🚀 In 5 Minutes: Your First Agent Task

### Step 1: Open Copilot Chat
- **Windows:** Ctrl + Shift + I
- **Mac:** Cmd + Shift + I
- A chat panel opens on the right side of VS Code

### Step 2: Start with a Simple Prompt
Copy and paste this into the chat:

```
I'm working on a new feature idea. Here's the concept:

[DESCRIBE YOUR IDEA IN 2-3 SENTENCES]

Can you help me generate:
1. A clear problem statement
2. 5 user stories
3. 3 success metrics
4. Potential risks

Make it suitable for a PRD.
```

### Step 3: Edit and Use the Output
- Copy the generated content
- Paste it into a new file in your `pm-workspace/` folder
- Refine as needed

**Done! You've just used your first PM agent.**

---

## 📋 Common PM Tasks & Which Prompt to Use

| Your Task | Prompt File | Time |
|-----------|-------------|------|
| I have an idea, need a full PRD | `prd-generator.md` | 15 min |
| I have a PRD, need feedback | `prd-analyzer.md` | 10 min |
| I need to plan designs | `design-brief-helper.md` | 20 min |
| I need to compare with competitors | `prd-analyzer.md` (competitive analysis) | 15 min |
| I need a roadmap from features | `prd-generator.md` (roadmap prompt) | 20 min |

---

## 💡 Pro Tips

### Tip 1: Copy-Paste Workflow
1. Open a prompt file (e.g., `agent-prompts/prd-generator.md`)
2. Copy the prompt you want
3. Paste into Copilot Chat
4. Fill in the [BRACKETED] sections
5. Get instant output
6. Save the output to a new file

### Tip 2: Follow-Up Questions
After getting initial output, ask follow-ups:
- "Make this more concise"
- "Add details about [topic]"
- "What am I missing?"
- "How would a competitor approach this?"
- "Write this in an executive summary format"

### Tip 3: Context Helps
The more detail you provide, the better the agent's response:
- ✅ GOOD: "Feature to improve onboarding for enterprise customers by adding SSO"
- ❌ VAGUE: "Better onboarding feature"

### Tip 4: Iterate, Don't Perfect
- Use agents to generate **rough drafts** quickly
- Polish and refine them yourself
- This is 10x faster than starting from scratch

### Tip 5: Save Everything
- Create a file for each PRD, analysis, brief
- Use clear naming: `prd-feature-name.md`, `design-brief-feature-name.md`
- You can search and reference them later

---

## 🎯 Your First Week

**Monday:**
- [ ] Try `prd-generator.md` prompt with one of your ideas
- [ ] Create first PRD draft

**Wednesday:**
- [ ] Use `prd-analyzer.md` to review and improve the draft
- [ ] Share with team for feedback

**Friday:**
- [ ] Try `design-brief-helper.md` for prototype planning
- [ ] Plan next week's agent tasks

---

## 🤔 What Agents Can't Do (Yet)
- Create actual visual designs (Figma, etc.)
- Code implementations
- Attend meetings
- Make final decisions

## ✅ What Agents Are Great For
- Brainstorming and ideation
- Rapid document generation
- Analysis and research synthesis
- Feedback and iteration
- Competitive research summaries
- Roadmap planning

---

## 📚 Next Steps

1. **Bookmark the agent prompts** in VS Code sidebar
2. **Create your first PRD** using the generator prompt
3. **Join the Copilot community** for tips: https://github.com/features/copilot
4. **Experiment!** Try different prompt variations

---

## ❓ Questions?

If you get stuck:
1. **Try a simpler prompt** - start basic, then add complexity
2. **Give more context** - agents work better with detailed input
3. **Ask follow-ups** - refine the output by asking Copilot to adjust
4. **Break it down** - tackle one section at a time instead of whole PRD

---

**Remember:** The goal is to **work faster and smarter**, not to replace your judgment. Use agents as your research assistant and brainstorming partner!

Good luck! 🚀
