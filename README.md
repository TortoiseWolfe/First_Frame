# FirstFrame

> Project planning template with SpecKit specifications and interactive wireframe viewer.

**See your project clearly from the first frame.** Plan features with specs and wireframes before writing code.

## [View Example Wireframes](https://tortoisewolfe.github.io/First-Frame/docs/design/wireframes/)

Interactive wireframe viewer demonstrating the template structure.

## What is FirstFrame?

FirstFrame is a planning-first development template. It helps you:

1. **Define** your project vision (constitution)
2. **Specify** features with user stories and acceptance criteria
3. **Visualize** UI with SVG wireframes
4. **Feed** all this context to an LLM for implementation

The specs and wireframes you create become excellent context for AI-assisted development.

## Quick Start

```bash
# 1. Fork this repo for your project

# 2. Define your project vision
/speckit.constitution

# 3. Create feature specifications
/speckit.specify
```

That's it! Your specs become the foundation for everything else.

## Creating Wireframes from Specs

Once you have specs, ask Claude to generate SVG wireframes:

> "Based on my spec for [feature], create an SVG wireframe showing the [list view / form / dashboard]. Follow the patterns in `06-component-library.svg`."

Save wireframes to `docs/design/wireframes/` and add navigation links to `index.html`.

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

## Moving to Implementation

When you're ready to build, you have options:

**Option A: Fork ScriptHammer**
[ScriptHammer.com](https://scripthammer.com) provides a ready-to-use foundation (Next.js 15, React 19, Supabase, Tailwind). Your FirstFrame specs and wireframes become rich context for implementation.

**Option B: Stay in FirstFrame**
Continue using this repo with SpecKit's full workflow (`/speckit.plan`, `/speckit.tasks`, `/speckit.implement`). Your specs and wireframes guide development right here.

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
