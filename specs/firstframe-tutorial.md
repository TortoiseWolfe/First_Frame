# FirstFrame Tutorial

**STATUS**: Ready for `/wireframe` in new session

## Overview

A comprehensive tutorial demonstrating ALL capabilities of the `/wireframe` command. This meta-spec documents FirstFrame by building wireframes that showcase every feature variation.

## Marketing Context (embed in wireframes)

### The Wordplay
- **"First Frame"**: Opening shot of a movie - establish vision before building
- **"Specs"**: Specifications + glasses (clear vision)
- **"Frames"**: Wireframes that support specs (like glasses frames)

### The Value Proposition
- SVGs are text-based XML that LLMs can read and understand
- Wireframes become documentation for both humans AND machines
- AI reads SVG structure: "3-column layout, sidebar nav, data table, detail panel"

---

## Wireframes to Generate

### 01 - Onboarding Flow (Multi-Page Sequential)
**Canvas**: 1400x800 (standard)
**Theme**: Dark
**Purpose**: Demonstrates multi-page naming convention and flow indicators

#### 01-welcome.svg
- Hero section with FirstFrame logo and tagline
- "Get Started" CTA button
- Progress indicator: Step 1 of 3
- Desktop: centered content card
- Mobile: full-width content

#### 02-create-project.svg
- Form: Project name, description
- Template selector (cards)
- Progress indicator: Step 2 of 3
- "Back" and "Continue" buttons
- Desktop: 2-column form layout
- Mobile: stacked single column

#### 03-ready.svg
- Success checkmark animation
- "Your project is ready!" message
- Quick actions: View Wireframes, Read Docs, Fork to GitHub
- Progress indicator: Step 3 of 3 (complete)

---

### 02 - Dashboard States (State Variations)
**Canvas**: 1400x800 (standard)
**Theme**: Dark
**Purpose**: Demonstrates state naming convention and visual indicators

#### dashboard.svg (Default/Success State)
- 3-column layout: Sidebar | Main | Detail
- Sidebar: Project list with active selection
- Main: Wireframe grid with thumbnails
- Detail: Selected wireframe info, actions
- Data populated with realistic content

#### dashboard-loading.svg
- Same layout structure
- Skeleton placeholders instead of content
- Animated loading spinner in main area
- Disabled action buttons

#### dashboard-empty.svg
- Same layout structure
- Empty state illustration in main area
- "No wireframes yet" message
- "Create your first wireframe" CTA button

#### dashboard-error.svg
- Same layout structure
- Red error banner at top
- Error icon and message in main area
- "Retry" button
- Muted/disabled other elements

---

### 03 - Complex Form (Wide Canvas with Annotations)
**Canvas**: 1600x800 (wide)
**Theme**: Dark
**Purpose**: Demonstrates annotation margins, leader lines, vertical ordering

#### spec-editor.svg
- Desktop: Full-width form with sections
  - Feature metadata (name, priority, status)
  - User stories (add/remove)
  - Acceptance criteria (checkboxes)
  - Technical notes (textarea)
- Mobile: Sectioned accordion view

**Left Margin Annotations (Desktop)**:
- METADATA: Auto-save indicator
- STORIES: Drag to reorder
- CRITERIA: Validation rules
- NOTES: Markdown supported

**Right Margin Annotations (Mobile)**:
- ACCORDION: Tap to expand
- SWIPE: Delete gesture
- FAB: Quick add button

---

### 04 - Component Library (Reference)
**Canvas**: 1400x800 (standard)
**Theme**: Dark
**Purpose**: Shows all standard components with sizing

#### components.svg
Side-by-side showing Desktop | Mobile variants:

**Buttons**:
- Primary: 100x36 / 80x32, rx=6
- Secondary: outlined variant
- Icon button: 40x40 / 36x36

**Form Elements**:
- Text input: height=36 / 32, rx=6
- Textarea: multi-line
- Select dropdown
- Checkbox, Radio

**Cards & Lists**:
- Card: rx=8
- List item: rx=6
- Badge/pill: height=22/20, rx=11

**Avatars**:
- Large: r=24 / r=20
- Small: r=16 / r=14

**Status**:
- Success: #22c55e
- Warning: #eab308
- Error: #ef4444

---

### 05 - Light Theme Variant
**Canvas**: 1400x800 (standard)
**Theme**: Light
**Purpose**: Demonstrates `/wireframe-light` command

#### welcome-light.svg
- Same layout as 01-welcome.svg
- Light color palette:
  - Background: #f0f4f8
  - Panels: #ffffff
  - Borders: #e5e7eb
  - Text: #1f2937 (headings), #374151 (body)

---

## Acceptance Criteria

- [ ] Onboarding flow: 3 sequential wireframes with progress indicators
- [ ] Dashboard states: 4 variations (default, loading, empty, error)
- [ ] Wide canvas: Annotations in both margins with no crossing lines
- [ ] Component library: All standard sizes documented
- [ ] Light theme: At least one wireframe demonstrating alternate palette
- [ ] All wireframes added to viewer with proper navigation grouping

## Technical Notes

- Run `/wireframe specs/firstframe-tutorial.md` to generate
- Wireframes save to `docs/design/wireframes/[section-folder]/`
- Viewer updates in `docs/design/wireframes/index.html`
- Use `/wireframe-light` for section 05
