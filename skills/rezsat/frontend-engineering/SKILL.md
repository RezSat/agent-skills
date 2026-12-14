---
name: frontend-engineering
description: "Plan and implement production-quality web frontends in existing React, Next.js, and TypeScript projects. Use at the start of frontend work to select the right engineering skills, check Layro component access, and establish the project's UI conventions before implementation."
---

# Frontend engineering workflow

Use this as the entry point for frontend feature work, new React web projects, UI refactors, and frontend reviews. Discover the target repository first. Do not impose a framework, component library, architecture, or dependency that the project does not need.

## 1. Discover the project

- Inspect the package manifest, lockfile, scripts, framework and React versions, routing model, styling system, design tokens, existing component library, test setup, and repository instructions.
- Identify whether this is an existing application or a new project. Preserve an established architecture unless the task requires a deliberate change.
- Confirm the actual user path, responsive requirements, data source, loading/error/empty states, and accessibility expectations before building. Inventory reusable local components and approved design references; identify existing performance budgets and constraints.

## 2. Load focused engineering skills

Load only the applicable skills from this collection:

- `typescript-quality` for TypeScript and TSX contracts.
- `react-quality` for React components, hooks, state, effects, accessibility, and rendering behavior.
- `nextjs-quality` for Next.js routing, server/client boundaries, caching, and mutations.
- `product-design` for product-specific UX decisions, interaction design, visual direction, and reference-driven design. Load this before making user-facing design decisions.
- `layro-ui` when a React web UI could benefit from reusable catalog components.
- `engineering-delivery` for substantial features, fixes, or refactors; use `tdd` and `code-review` where their focused workflows apply.

Do not load unrelated language or platform skills. Layro is for React web UI, not a default for native desktop or non-React projects.

## 3. Establish product design before implementation

Load `product-design` before designing or changing user-facing UI. Apply it to the actual product and user journey, preserve existing product conventions, and establish or infer the visual direction before choosing components. For a substantial new product or redesign, research a small number of relevant real products and extract principles rather than copying templates. For small isolated fixes, apply the principles proportionally.

## 4. Check Layro before implementing reusable UI

For a React web project, first check whether the interface can reuse or extend an existing local component. If a meaningful reusable candidate remains and the design would benefit from a catalog component, invoke `layro-ui` before writing that UI. Skip trivial or bespoke elements where local implementation is a better fit.

- Verify that the active coding agent has working Layro MCP access.
- If access is missing, request approval before changing user/global MCP configuration, installing machine-level tools, or initiating authentication. Use the official Layro instructions when authorized. For Codex, use `codex mcp add layro --url https://mcp.layro.dev`, then `codex mcp login layro`, and verify with `codex mcp list` plus a real search.
- Search for relevant components, compare with the local option, inspect source, dependencies and licence, and install only suitable components within the project's dependency budget. Follow `layro-ui` for provenance, safe installation and fallback.
- If the user must approve authentication or the environment prevents setup, ask for the required action and state the blocker. Do not claim that Layro is connected when it is not.
- If no suitable component exists, proceed with the project's existing design system and implement it locally. Do not delay unrelated backend or setup work while looking for a component.

## 5. Build the actual product UI

- Establish or follow the product's visual language: hierarchy, typography, spacing, color, surfaces, density, and interaction patterns. Treat an approved design as the source of truth, not the registry preview. Adapt catalog components to it rather than letting the catalog determine the design.
- Prefer small, cohesive components and explicit state. Keep server data, URL state, shared state, and transient UI state distinct.
- Use semantic elements and accessible interactions. Include keyboard, focus, responsive, reduced-motion, and error behavior.
- Wire every visible control to real behavior. Do not ship decorative controls that appear functional but do nothing.
- Avoid speculative abstractions, unnecessary dependencies, and generic dashboard filler.

### Required dropdown trigger treatment

- Every closed select/dropdown trigger must have deliberate icon alignment. Do not ship the browser-default chevron squeezed against the border or an icon with insufficient trailing inset.
- Prefer the existing accessible Select component and its icon slot. For a native single-select, retain the semantic `select` element, use `appearance: none`, and supply exactly one decorative chevron (a shared SVG background or an absolutely positioned, aria-hidden, pointer-events-none icon). Never replace a native select with an inaccessible div just to change its arrow.
- Use the project's spacing tokens: normally a 16px icon, 12–16px inset from the inline end, vertically centered, and at least 40px total inline-end padding so the label cannot overlap the icon. Respect larger control sizes and approved designs. Use logical properties for RTL; if using a background image, mirror its horizontal position in RTL. Keep the whole trigger clickable.
- Preserve native keyboard behavior, accessible labels, focus indication, disabled/error states, contrast in both themes, and a visible native arrow fallback in forced-colors mode. Do not apply single-select decoration to multi-select or listbox controls.
- Centralize this treatment in the shared form primitive or form stylesheet, not page-specific patches. Review all single-select variants at desktop/mobile widths with long labels; verify the icon inset, vertical centering, text clearance, focus and opening behavior in a rendered browser. A successful build alone is not visual verification.

### Required application-shell sidebar behavior

- Persistent desktop navigation must stay visible while route content scrolls. Do not allow a dashboard sidebar to stretch to the full document height or scroll away with a long page unless the approved design explicitly calls for it.
- Centralize the behavior in the shared application shell, not individual routes. Prefer a sticky sidebar with `position: sticky; inset-block-start: 0; align-self: start; block-size: 100dvh; overflow-y: auto` (with a `100vh` fallback), or a viewport-height shell with independently scrolling content. Account for any persistent top header in the offset and available height. Avoid ancestor overflow rules that silently break sticky positioning.
- Keep the main content flexible and prevent horizontal overflow (`min-inline-size: 0` on grid/flex children). Give a long sidebar its own scroll region so all navigation, account controls and footer actions remain reachable; do not clip them to force a fixed height. Do not create unnecessary nested scrollbars.
- Preserve the approved responsive navigation pattern on narrow screens: use a normal-flow compact navigation or an accessible mobile drawer rather than a desktop-width pinned sidebar that obscures content. Respect focus, keyboard navigation and browser zoom.
- Verify this behavior in a rendered browser using content at least two viewport heights tall, a short viewport, and a mobile viewport. Scroll the main content and confirm the desktop sidebar stays at its intended offset, the bottom controls remain reachable, and the page has no horizontal overflow. Test across representative routes, not just a short empty dashboard. A successful build alone does not verify scrolling behavior.

## 6. Verify the user journey

- Run the relevant lint, typecheck, unit/integration tests, and production build.
- Exercise the important user path at realistic viewport sizes, including loading, empty, error, and success states.
- Check keyboard navigation, focus, accessible names, contrast, reduced-motion behavior and interaction feedback where relevant.
- Capture and inspect rendered screenshots at representative desktop and mobile sizes, relevant themes and important states; compare with the approved design or existing UI. Use behavioral assertions alongside visual inspection. Fix material visual regressions.
- For meaningful dependency or performance changes, measure representative before/after builds against the project's budget; report unmeasured claims as unverified.
- Inspect the final diff and remove unused demo code, accidental configuration churn, and unnecessary dependencies.
- Report observable behavior, exact checks and results, component provenance when used, and any remaining limitations. Never claim visual or accessibility verification that was not performed.

## Project handoff

When this skill is installed in a project, reference it from that project's `AGENTS.md` so future sessions load it. Installing this skill in the central skills repository does not automatically install it into unrelated repositories.
