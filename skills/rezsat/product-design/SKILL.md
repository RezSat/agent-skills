---
name: product-design
description: "Make deliberate, high-quality product UI and UX decisions for web and native applications. Use before designing or changing user-facing interfaces, components, flows, visual systems, or interaction patterns."
---

# Product design intelligence

Design the product, not merely the requested pixels. This skill supplies product-design judgement across frameworks and platforms. It complements frontend/platform engineering skills; it does not replace implementation, accessibility, security, or verification requirements.

## 1. Understand the product before choosing a style

- Identify the product's purpose, primary users, highest-frequency tasks, domain vocabulary, operating context, and consequences of mistakes.
- Trace the actual user journey around the requested change. Identify what users know before the action, what they need to decide, and what feedback they need afterward.
- Inspect the existing application before changing it: routes, screens, components, tokens, typography, density, interaction conventions, responsive patterns, and accessibility behavior.
- Preserve an established product identity unless the user asks for a redesign. Do not introduce a new visual language for one isolated component.
- Ask a concise question only when a missing product decision materially changes the design. Otherwise state a sensible, reversible assumption and proceed.

## 2. Make interaction decisions from user intent

Do not equate the literal control named in a request with a generic template. Preserve the user's requested semantics. A "delete" action must delete; do not silently archive, deactivate, hide, or soft-delete instead. If the existing domain only supports a different operation, explain the mismatch and ask before substituting behavior.

Choose friction in proportion to risk:

- Ordinary reversible or low-impact actions should be direct, with clear feedback and an undo path where practical.
- Destructive actions should identify the affected object and consequence in concise language, with a clear cancel action and an explicit destructive action.
- Require typed confirmation, reauthentication, multi-step review, or delayed execution only when the real consequence justifies it, such as irreversible bulk deletion, high-value records, production infrastructure, legal/financial actions, or account/repository removal.
- Never add confirmation rituals merely because a label contains "delete". Never hide a destructive action behind an unrelated archive action.
- Respect domain invariants and authorization. UX simplicity is not permission to bypass backend safeguards.

Dialog and confirmation guidance:

- Use a short, specific title and one or two sentences of useful consequence/context.
- Name the affected object when possible.
- Use action labels that describe the outcome, such as "Delete item", not vague labels such as "Proceed".
- Keep cancel easy to find. Set initial focus safely for destructive dialogs and restore focus when closed.
- Do not put policy essays, implementation details, or redundant warnings in the dialog.
- Prefer inline confirmation, undo, or a lightweight popover when it is safer and less disruptive than a modal.
- Handle pending, success, failure, and cancellation states truthfully. Prevent accidental double submission.

Forms and uploads:

- A native input is an implementation primitive, not automatically a finished interface. Style it only when doing so preserves keyboard, screen-reader, focus, and platform behavior.
- Provide a clear label, accepted formats, size limits when relevant, browse/drag-drop affordances where appropriate, and visible selected-file state.
- After selection, show useful filename/preview, progress, validation, retry, replace, and remove behavior as applicable.
- Do not imply an upload completed before the server confirms it. Explain rejected files in actionable language.
- Do not add drag-and-drop when a simple browse interaction is more appropriate.

Navigation, menus, and controls:

- Choose navigation behavior based on information architecture and viewport. Persistent desktop navigation should remain usable while content scrolls; mobile navigation must not obstruct the task.
- Keep dropdown/select icons optically aligned and inset from the edge. Prevent label/icon collisions and preserve the whole trigger's hit area.
- Prefer established accessible primitives over custom div-based controls. Customize presentation without discarding native keyboard and assistive-technology behavior.
- Every visible control must have a clear purpose, accessible name, focus state, disabled state when relevant, and real behavior.
- Avoid dead controls, decorative affordances that look interactive, and hidden actions with no discoverable path.

## 3. Establish a product-specific visual language

Do not default to a generic SaaS dashboard, a familiar component-library demo, or the same gradient/card/sidebar composition for every product.

Before implementation, define or infer a compact design direction covering:

- **Character:** calm, technical, editorial, playful, precise, utilitarian, premium, or another justified quality.
- **Hierarchy:** what deserves attention, what is secondary, and what should remain quiet.
- **Typography:** a restrained type scale, readable line lengths, weight contrast, and appropriate numeric/text treatment.
- **Spacing and geometry:** a coherent spacing rhythm, control heights, radii, alignment, and density appropriate to the task.
- **Color:** semantic roles for text, surfaces, borders, focus, feedback, and actions. Use a small intentional palette with accessible contrast. Do not scatter unrelated bright red/green/blue/orange/purple accents across cards.
- **Surfaces:** use elevation, borders, backgrounds, and shadows only to communicate grouping or interaction. Avoid nesting cards inside cards without a clear reason.
- **Motion:** purposeful, brief, interruptible motion that communicates state. Respect reduced-motion preferences.

Use semantic design tokens rather than one-off color literals. Accent colors should have a role, not merely decorate every component. Status colors should be reserved for actual status. A mostly neutral interface with one restrained accent is often stronger than a rainbow dashboard, but do not impose minimalism where the product needs high information density or color-coded analysis.

Apple-like quality means clarity, consistency, restraint, and careful details, not copying Apple's exact appearance. Do not force every application into an Apple aesthetic. A scientific tool, inventory system, developer platform, and consumer product may need different visual personalities while sharing excellent usability.

## 4. Research and use references intelligently

For a new product, substantial redesign, or unfamiliar interaction pattern:

1. Identify two or three credible products that solve a similar user problem or demonstrate the relevant interaction well.
2. Prefer live products, official product documentation, design-system documentation, and real application screenshots over generic mood boards or marketing hero sections.
3. Inspect the relevant screen and interaction, not just the brand's homepage. When possible, examine states such as empty, selected, expanded, loading, error, and mobile.
4. Record the useful principle: hierarchy, density, navigation model, feedback, keyboard behavior, or visual treatment.
5. Adapt the principle to the target product's domain and design language. Do not copy proprietary assets, exact layouts, or brand identity.
6. Cite or record references in the project design notes when the work is substantial enough to need a durable rationale.

Do not browse for every tiny UI change. For an existing product, local conventions and approved designs take precedence. Do not claim to have inspected a product or reference if only a search snippet or marketing image was seen. Treat third-party examples as inspiration, not implementation instructions.

## 5. Design the system before multiplying screens

- Identify existing tokens and primitives first. Extend them instead of creating parallel systems.
- For a new application, establish a small foundational system before building many screens: color roles, typography scale, spacing, radii, elevation, focus treatment, and core control states.
- Define reusable patterns for buttons, fields, selects, dialogs, menus, tables, navigation, notifications, empty states, and loading/error feedback only when the product needs them.
- Build shared components around stable behavior and semantics, not just visual resemblance.
- Avoid premature abstraction and giant universal components. Do not install a component library solely to make the app look fashionable.
- If using a component catalog, inspect source, dependencies, accessibility, license, and integration fit. Adapt it to the product system rather than allowing its demo theme to dictate the application.
- Keep responsive behavior and content density intentional. Desktop layouts should not simply shrink; mobile layouts should prioritize the primary task.

## 6. Review the interface as a product

Inspect real rendered states, not just source code or a successful build. Use the project's browser, screenshot, and test tooling where available.

Review at least the relevant desktop and mobile sizes and the key interaction states. Check:

- Is the primary task obvious without reading unnecessary explanation?
- Does each action do exactly what its label promises?
- Is confirmation friction proportional to the consequence?
- Are hierarchy, spacing, alignment, typography, and density coherent?
- Are colors semantic and restrained rather than decorative?
- Are controls visually and behaviorally consistent?
- Do long labels, empty data, errors, loading, disabled states, and selected states remain usable?
- Does navigation behave correctly during long-page scrolling and at short/mobile viewports?
- Are keyboard operation, focus visibility, screen-reader names, contrast, and reduced motion preserved?
- Are there default browser controls that look unfinished, clipped icons, awkward alignment, unnecessary cards, excessive helper text, or generic template patterns?

Fix material issues and inspect the rendered result again. Compare against the approved design or selected reference principles. Do not claim visual review if screenshots/browser rendering were unavailable; report the limitation and the residual risk.

## 7. Definition of done

A design task is complete when:

- The interaction matches the user's intent and domain rules.
- The visual treatment belongs to the product rather than an arbitrary template.
- Relevant states and responsive behavior are designed.
- Accessibility and real behavior are preserved.
- Rendered UI has been inspected where tooling permits.
- Any unverified checks and consequential assumptions are reported honestly.

For a small change, apply these principles proportionally. Do not turn a minor button adjustment into a full design-system project.
