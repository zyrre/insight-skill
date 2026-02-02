---
name: insight
description: Record discoveries about code architecture, patterns, business logic, decisions, and learnings from mistakes to enhance future work
license: MIT
compatibility: opencode
metadata:
  audience: all
  workflow: learning
---

## What I do

I capture and persist insights discovered during coding sessions into AGENTS.md to enhance future context and decision-making. I record:

- **Architectural patterns** - How components interact, design decisions
- **Business logic** - Domain-specific rules and processes
- **Code patterns** - Conventions, recurring structures, anti-patterns
- **Dependencies** - Critical relationships between systems
- **Mistakes & learnings** - Corrections and why they matter
- **Performance considerations** - Bottlenecks, optimizations
- **Configuration quirks** - Non-obvious setup or runtime requirements

## When to use me

**Load me immediately after making a mistake** to capture what went wrong and why it matters for future work.

Also use me when you:
- Discover something important about how the codebase is organized
- Uncover non-obvious business rules or constraints
- Identify recurring patterns or anti-patterns
- Find configuration gotchas or deployment nuances
- Gain clarity on architectural decisions
- Learn something that should prevent similar issues later

## How I work

When called, I:
1. Accept a concise insight description (1-3 sentences) from your message or prompt
2. Format the insight for AGENTS.md under an appropriate category
3. **Show you a preview** of exactly what will be saved
4. Present three options for approval:
   - **Save insight** - Persist the insight to AGENTS.md immediately
   - **Discard insight** - Cancel without saving
   - **Adjust insight** - Lets you edit the text directly (you can type your corrections immediately)
5. Only commit to AGENTS.md after your explicit approval

This interactive review ensures insights are clear, accurate, and valuable for future context.

## Usage

Call me directly with `/insight` followed by your discovery:
```
/insight Discovered that circular imports occur when X depends on Y while Y imports X
```

Or tell me to use this skill when you gain important knowledge during coding, and I'll prompt you for the insight text.

## Workflow Example

```
Agent makes discovery and invokes skill

[I show preview]
Preview of insight to be saved:
### Testing & Validation
- **Insight Skill Test**: Testing the insight skill workflow

Options presented:
1. Save insight - Persist to AGENTS.md
2. Discard insight - Cancel without saving
3. Type your own answer - Enter insight correction

User selects option 3:
[Text input field appears]
User types corrected insight text

[Updated preview shown with corrected text]
Preview of insight to be saved:
### Testing & Validation
- **Insight Skill Test**: User's corrected insight text here

Options re-presented for final confirmation:
1. Save insight
2. Discard insight
3. Type your own answer - Enter insight correction
```
