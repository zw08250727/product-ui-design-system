---
name: product-ui-design-system
description: Use when designing or implementing product UI for web apps, SaaS tools, AI workspaces, dashboards, admin systems, learning tools, commerce flows, modals, panels, forms, cards, navigation, or agent/chat interfaces.
---

# Product UI Design System

## Core Intent

Build product interfaces that feel useful before they feel decorative. The default mood is calm, focused, modern, and trustworthy: clear hierarchy, restrained surfaces, readable density, deliberate accent color, and interactions that help people complete repeated work.

This skill is for real app surfaces, not generic marketing pages. Prefer ergonomic workflows, scannable information, stable controls, and polished states over oversized hero sections, ornamental card stacks, and unexplained visual effects.

## First Step

Before designing or editing UI, inspect the existing product:

- Find global CSS tokens, Tailwind config, theme files, component libraries, design-system docs, or common primitives.
- Reuse existing typography, spacing, color, radius, shadow, and component conventions.
- If no system exists, establish a small token set first and use it consistently.
- Treat screenshots and current production screens as source material, but improve obvious accessibility, spacing, or hierarchy problems.

## Visual Direction

Use a restrained product aesthetic:

- **Canvas:** white or near-white main surfaces with a quiet neutral app background.
- **Structure:** strong dark text, fine borders, clear selected states.
- **Accent:** one primary accent color used sparingly for action, focus, progress, and delight.
- **Surfaces:** simple panels/cards with subtle borders and soft elevation.
- **Personality:** express through product-relevant icons, illustrations, microcopy, motion, and object metaphors, not random decoration.
- **Density:** operational tools should be compact enough for scanning and repeated use.

Avoid one-note palettes, decorative blobs, heavy gradients, generic glassmorphism, fake 3D clutter, and stock-like visual filler unless the product category truly calls for it.

## Token Starter

If the project lacks tokens, start from this neutral system and adapt the accent to the brand:

```css
:root {
  --ink: #0f1110;
  --ink-2: #1f2420;
  --muted: #69716b;
  --hint: #9aa09b;

  --line: rgba(15, 17, 16, 0.08);
  --line-soft: rgba(15, 17, 16, 0.05);
  --line-strong: rgba(15, 17, 16, 0.18);

  --canvas: #f5f6f4;
  --surface: #ffffff;
  --surface-2: #f4f5f2;
  --tint: #eeeeec;

  --accent: #d9ff45;
  --accent-2: #c6f135;
  --accent-soft: rgba(217, 255, 69, 0.36);

  --success: #1f8a5b;
  --danger: #c92a2a;
  --warn: #8a6a00;
  --info: #2f6f8f;
}
```

Rules:

- Use one primary accent. Add semantic colors only for real status needs.
- Primary action can be dark with white text; use accent-filled actions when the command should feel energetic or brand-defining.
- Use muted text for metadata, timestamps, helper labels, and secondary descriptions.
- Use fine borders before shadows. Use shadow only to separate floating or interactive layers.

## Typography

Prefer a system/product stack:

```css
font-family: Inter, "PingFang SC", "HarmonyOS Sans SC", "Hiragino Sans GB",
  "Microsoft YaHei", -apple-system, BlinkMacSystemFont, sans-serif;
font-feature-settings: "ss01", "cv11", "tnum";
```

Baseline scale:

- Body: `14px`, line-height `1.5-1.6`.
- Page title: `26-32px`, weight `700-800`.
- Section heading: `18-24px`, weight `700-850`.
- Panel/card title: `14-18px`, weight `700-850`.
- Dense list title: `13-15px`, weight `650-800`.
- Helper/metadata: `11-13px`, weight `500-750`.
- Navigation label: `10.5-12px`, weight `650-800`.
- Buttons: `12.5-16px`, weight `700-900`.
- Numbers: tabular, high weight, tight line-height.

Keep text inside compact panels smaller than hero text. Do not use viewport-scaled type for ordinary UI controls.

## Spacing

Use a 4/8pt rhythm:

```css
--s-1: 4px;
--s-2: 8px;
--s-3: 12px;
--s-4: 16px;
--s-5: 20px;
--s-6: 24px;
--s-7: 32px;
--s-8: 40px;
--s-9: 56px;
```

Defaults:

- App shell padding: `12-32px`, depending density.
- Page/panel gaps: `16-24px`.
- Dense card/list padding: `12-16px`.
- Work panel padding: `18-24px`.
- Modal padding: `24-32px`.
- Toolbar/form gaps: `8-12px`.
- Empty states: `40-72px` vertical padding.

Use less space in dashboards, tables, note libraries, inboxes, CRMs, and admin tools. Reserve generous spacing for onboarding, empty states, first-run setup, and focused creation flows.

## Radius, Borders, Shadows

Starter tokens:

```css
--r-xs: 8px;
--r-sm: 12px;
--r-md: 16px;
--r-lg: 20px;
--r-xl: 24px;
--r-2xl: 32px;
--r-pill: 999px;

--shadow-soft: 0 1px 2px rgba(15, 17, 16, 0.04);
--shadow-card: 0 1px 2px rgba(15, 17, 16, 0.04),
  0 8px 20px -16px rgba(15, 17, 16, 0.14);
--shadow-floating: 0 12px 30px -16px rgba(15, 17, 16, 0.22),
  0 24px 60px -28px rgba(15, 17, 16, 0.18);
```

Usage:

- Controls and compact cards: `8-14px`.
- Panels and work cards: `16-24px`.
- Large modals/sheets: `20-28px`.
- Pills/chips: `999px`.
- Repeated product cards should usually stay at `8px` or less unless the local design language already uses softer radii.

Avoid cards inside cards. Use full-width sections, panel dividers, tabs, or list grouping instead of nested floating surfaces.

## Layout Patterns

- Use predictable navigation: left rail, topbar, tabs, breadcrumbs, or command surfaces depending product complexity.
- Use CSS grid for major page structure and flex/grid for controls.
- Give primary work areas stable width constraints and scroll ownership.
- Preserve a clear hierarchy: navigation, page title, filters/actions, content, detail/side panel.
- Put repeated lists/tables close to the relevant filters and actions.
- Agent/chat panels work best as right rails, drawers, or contextual side panels, not as floating ornaments.
- For creation/editing workflows, keep inputs near preview/output and make save/generate state unmistakable.

## Components

### Buttons

- Use icons for tool actions where a familiar symbol exists.
- Add accessible labels or tooltips for icon-only buttons.
- Primary buttons: high contrast, `40-48px` high in normal forms; `48-56px` in modal/payment flows.
- Secondary buttons: surface background, fine border, muted text, clear hover.
- Destructive buttons: reserve red for irreversible actions; otherwise use text and confirmation.

### Cards And Panels

- Cards represent repeated items, summaries, or contained tools.
- Panels represent workspace regions and can hold lists, forms, charts, or chat.
- Use selection states that are obvious: dark fill, accent ring, border strengthening, or active indicator.
- Keep hover movement small: `1-4px`.

### Forms

- Inputs: white or surface background, fine border, `10-14px` radius or pill when search/filter.
- Focus: border darkens plus subtle ring.
- Labels: compact, strong, close to the input.
- Error text: direct and short. Do not rely on color alone.
- Form actions should stay visible in long modals or drawers.

### Tables And Dense Lists

- Keep row heights predictable.
- Use muted metadata and tabular numbers.
- Put bulk actions near selection state.
- Truncate only non-critical text; preserve titles, status, and primary amounts.

### Agent And Chat UI

- Treat chat as a work surface, not a novelty widget.
- Show context selection, history, stop/regenerate states, and citations/artifacts when relevant.
- User messages can use accent or high-contrast bubbles; assistant output should prioritize readability.
- Quick prompts should be chips, not large cards.

### Modals, Drawers, Sheets

- Backdrops should be calm and legible.
- Large workflows can use split modal layouts, but keep the side summary/action area stable.
- Provide close, cancel, primary action, loading, success, and failure states.
- Avoid marketing-style hero art inside operational modals unless it clarifies the task.

## Motion

Starter timing:

```css
--ease: cubic-bezier(0.22, 0.61, 0.36, 1);
--ease-out: cubic-bezier(0.16, 1, 0.3, 1);
--t-fast: 140ms;
--t-base: 220ms;
--t-slow: 360ms;
```

Patterns:

- Page/panel entry: fade up `6-10px`, `300-700ms`, small stagger only when helpful.
- Hover: border strengthens, subtle lift, soft shadow.
- Loading/AI/recording: pulse, wave, progress stepper, skeleton, or streaming indicator.
- Respect reduced-motion when feasible.
- Do not animate layout in ways that cause text or controls to shift unexpectedly.

## Responsive Behavior

- Define stable dimensions for boards, toolbars, sidebars, counters, cards, and tabs.
- On small widths, collapse secondary panels before compressing the main work area.
- Prefer drawers or bottom sheets for contextual detail on mobile.
- Ensure all button labels fit. If they cannot, shorten copy or stack actions.
- Do not let long titles overlap adjacent controls.

## Product Personality

Choose one personality lane per product:

- **Operational:** quiet, compact, neutral, data-dense.
- **Creative:** more expressive motion, larger previews, warmer copy.
- **Learning/AI assistant:** friendly, bright, supportive, with small playful cues.
- **Commerce:** stable purchase summary, strong price hierarchy, clear trust cues.
- **Technical/developer:** monospace accents, precise status, compact panels.

Do not mix all lanes at once. Personality should clarify the product’s job.

## Content Rules

- Use short, literal labels for commands.
- Use helper text for decisions, not for describing obvious UI mechanics.
- Keep status language specific: saved, syncing, failed, generated, queued, requires action.
- Avoid vague marketing copy in tool surfaces.
- Prefer verbs for actions and nouns for navigation.

## Do Not

- Do not build a landing page when the task asks for an app, dashboard, workflow, or tool.
- Do not use decorative gradient blobs, random bokeh, or ornamental abstract backgrounds.
- Do not make one-note purple/blue, beige/brown, or dark slate palettes unless required by brand.
- Do not use large cards for every piece of information.
- Do not nest cards inside cards.
- Do not hide essential states behind hover only.
- Do not hand-roll familiar icons when an icon library exists.
- Do not allow text, controls, badges, or dynamic content to overlap.

## Implementation Checklist

Before finishing a product UI change:

1. Reused local tokens/components where they exist.
2. Established or followed a small consistent token set.
3. Matched density to product workflow, not marketing taste.
4. Verified color contrast and selected/focus states.
5. Used stable dimensions for repeated controls and dynamic content.
6. Checked typography scale inside compact surfaces.
7. Kept spacing on a 4/8pt rhythm.
8. Avoided nested cards and decorative filler.
9. Included loading, empty, error, disabled, and success states where relevant.
10. Verified in browser with screenshots for visual work.
