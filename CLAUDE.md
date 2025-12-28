# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this repository.

## Repository Purpose

This is a **planning template** for projects using the SpecKit workflow. It contains:
- Feature specifications
- SVG wireframes with interactive viewer
- Project constitution template

## Quick Workflow

```bash
/speckit.constitution   # Define project vision
/speckit.specify        # Create feature specs
/speckit.clarify        # Refine requirements
/wireframe              # Generate SVG wireframes
```

## Repository Structure

```
docs/
├── constitution-template.md    # Project vision template
├── research/                   # Market & user research placeholder
└── design/
    └── wireframes/             # Interactive SVG wireframe viewer

specs/
└── example-feature.md          # Feature specification template
```

## Generating Wireframes

Use `/wireframe` to generate SVGs from specs. The command:
1. Reads the spec to understand the feature
2. References `docs/design/wireframes/06-components/component-library.svg` for UI patterns
3. Creates SVG wireframes following the established style
4. Saves to `docs/design/wireframes/[feature-folder]/`
5. Updates `index.html` navigation

## Implementation Options

When users are ready to build:

**Option A**: Fork [ScriptHammer.com](https://scripthammer.com) - provides Next.js 15, React 19, Supabase, Tailwind foundation

**Option B**: Stay in FirstFrame - use full SpecKit workflow (`/speckit.plan`, `/speckit.tasks`, `/speckit.implement`)

## SpecKit Commands

| Command | Purpose |
|---------|---------|
| `/speckit.constitution` | Define project vision |
| `/speckit.specify` | Create feature specs |
| `/speckit.clarify` | Refine requirements |
| `/wireframe` | Generate SVG wireframes from specs |
| `/speckit.plan` | Design implementation |
| `/speckit.checklist` | Generate custom implementation checklist |
| `/speckit.tasks` | Generate task list |
| `/speckit.analyze` | Review spec quality |
| `/speckit.implement` | Execute implementation plan |
