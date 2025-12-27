# FirstFrame

> Project planning template with SpecKit specifications and interactive wireframe viewer.

**See your project clearly from the first frame.** Plan features with specs and wireframes before writing code.

## What is FirstFrame?

FirstFrame is a planning-first development template. It helps you:

1. **Define** your project vision (constitution)
2. **Specify** features with user stories and acceptance criteria
3. **Visualize** UI with SVG wireframes
4. **Feed** all this context to an LLM for implementation

The specs and wireframes you create become excellent context for AI-assisted development.

## [View Example Wireframes](https://tortoisewolfe.github.io/First-Frame/design/wireframes/)

Interactive wireframe viewer showing the template structure.

## Quick Start

```bash
# 1. Fork this repo for your project

# 2. Define your project vision
/speckit.constitution

# 3. Create feature specifications
/speckit.specify

# 4. Plan implementation
/speckit.plan

# 5. Generate tasks
/speckit.tasks
```

## Workflow

```
Constitution → Specs → Wireframes → LLM Context → Code
     ↓           ↓          ↓            ↓          ↓
  Vision     Features    Visuals     Rich AI    Implementation
                                     Prompts    (ScriptHammer)
```

## Structure

```
FirstFrame/
├── docs/
│   ├── constitution-template.md   # Project vision template
│   ├── research/                  # Market & user research
│   └── design/
│       └── wireframes/            # SVG wireframes + viewer
├── specs/
│   └── example-feature.md         # Feature spec template
└── CLAUDE.md                      # AI assistant guidance
```

## Implementation

Once planning is complete, use [ScriptHammer.com](https://scripthammer.com) as your implementation base:

- Next.js 15 + React 19
- Supabase (auth, database, storage)
- Tailwind CSS + shadcn/ui
- Docker-first development

Your FirstFrame specs and wireframes provide the context. ScriptHammer provides the code foundation.

## SpecKit Commands

| Command | Purpose |
|---------|---------|
| `/speckit.constitution` | Define project vision and principles |
| `/speckit.specify` | Create feature specifications |
| `/speckit.clarify` | Refine specs with clarifying questions |
| `/speckit.plan` | Generate implementation plan |
| `/speckit.tasks` | Create actionable task list |
| `/speckit.analyze` | Review spec quality and consistency |

## Why "FirstFrame"?

- **First Frame** of a movie - start at the beginning
- **Specs** (specifications) + **Frames** (wireframes) = glasses for project vision
- See clearly before you build

---

*Planning template for AI-assisted development*
