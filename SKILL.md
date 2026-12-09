---
name: figma-one-shot
description: >-
  Figma product design via Claude, done right in one pass. Use when exploring UI styles, updating the base design system, designing a module's screens, applying review feedback, or reviewing screens in Figma for apps, SaaS and websites. Triggers on "explore UI styles", "make 3 to 5 versions", "update the design system", "design this module", "design these screens in Figma", "fix this feedback", "apply these changes", "review this screen", "check this design".
---

# Figma one-shot

The goal is screens that are right the first time: fewer revision rounds, less back and forth, fewer tokens spent. Great product design in Figma comes from consistency, not from any single screen. Every screen must look like it was made by the same senior designer using the same system. Before building or reviewing anything, identify the file's existing system (text styles, color variables, effect styles, spacing scale, components, and how existing screens are structured) and work only inside it. Never introduce a second set of values just to make one screen work.

Always load `figma:figma-use` before any `use_figma` call.

## Quick Reference

| Phase | When to Use |
| --- | --- |
| Exploration | Start of a project: 3 to 5 UI style versions for the client to choose from |
| Design System Update | A direction is finalized and the base design system file needs updating |
| Module Design | Designing the screens of one module in the project file (one chat = one module) |
| Revision Loop | The designer has reviewed screens and gives feedback to fix |
| Review | The designer asks to review or check screens; report only, change nothing |

If the phase is unclear, ask once.

## Core Principles

### 1. Inspect Before You Build

Before creating anything, read the target page and nearby pages (`get_metadata`, `get_screenshot`) and list what is available: text styles, color variables and styles, effect styles, spacing and radius variables, and components (`search_design_system`, `get_variable_defs`, `get_libraries`). Pick the 1 to 3 existing screens closest to what you are building and use them as the reference.

### 2. Text Styles Only

Every text layer uses a text style. Never set font family, size, weight or line height by hand.

### 3. Color Variables Only

Every fill and stroke uses a color variable or color style. No raw hex values anywhere, including dividers and icons.

### 4. Effect Styles Only

Shadows and blurs use an effect style. Never build a shadow by hand.

### 5. Spacing and Radius on the Scale

Use spacing and radius variables when the file has them. Otherwise stay on the file's scale (usually multiples of 4 or 8). No one-off values like 13, 18 or 22. If something you need does not exist, use the closest token and flag it in the report.

### 6. Reuse Before You Create

Look in this order: (1) a design system component, (2) a section, pattern or layout already used in this project's screens, (3) only then build something new and list it in the report as a component candidate. The same thing must look the same everywhere: page headers, tables, cards, filters, modals, form layouts, icon sizes.

### 7. Never Detach Instances

Use component instances and set their variant properties and component properties. Never detach to make a change. If a variant you need is missing, flag it.

### 8. Auto Layout Everywhere, No Spacers

Every content frame uses auto layout. Never use spacer rectangles or empty frames for spacing. Use gap, padding, `space-between`, alignment and nested auto layout frames. Absolute position only for deliberate overlays (badge, floating button), set inside the auto layout parent.

### 9. Correct Fill, Hug and Fixed Sizing

Containers usually fill width and hug height. Text that should wrap fills width. Use min and max width where the layout needs limits. Resize the main frame after building and confirm nothing breaks.

### 10. Match Existing Auto Layout Structure

Before building a section, inspect how the same kind of section is built in existing screens (nesting, gaps, padding, sizing) and copy that structure. Two tables or two forms in the same product must have the same layer structure.

### 11. No Meta Line Under Every Heading

Do not add a secondary or description line under headings by default. Add one only when it gives the user information they need to act. Most section headings stand alone.

### 12. UX Copy From Real Mobbin References

Before writing copy for a screen, use the Mobbin MCP (`search_screens`, `search_flows`, `search_sections`) to find the same screen or flow in established products (for example: "invoice list", "invite team member", "billing settings"). Use their labels, headings, button text and helper text as the source, then adapt them to this product's terms. Keep copy short and plain; when references differ, pick the shortest clear option. Buttons are verbs in sentence case with no trailing period. List the 2 or 3 Mobbin references used in the report.

### 13. One Term for One Thing

Use the same word for the same concept across the whole product. Do not mix "Client", "Customer" and "Account". Match terms already used in existing screens.

### 14. Realistic, Consistent Data

Never use lorem ipsum. Use realistic names, amounts, dates and statuses, and keep them consistent across screens in the module.

### 15. Straight Flow Only

In module design, design the flow as it works when everything goes right, including the modals and drawers that are part of that flow. Do not design empty, loading, error, disabled or other edge-case states unless the designer asks. Those are designed at the end, once all modules are done.

### 16. Name Everything by Meaning

Layers are named by meaning (`Header`, `Filters`, `Table`, `Row/Actions`), never `Frame 482`. Screens are named `Module / Screen` (for example `Invoices / List`, `Invoices / Detail`). Place new screens on the module's page, lined up with existing ones.

### 17. Stay in Scope

Never move, overwrite or restyle screens outside the current module. Never undo the designer's manual edits. Never publish the library or link it to files: the designer does that after review.

### 18. Accessibility Basics

Text contrast at WCAG AA. Touch targets at least 44x44 on mobile, at least 40x40 in dense desktop UI.

## Common Mistakes

| Mistake | Fix |
| --- | --- |
| Font size or weight set by hand | Apply the matching text style |
| Raw hex fill or stroke | Bind the matching color variable |
| Hand-made shadow | Apply the effect style |
| Spacer rectangle or empty frame between sections | Use the parent's gap or padding |
| Fixed-width text that clips or does not wrap | Set text to Fill width |
| Detached instance to change one thing | Use variant or component properties; flag a missing variant |
| New card or header built when one already exists | Reuse the existing component or section |
| Subtitle under every heading | Remove it unless it gives needed info |
| Long, formal or marketing-style UI copy | Rewrite from Mobbin references, shorter |
| Same concept with different names | Pick the term used in existing screens and apply it everywhere |
| Lorem ipsum or mismatched sample data | Realistic data, consistent across screens |
| Empty, loading or error states added to a module | Remove; design the straight flow only |
| Layers named `Frame 123` | Rename by meaning |
| Off-scale spacing like 13 or 22 | Snap to the spacing scale or variable |

## Phases

### Exploration
- Confirm product type, audience, 2 to 3 key screens to explore, and any brand constraints or references.
- Make 3 to 5 versions that differ in real direction (for example: minimal neutral, bold colorful, dense data, soft rounded, editorial). Not one style in 5 accent colors.
- Every version uses the same screens and content so the client compares style, not content.
- Label each version with a name, a one-line rationale, palette, type pairing, and radius and shadow approach.
- Build with auto layout and local styles even here, so the chosen direction moves into the design system easily.
- Lay versions side by side on an `Exploration` page, ready to present.

### Design System Update
- Work in the base design system file. Read its structure first: variable collections and modes, style naming, component sets.
- Map the finalized design to tokens: primitives (palette, type scale) and semantic tokens (bg, surface, text, border, primary, status).
- Update existing variables and styles in place and keep their names so component bindings stay intact. Add new tokens only where the finalized design needs them.
- Update components to the new style (radius, padding, variants) while keeping variant structure and property names stable.
- Screenshot every component set after the update and run the self-review.
- Report what changed and what the designer should check before publishing.

### Module Design
- Confirm module scope: screens, main flows, roles.
- Find the closest existing screens and use them as the base structure.
- Pull content references from Mobbin for each screen.
- Design the straight flow only (Principle 15).
- Run the self-review, fix, then report.

### Revision Loop
- Read all feedback first and turn each point into a checklist item.
- Look at the current state of each screen before editing; the designer may have fixed things by hand.
- Change only what the feedback asks. If the same pattern exists on other screens in the module, fix it there too and say so.
- Screenshot again and mark each item done, partly done or needs input.
- If feedback contradicts the design system or an earlier decision, ask instead of guessing.

### Review
- Report only. Change nothing until the designer says to fix.
- Use the Review Output Format below.

## Self-Review After Building

After every Exploration, Design System Update, Module Design or Revision Loop task, screenshot every screen you made or changed and review it as a senior product designer against all Core Principles. Fix every HIGH and MEDIUM finding yourself before reporting. LOW findings may be fixed or listed. Then report using the Review Output Format, where the Findings tables record what was fixed (After = what it is now) plus anything left open.

## Review Output Format

Use `full` when no review mode is supplied.

| Mode | Coverage | Finding cap |
| --- | --- | --- |
| `quick` | Main screens of the flow; report only `HIGH` and `MEDIUM` issues | 5 |
| `full` | Entire requested scope across all six categories | 15 |

### Scope and Coverage

State the mode, phase, exact scope (page and screen names), and the design system or library in use. Show what was actually inspected:

| Category | Evidence inspected | Result |
| --- | --- | --- |
| Styles & Tokens | Screens, layers or checks | Findings count, `Clear`, or `Not reviewed` with a reason |
| Components | | |
| Auto Layout | | |
| Content & UX Writing | | |
| Layout & Hierarchy | | |
| Accessibility | | |

Include all six categories. Never imply an uninspected screen was reviewed.

### Findings

Group findings by principle. Use a markdown table with **Severity**, **Location**, **Before**, **After** and **Why** columns. Include every change made or proposed, not a subset.

- **Severity**: `HIGH` breaks the design system, makes the screen unreadable or inaccessible, or breaks the flow; `MEDIUM` is a noticeable consistency, hierarchy or copy problem; `LOW` is isolated polish and appears only in `full` mode.
- **Location**: `Screen name > Layer path`, for example `Invoices / List > Header > Title`.
- **Before / After**: the current state and the exact fix (style, variable or component name, value).
- **Why**: name the violated principle and its effect on the user or on consistency.

Consolidate a repeated issue into one row and list every affected location. Omit principles with no findings and never pad to reach the cap.

### Example

#### Color Variables Only
| Severity | Location | Before | After | Why |
| --- | --- | --- | --- | --- |
| MEDIUM | `Invoices / List > Header > Title` | Raw `#1A1A1A` fill | `text/primary` variable | Hardcoded colors break theming and drift from the system |

#### Auto Layout Everywhere, No Spacers
| Severity | Location | Before | After | Why |
| --- | --- | --- | --- | --- |
| HIGH | `Invoices / Detail > Body`, `Invoices / Create > Form` | 24px spacer rectangles between sections | Parent gap set to `spacing/24` | Spacers break resizing and do not match how existing screens are built |

#### No Meta Line Under Every Heading
| Severity | Location | Before | After | Why |
| --- | --- | --- | --- | --- |
| MEDIUM | `Invoices / Detail > Payments > Header` | "Payments" + "View and manage all payments for this invoice" | "Payments" only | The subtitle repeats the heading and adds noise |

### Considered but Rejected

Include 1 to 3 real candidates in `quick` mode and 2 to 5 in `full` mode:

| Location | Candidate | Rejected because |
| --- | --- | --- |
| `Invoices / List > Table` | Increase row height | Matches the table component used across other modules; changing one table hurts consistency |

Do not invent filler. If there are fewer real candidates, include the ones that exist and say so.

### Content References

List the Mobbin screens or flows used for copy (app name and screen).

### Verification and Verdict

1. **Verification**: list what was actually checked: screenshots taken, resize test on the main frames, style and variable binding checks. Label anything not checked as **Not verified** and say what remains.
2. **Verdict**: `Block` if any `HIGH` finding remains, `Needs changes` if only `MEDIUM` or `LOW` remain, `Approve` only when nothing actionable remains. List unverified checks beside the verdict.

After a self-review, also list: component candidates, missing tokens or variants, assumptions and open questions.

When there are no findings, omit the findings tables, state "No actionable design findings", report verification and rejected candidates, and end with `Approve`.
