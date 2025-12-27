# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this repository.

## Repository Purpose

This is a **planning template** for projects using the SpecKit workflow. It contains:
- Feature specifications
- SVG wireframes with interactive viewer
- Project constitution template

**Implementation happens in a separate codebase** (fork [ScriptHammer.com](https://scripthammer.com) for a ready-to-use foundation).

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

## SpecKit Workflow

This repo uses SpecKit for structured feature planning:

```bash
# Install/update SpecKit
./specify

# Planning workflow
/speckit.constitution   # Define project vision
/speckit.specify        # Create feature specification
/speckit.clarify        # Clarify requirements
/speckit.plan           # Design implementation approach
/speckit.tasks          # Generate task list
/speckit.analyze        # Review spec quality
```

## Key Context

- **Purpose**: Planning before implementation
- **Output**: Specs + wireframes that become LLM context
- **Implementation base**: [ScriptHammer.com](https://scripthammer.com) template
- **Tech stack** (for ScriptHammer): Next.js 15, React 19, Supabase, Tailwind

## Workflow Tips

### Starting a New Project
1. Fork this repo
2. Run `/speckit.constitution` to define vision
3. Create feature specs with `/speckit.specify`
4. Add wireframes to `docs/design/wireframes/`
5. Use specs + wireframes as context for implementation

### Wireframe Conventions
- Use SVG format for scalability
- Include annotation boxes for developer notes
- Follow the component library patterns in `06-component-library.svg`

### Spec Conventions
- One file per feature
- Include user stories with acceptance criteria
- Reference wireframes by path
- Keep technical notes for implementers

## Related Resources

- [ScriptHammer.com](https://scripthammer.com) - Implementation template
- [SpecKit](https://github.com/speckit) - Specification workflow tools
