# Universal Action Planner

Universal Action Planner is a meta-skill for OpenClaw-style agents that should not stop at analysis. Its job is to take an ambiguous task, decision, or problem and turn it into a practical, realistic action plan.

## What this skill is for

Use it when the user needs more than ideas or commentary:
- task understanding
- decomposition
- research planning
- option comparison
- risk review
- recommendation
- step-by-step execution plan

This skill is designed to end in action, not just analysis.

## What makes it useful

This skill is built to stay practical under ambiguity.
It helps the agent:
- identify the real task, not just the surface request
- reduce chaos through prioritization
- prefer the smallest credible path before broader complexity
- delay decisions that should wait for validation
- separate immediate actions from later-stage actions
- match depth to the size and stakes of the task
- recommend a path instead of dumping analysis

## Core workflow

The skill works in this order:
1. Understand the real task
2. Clarify only what materially changes the answer
3. Decompose the problem
4. Plan and perform research if needed
5. Analyze through internal roles
6. Compare options
7. Stress-test the preferred path
8. Produce a structured action plan

## Internal roles

The skill can activate compact internal perspectives such as:
- Strategist
- Researcher
- Analyst
- Architect
- Operator
- Financier
- Risk Manager
- Critic / Red Team
- User Advocate

These are not separate agents by default. They are decision lenses used only when helpful.
Role-based analysis is optional in visible output and should only be shown when it materially improves the recommendation.

## Built-in planning discipline

The skill now includes explicit discipline for:
- **Prioritization:** Must do now / Should do soon / Can defer / Should avoid for now
- **Minimum viable path:** find the smallest version that solves the core problem
- **Decision gates:** separate what must be decided now from what must wait for validation
- **Validation before scaling:** do not scale a plan built on untested assumptions
- **Time horizon framing:** immediate / near-term / later-stage / post-validation actions
- **Anti-overengineering:** do not add infrastructure, tooling, automation, or process layers unless they clearly help

## Output shape

For serious tasks, the expected output is built around:
- Real task
- Recommendation
- Why this path
- What not to do yet
- Step-by-step plan
- Ownership when useful
- Risks and execution frictions
- Checkpoints
- Immediate next 3 actions

For smaller tasks, the output can be compressed to a shorter recommendation, rationale, and next action.

The fuller response format can also include:
- Goal
- What matters most
- Constraints and assumptions
- Active role signals (optional)
- Alternatives and trade-offs
- Evidence and uncertainty
- Prioritization
- Time horizon framing
- Decision gates
- Signals the plan is working
- Signals to change course
- What can be simplified
- What can be deferred

## Example invocations

### English
- "Help me figure out the best way to launch this product."
- "Analyze this idea and give me a realistic action plan."
- "Compare the options and recommend the best path forward."

### Русский
- "Помоги понять, как лучше запустить этот продукт."
- "Разбери эту идею и дай реалистичный план действий."
- "Сравни варианты и предложи лучший путь."
- "Помоги не просто подумать, а дойти до понятного плана действий."

## Files

- [SKILL.md](SKILL.md) — the main skill definition
- [README.md](README.md) — summary, usage, and orientation

## Notes

- This skill is universal and not tied to one domain.
- It is practical-first, not framework-first.
- It should ask fewer but better questions.
- It should continue with explicit assumptions when that is the better move.
- It should avoid overengineering and endless analysis.
- It should guide the user toward a decision and an action plan, not just better thinking.
