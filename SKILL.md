---
name: rounded-boxes
description: Apply specific frontend-only deployment polish rules to user-facing apps. Use when the user asks to deploy the skill, deploy a skill, or prepare UI for deployment, especially to make sharp cards/boxes pill-like and add subtle always-on glow effects to buttons using the app's existing colors.
---

# Rounded Boxes

## Workflow

1. Identify the frontend target: app directory, framework, package manager, dev server command, and primary UI files.
2. Inspect the current interface before editing. Prefer running the local app and checking the main screen in a browser when possible.
3. Apply the required deployment polish rules to all matching user-facing elements, not only the main page or primary controls.
4. Run browser visual checks every time after editing.
5. Report the changed frontend files, browser-check result, and any visual issues that remain.

If no app, repository, or UI file is available, ask for the target before making assumptions.

## Required Deployment Polish

Use the existing design system first. Preserve established components, tokens, colors, spacing scales, and framework conventions.

Keep the work frontend-only. Do not run actual deployment commands, publish commands, backend migrations, infrastructure changes, or production build/deploy workflows unless the user separately asks for them.

Apply these transformations whenever relevant:

- Convert cards, boxes, panels, and containers with sharp edges to very rounded or pill-like edges.
- If a button has a bright background color and dark text, add a subtle glow around the button.
- If a button has a dark background color and bright text, add a subtle glow to the button text instead of the button container.

Use only colors already present in the app for glow effects. Derive glow from the button background, text color, border color, accent token, CSS variable, or nearest existing design-system color. Do not introduce a new unrelated glow color.

Apply these rules globally across the app UI. Include all identifiable cards, boxes, panels, containers, and buttons in reusable components and page-specific code. Skip only elements that are not user-facing, such as hidden templates, generated vendor code, or purely structural wrappers with no visual box styling.

Do not make buttons pill-like as part of the rounding rule. Preserve button radius unless the app's existing design system already makes buttons inherit the same container radius.

Implement the polish wherever it fits the codebase: CSS files, design tokens, utility classes, component props, reusable component definitions, or page markup. Preserve existing behavior and content. Change markup only when styling cannot be applied cleanly through existing classes, props, or styles.

Avoid layout changes. Do not change spacing, grid structure, flex layout, content order, dimensions, or responsive breakpoints just because rounded boxes look cramped. Only adjust layout if required to fix a direct visual break caused by the requested polish.

Keep the UI practical and polished rather than decorative. Avoid one-note palettes, oversized marketing layouts for tools, nested cards, gradient blobs, and text that explains how to use the UI.

## Buttons

Make buttons feel intentional and interactive:

- Use consistent height, padding, radius, typography, and icon placement.
- Preserve existing button shape and radius unless changing it is required by an existing shared component token.
- Apply the glow rule as an always-visible default state, not only on hover or focus: bright button with dark text gets subtle container glow; dark button with bright text gets subtle text glow.
- Use existing app colors for the glow. Prefer alpha/opacity variations of the button's current colors or existing CSS tokens.
- Keep glow restrained and polished. Avoid neon intensity, large blurred halos, or effects that reduce text readability.
- Keep the glow on disabled buttons too, but soften it so the disabled state still reads clearly.
- Add smooth transitions to all buttons for glow, background, border, text color, opacity, and transform changes. Keep motion subtle and responsive.
- Provide visible hover, active, disabled, loading, and focus-visible states.
- Use icon-only buttons for common symbolic actions when the app already has an icon library; include accessible labels or tooltips.
- Keep primary actions visually distinct from secondary and destructive actions.
- Ensure touch targets are comfortable and text does not wrap awkwardly or overflow.

## Cards And Boxes

Use cards only for repeated items, modals, compact panels, or genuinely framed tools. Do not put cards inside cards.

Improve cards and boxes by tightening:

- Radius: make sharp-edged cards, boxes, panels, and containers very rounded or pill-like. Prefer large radius values such as `999px`, `9999px`, `rounded-full`, or the closest design-system token for compact boxes and controls. For large rectangular cards where a full pill would look distorted, use the largest tasteful rounded token available.
- Borders and shadows: use subtle depth, not heavy decoration.
- Preserve existing padding and spacing unless the requested polish creates a direct visual break.
- Headers and metadata: create clear hierarchy without oversized type.
- Responsive behavior: keep fixed-format content stable with grids, aspect ratios, min/max sizes, and predictable wrapping.
- Do not add transitions to cards, boxes, panels, or containers just because their radius or shadow changes. Keep the transition requirement limited to buttons.

## Browser Verification

After editing, run the app locally when possible and inspect it in a browser every time. Check at least one desktop and one mobile-sized viewport. Confirm that all user-facing cards/boxes/containers are pill-like, all buttons have the correct always-on subtle glow behavior, existing colors are preserved, layout has not shifted unnecessarily, text remains readable, and no important UI overlaps.
