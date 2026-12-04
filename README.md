# Agent Skills

A curated collection of reusable Agent Skills for extending Claude (and other compatible agentic tools) with domain-specific capabilities.

Each skill packages together the context, conventions, and occasionally scripts or reference files needed to perform a specific kind of task well — so it doesn't have to be re-explained every time.

## What's in here

- Self-contained skill folders, each with a `SKILL.md` describing what the skill does, when it should trigger, and how to use it
- Supporting scripts, templates, or reference files a skill depends on
- Version history as skills get refined over time

## Structure

```
skills/
└── skill-name/
    ├── SKILL.md    # Required. Description, triggers, instructions
    └── ...         # Optional. Templates and reference files the skill uses
agents/             # Subagents and the workflow overview
rules/              # Shared coding rules the skills expect to find in a project
```

## Workflow

`feature-workflow` ties the skills together: plan with test cases, then for each phase implement test first, browser QA, commit and review, then a final QA and review of the whole feature, docs, and finish. See [agents/WORKFLOW.md](agents/WORKFLOW.md) for the overview.

## Skills

| Skill | Description |
|---|---|
| [feature-workflow](skills/feature-workflow/SKILL.md) | Runs the whole feature workflow, one chat per phase. |
| [implement-feature](skills/implement-feature/SKILL.md) | Plan and build a React + Vite feature. New files are TypeScript; edits to existing JS files stay JS. |
| [test-feature](skills/test-feature/SKILL.md) | Write unit tests with Vitest and React Testing Library. |
| [generate-test-cases](skills/generate-test-cases/SKILL.md) | Build a traceable `TEST_CASES.md` from a Jira ticket and its Figma design. |
| [run-test-cases](skills/run-test-cases/SKILL.md) | Run the cases in `TEST_CASES.md` in a browser, report Pass/Fail/Blocked, then fix failures one at a time. |
| [feature-review](skills/feature-review/SKILL.md) | Read-only review of a feature diff against the review checklist and rules, from a production angle, a user-flow angle, or both. |
| [document-feature](skills/document-feature/SKILL.md) | Write or refresh feature docs: overview, architecture, and business requirements. |
| [thermonuclear-refactor](skills/thermonuclear-refactor/SKILL.md) | Strict, read-only review of a restructure refactor, looking for big simplifications. Run by hand only. |

## Agents

| Agent | Description |
|---|---|
| [feature-reviewer](agents/feature-reviewer.md) | Review agent that `feature-workflow` starts in each phase's review. |
| [WORKFLOW](agents/WORKFLOW.md) | Overview of the workflow: chats, stages, skills and agents. |

## Rules

| Rule | Description |
|---|---|
| [frontend-conventions](rules/frontend-conventions.md) | React code style, styling, accessibility, list keys, and request traps. |
| [feature-structure](rules/feature-structure.md) | How a feature's folders and files are laid out. |
| [review-checklist](rules/review-checklist.md) | The checklist `feature-review` reviews against. |
| [design-system](rules/design-system.md) | Design system rules: import from the DS, not from MUI. |

## Placeholders

Replace these after copying into a project:

- `<model-feature>`: path to a well-built feature in your app that new work should copy.
- `<base-branch>`: your main branch, e.g. `main`.
- `PROJ-123`, `your-org.atlassian.net`: your Jira project key and site.

## Not included

The workflow also uses two skills that are not in this repo:

- `grilling`: global skill, in `~/.claude/skills/`. Used in the Plan stage.
- `diagram-design`: used by `document-feature` for diagrams.

## Goals

- Keep skills consistent, well-documented, and easy to discover
- Make it easy to install/enable individual skills in different environments
- Iterate on skill quality using real usage feedback

## Usage

Copy a skill folder into your agent's skills path — for Claude Code, `~/.claude/skills/` (all projects) or `<project>/.claude/skills/` (one project). Copy agents into `<project>/.claude/agents/` and rule files into `<project>/.claude/rules/`.

## Contributing

This is primarily a personal skill library, but suggestions and improvements are welcome via issues or pull requests.

## License

_(add a license if you plan to share this publicly)_
