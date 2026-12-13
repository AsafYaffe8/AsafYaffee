---
name: dark-mode-toggle
description: Use when implementing, reviewing, or refining the application's dark mode toggle described in Lab C/UIFeatureDesign.md.
---

# Dark Mode Toggle

Use this skill to turn the repository's dark-mode design into a consistent, accessible implementation. Treat `Lab C/UIFeatureDesign.md` as the feature brief, and inspect the existing application architecture before choosing implementation details.

## Requirements from the design

- Add a toggle in the application header near the user profile control. Preserve the existing responsive layout.
- Switch the application between light and dark themes. Use the existing theme/state conventions; the brief mentions React functional components and CSS Modules or Tailwind CSS, but do not introduce a new framework or state library if the project already has a suitable pattern.
- Provide a sun/moon indicator and a tooltip labeled "Toggle Dark Mode". Ensure the control also has an accessible name and exposes its current state to assistive technology.
- Support keyboard operation and a visible focus indicator.
- Persist the user's preference across reloads using the project's established settings mechanism.
- Meet at least 4.5:1 contrast for normal text and its background. Also check controls, icons, focus indicators, and other meaningful UI states.
- Keep theme transitions smooth where appropriate, while respecting `prefers-reduced-motion`.
- Support current Chrome, Firefox, Safari, and Edge versions as described in the brief.

## Implementation workflow

1. Read `Lab C/UIFeatureDesign.md`, inspect the app entry point, header, styling system, existing theme logic, persistence mechanism, and relevant tests.
2. Reuse existing theme tokens and state/persistence helpers. Avoid duplicating theme state or scattering hard-coded colors across components.
3. Before coding, resolve design gaps from repository conventions where safe. In particular, determine how first-visit theme choice and conflicts between stored and authenticated-user preferences should work. If the repository provides no clear convention, ask the user or document the assumption rather than silently inventing precedence.
4. Apply the smallest change that fits the existing architecture. Prevent a flash of the wrong theme on initial render when the chosen persistence mechanism allows it.
5. Add focused tests for toggling, persistence/reload behavior, accessibility state and keyboard use, and any resolved first-load behavior. Use existing test tools and patterns.
6. Run the narrowest relevant tests and checks, then report what changed, what was verified, and any remaining design decisions.
7. If Python code is added or modified, maintain accurate type hints on changed code and run `mypy` with the repository's configuration. Fix new diagnostics; if mypy is not configured or available, report that instead of silently skipping the check or adding tooling without approval.
8. Assess performance impact in the changed theme path. Check for unnecessary React renders, repeated expensive work, and blocking persistence. Use the existing profiler or browser performance tools to identify and measure bottlenecks before optimizing, and report findings without making unsupported performance claims.

## Guardrails

- Do not claim contrast compliance without checking the actual rendered color pairs.
- Do not make the icon the only indicator of the current theme.
- Do not require Redux, authentication, or a particular storage backend unless the existing application architecture calls for it.
- If Python code is added or modified, require PEP 8 compliance. Follow the repository's configured formatter and lint rules, run its existing Python linter on touched code, and fix violations rather than suppressing them. Do not introduce Python solely to implement this React-oriented feature.
- Do not optimize speculatively: base performance changes on measured bottlenecks and verify that the improvement does not break behavior.
- Keep the implementation aligned with the specified browser support and avoid unrelated UI changes.
