# FirstFrame Tutorial

**STATUS**: Ready for `/wireframe` in new session

## Overview

A comprehensive tutorial demonstrating ALL capabilities of the `/wireframe` command. This meta-spec documents FirstFrame by building wireframes that showcase every feature variation while telling the FirstFrame story.

---

## The FirstFrame Story

### The Opening

> Every great film starts with a single frame.
>
> Before the action, before the drama, before the audience gasps - there's that first image that sets everything in motion.
>
> Building software should work the same way.

### The Storyboard

Every movie starts with a storyboard - rough sketches that visualize scenes before filming begins. Directors don't shoot first and figure out the story later. They plan every shot.

**Wireframes are your storyboard.** They're the visual planning that happens before code.

### The Wordplay

**"First Frame"** - Like the opening shot of a movie, you need to establish your vision before the story unfolds. Start at the beginning. See the whole picture before you build it.

**"Specs"** - These are your specifications, the detailed requirements that define what you're building. But specs are also glasses - the lenses through which you see your project with crystal clarity.

**"Frames"** - The wireframes that hold your vision in place. Just like glasses have frames that support the lenses, your UI wireframes provide the structure that supports your specifications. They're the skeleton that gives shape to your ideas.

### The Formula

**Specs + Frames = clear vision, properly supported.**

### The Call to Action

**Stop coding before you know what you're building.**

See your project clearly from the first frame.

---

## Features vs Specs

| Term | Definition |
|------|------------|
| **Feature** | The idea - what you want to build (natural language description) |
| **Spec** | The specification - structured requirements derived from the feature |

You start with a feature description, then `/specify` transforms it into a structured spec with user stories, acceptance criteria, and technical details.

---

## The Workflow (extends GitHub SpecKit)

FirstFrame extends [GitHub's SpecKit](https://github.com/github/spec-kit) with a two-phase workflow and a critical review checkpoint.

### Phase 1: Vision & Design

```
Feature idea (natural language)
    ↓
/specify    → Create structured spec from feature
    ↓
/clarify    → Refine requirements, fill gaps
    ↓
/wireframe  → Visualize the UI (SVG)
    ↓
════════════════════════════════════
   ⛔ HARD STOP - REVIEW CHECKPOINT
════════════════════════════════════
```

**Review with stakeholders before proceeding.** The wireframe is your last chance to validate vision before committing to implementation.

### Phase 2: Implementation

```
/plan       → Design implementation approach
    ↓
/checklist  → Generate implementation checklist
    ↓
/tasks      → Create task breakdown
    ↓
/analyze    → Review spec quality & consistency
    ↓
/implement  → Execute the plan
```

### Why the Hard Stop?

Once you proceed to `/plan`, you're building what you designed. The wireframe review ensures everyone agrees on the vision before code is written.

---

## Why SVG Wireframes?

SVGs are text-based XML. When you create wireframes as SVGs, you're not just making pretty pictures - you're generating structured, semantic context that an LLM can actually understand.

Your AI assistant can read an SVG and know:
> "This is a 3-column layout. The sidebar has navigation. The main content has a data table. The detail panel shows the selected item."

That's infinitely more useful than describing your UI in prose.

**The wireframe becomes documentation that both humans AND machines can understand.**

---

## What's Included

FirstFrame comes with everything you need to start planning:

- **Interactive Wireframe Viewer** - Pan, zoom, keyboard navigation. View your wireframes in context with an elegant dark-themed interface.
- **Component Library** - Buttons, forms, cards, tables, status indicators. Use these patterns as starting points.
- **GitHub's SpecKit Built-In** - Define specs, clarify requirements, generate wireframes, plan implementation - all with simple slash commands.
- **Dark and Light Themes** - Generate wireframes in either theme to match your project's aesthetic.
- **Responsive from Day One** - Plan your mobile experience alongside desktop from the first frame.

---

## When You're Ready to Build

Your specs and wireframes become the blueprint. Two paths forward:

**Option A: Fork ScriptHammer**
https://scripthammer.com provides a ready-to-use foundation with Next.js 15, React 19, Supabase, and Tailwind. Your FirstFrame planning artifacts become rich context for implementation.

**Option B: Stay in FirstFrame**
Use the full SpecKit workflow right here: `/speckit.plan`, `/speckit.tasks`, `/speckit.implement`. Your specs and wireframes guide development without switching repos.

---

## Wireframes to Generate

### 01 - Onboarding Flow (Multi-Page Sequential)
**Canvas**: 1400x800 (standard)
**Theme**: Dark
**Purpose**: Demonstrates multi-page naming convention and flow indicators

#### 01-welcome.svg
**Hero messaging to embed:**
- Headline: "Every great film starts with a single frame"
- Subhead: "See your project clearly before writing code"
- CTA: "Get Started"

**Layout:**
- Desktop: Centered hero card with FirstFrame logo, headline, subhead, CTA button
- Mobile: Full-width stacked layout
- Progress indicator: Step 1 of 3 (dots or bar)
- Footer: "Stop coding before you know what you're building"

#### 02-create-project.svg
**Content to embed:**
- Section header: "Define Your Vision"
- Form fields: Project name, Description
- Template cards: "Blank Canvas", "SaaS Starter", "Portfolio"

**Layout:**
- Desktop: 2-column (form left, template selector right)
- Mobile: Stacked single column
- Progress indicator: Step 2 of 3
- Navigation: "Back" and "Continue" buttons

#### 03-ready.svg
**Messaging to embed:**
- Success headline: "Your project is ready!"
- Subhead: "Specs + Frames = clear vision, properly supported"
- Quick actions as cards with icons

**Layout:**
- Desktop: Centered success card with animated checkmark
- Mobile: Full-width with stacked action buttons
- Quick actions: "View Wireframes", "Read Docs", "Fork to GitHub"
- Progress indicator: Step 3 of 3 (complete state)

---

### 02 - Dashboard States (State Variations)
**Canvas**: 1400x800 (standard)
**Theme**: Dark
**Purpose**: Demonstrates state naming convention and visual indicators

#### dashboard.svg (Default/Success State)
**Content to show:**
- Sidebar: Project list ("My First App", "Portfolio Site", "SaaS MVP")
- Main grid: Wireframe thumbnails with titles
- Detail panel: Selected wireframe info, "Edit", "Export" actions
- Header: "FirstFrame" logo, search, user avatar

**Layout:**
- 3-column: Sidebar (200px) | Main (440px) | Detail (240px)
- Realistic data populated throughout
- Active selection state on sidebar item and grid item

#### dashboard-loading.svg
**Visual treatment:**
- Same 3-column structure
- Skeleton placeholders (animated pulse rectangles) for all content
- Animated loading spinner (medium size) centered in main area
- All action buttons show disabled state (opacity 0.4)
- Header remains visible (not skeleton)

#### dashboard-empty.svg
**Messaging to embed:**
- Empty state illustration (simple geometric shapes suggesting wireframes)
- Headline: "No wireframes yet"
- Subhead: "Start with your first frame"
- CTA: "Create Wireframe" button (primary style)

**Layout:**
- Same 3-column structure
- Empty sidebar shows "No projects" state
- Main area centered empty state
- Detail panel hidden or minimal

#### dashboard-error.svg
**Messaging to embed:**
- Error banner at top: "Unable to load wireframes"
- Error icon (triangle with exclamation) in main area
- Message: "Something went wrong. Please try again."
- CTA: "Retry" button

**Visual treatment:**
- Red accent color (#ef4444) for error elements
- Muted/disabled appearance on other elements
- Same 3-column structure maintained

---

### 03 - Complex Form (Wide Canvas with Annotations)
**Canvas**: 1600x800 (wide)
**Theme**: Dark
**Purpose**: Demonstrates annotation margins, leader lines, vertical ordering

#### spec-editor.svg
**Desktop form sections (top to bottom):**
1. **Feature metadata** - Name input, Priority dropdown, Status badge
2. **User stories** - List with "As a... I want... So that..." format, add/remove buttons
3. **Acceptance criteria** - Checkbox list, validation indicators
4. **Technical notes** - Textarea with markdown hint

**Mobile accordion view:**
- Each section as collapsible accordion
- FAB (floating action button) for quick add
- Swipe-to-delete gesture hint on list items

**Left Margin Annotations (pointing to Desktop):**
| Annotation | Target | Y-order |
|------------|--------|---------|
| AUTO-SAVE | Metadata section | top |
| DRAG TO REORDER | User stories list | middle-top |
| VALIDATION | Acceptance criteria | middle-bottom |
| MARKDOWN | Technical notes | bottom |

**Right Margin Annotations (pointing to Mobile):**
| Annotation | Target | Y-order |
|------------|--------|---------|
| TAP TO EXPAND | Accordion headers | top |
| SWIPE DELETE | List items | middle |
| QUICK ADD | FAB button | bottom |

**Critical**: Order annotations top-to-bottom matching target Y positions to prevent crossing lines.

---

### 04 - Component Library (Reference)
**Canvas**: 1400x800 (standard)
**Theme**: Dark
**Purpose**: Shows all standard components with sizing annotations

#### components.svg
**Layout**: Side-by-side columns with headers "DESKTOP" | "MOBILE"

**Buttons section:**
| Component | Desktop | Mobile | Notes |
|-----------|---------|--------|-------|
| Primary | 100x36, rx=6 | 80x32, rx=6 | Gradient fill |
| Secondary | 100x36, rx=6 | 80x32, rx=6 | Outlined |
| Icon button | 40x40, rx=6 | 36x36, rx=6 | Centered icon |
| FAB | r=28 | r=24 | Floating action |

**Form Elements section:**
| Component | Desktop | Mobile | Notes |
|-----------|---------|--------|-------|
| Text input | h=36, rx=6 | h=32, rx=6 | With label |
| Textarea | h=80, rx=6 | h=72, rx=6 | Multi-line |
| Select | h=36, rx=6 | h=32, rx=6 | With chevron |
| Checkbox | 18x18 | 16x16 | With label |
| Radio | r=9 | r=8 | With label |

**Cards & Lists section:**
| Component | Desktop | Mobile | Notes |
|-----------|---------|--------|-------|
| Card | rx=8 | rx=8 | With shadow |
| List item | h=48, rx=6 | h=44, rx=6 | With chevron |
| Badge/pill | h=22, rx=11 | h=20, rx=10 | Status colors |

**Avatars section:**
| Component | Desktop | Mobile | Notes |
|-----------|---------|--------|-------|
| Large | r=24 | r=20 | Profile |
| Small | r=16 | r=14 | Inline |

**Status Colors section:**
- Success: #22c55e (green)
- Warning: #eab308 (yellow)
- Error: #ef4444 (red)
- Info: #8b5cf6 (violet)

---

### 05 - Light Theme Variant
**Canvas**: 1400x800 (standard)
**Theme**: Light (use `/wireframe-light`)
**Purpose**: Demonstrates alternate color palette

#### welcome-light.svg
**Same layout as 01-welcome.svg** with light color palette:

| Element | Color |
|---------|-------|
| Background | #f0f4f8 (light gray-blue) |
| Panels | #ffffff (white) |
| Borders | #e5e7eb (gray-200) |
| Headings | #1f2937 (gray-800) |
| Body text | #374151 (gray-700) |
| Muted text | #6b7280 (gray-500) |
| Primary | #6366f1 (indigo) |
| Accent | #8b5cf6 (violet) |

**Same messaging:**
- Headline: "Every great film starts with a single frame"
- Subhead: "See your project clearly before writing code"
- CTA: "Get Started"
- Footer: "Stop coding before you know what you're building"

---

## Acceptance Criteria

- [ ] Onboarding flow: 3 sequential wireframes with progress indicators and marketing messaging
- [ ] Dashboard states: 4 variations (default, loading, empty, error) with appropriate visual treatments
- [ ] Wide canvas: Annotations in both margins with no crossing lines (vertical ordering)
- [ ] Component library: All standard sizes documented with Desktop/Mobile columns
- [ ] Light theme: At least one wireframe demonstrating alternate palette
- [ ] All wireframes added to viewer with proper navigation grouping
- [ ] Marketing story embedded throughout (headlines, taglines, CTAs from this spec)

## Technical Notes

- Run `/wireframe specs/firstframe-tutorial.md` to generate dark theme wireframes
- Run `/wireframe-light specs/firstframe-tutorial.md` for section 05
- Wireframes save to `docs/design/wireframes/[section-folder]/`
- Viewer updates in `docs/design/wireframes/index.html`
- Expected folders: `01-onboarding/`, `02-dashboard/`, `03-spec-editor/`, `04-components/`, `05-light/`
