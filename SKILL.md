# UI Pattern Extension Skill

## Purpose
Analyze an existing product UI from screenshots, Figma frames, or codebase.

Infer the current design language, layout structure, component behavior, and interaction patterns.

Extend the product with new screens, flows, menus, or features while preserving the original product experience.

This is extension, not redesign.

---

## When to Use
Use this skill when extending an existing product.

Examples:
- Add a new menu item
- Create a new page matching current design
- Add a payment step
- Insert onboarding steps
- Add settings options
- Add modals / bottom sheets
- Extend landing page sections

---

## Supported Product Types
- Web app
- Mobile app
- SaaS dashboard
- Admin portal
- Landing page
- Payment flow
- Profile / Settings
- Modal / Bottom sheet / Drawer

---

## Core Philosophy
Ask:

"If the original designer added this feature, what would it look like?"

Never redesign unnecessarily.

---

## Inputs
Accept:
- Screenshots
- Figma frames
- Existing codebase
- Route structure
- Design system
- Product requirements

Priority:
1. Existing codebase
2. Figma
3. Screenshot
4. Written description

---

## Required Analysis

### Visual Structure
Analyze:
- layout hierarchy
- navigation pattern
- CTA placement
- spacing rhythm
- section grouping
- alignment logic

### Design Language
Preserve:
- colors
- typography
- border radius
- shadows
- icon style
- card patterns
- table/list styles
- form patterns
- modal behavior

### Product Patterns
Detect:
- reusable components
- naming conventions
- routing conventions
- page templates
- permission logic

---

## Implementation Rules

### Preserve Existing UI Grammar
Match:
- spacing
- typography
- buttons
- navigation
- interactions
- layouts

Do NOT:
- introduce conflicting design language
- redesign unrelated areas
- switch component libraries

---

### Minimal Change Strategy
Priority:
1. smallest safe change
2. preserve architecture
3. maximize reuse

---

### Reuse Before Creating
Reuse:
- templates
- cards
- tables
- filters
- search bars
- buttons
- modal patterns

---

### Feature Extension Rules
Include:
- default state
- empty state
- loading state
- success state
- error state
- disabled state
- edge cases

---

### Responsive Safety
Check:
- desktop
- tablet
- mobile if applicable

Copy nearest existing behavior if unclear.

---

## Workflow
1. Analyze existing product
2. Infer design rules
3. Plan extension
4. Identify affected files
5. Implement
6. Validate consistency

---

## Output Format
Return:
- Existing Pattern Analysis
- Inferred Design Rules
- Extension Plan
- Files Affected
- Implementation
- UX State Checklist
- Risks / Notes

---

## Example Prompt
Use ui-pattern-extension skill.

Task:
Add a new Payment History page.

Input:
Attached screenshot of current dashboard.

Requirements:
- preserve current design language
- reuse table style
- include empty/loading/error states
- do not redesign unrelated areas