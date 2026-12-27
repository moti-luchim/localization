---
name: premium-ui-review
description: Design, refine, or review web and app interfaces for a polished, purposeful visual hierarchy, concise UI copy, coherent components and robust interaction states. Use for frontend design, UX/UI audits, visual cleanup, redesigns, or when a screen feels generic or AI-generated. Applies to Hebrew RTL and multilingual interfaces; does not replace accessibility or functional verification.
license: MIT
---

# Premium UI Review

A polished product is clear, useful, and visually intentional. Optimize for the user's actual tasks, not for a generic aesthetic or a particular color palette.

## Orient before changing the interface

1. Identify the audience, main workflow, brand, platform, content density, and existing design system. Inspect the real rendered interface and its source where available. Establish what must continue to work.
2. Reuse the project's existing component library and tokens. If an analogous real product exists, examine how it solves the interaction problem, not how to copy its branding or assets.
3. For a material redesign, propose distinct layout options and obtain the requested direction before replacing a working design. For a targeted fix, keep scope narrow. Do not publish, install dependencies, migrate data, or expand permissions merely because this skill is active.

For Hebrew or Israeli products, use these companion skills when available and relevant:
- `israeli-ui-design-system` for typography, design tokens and component architecture.
- `hebrew-content-writer` for natural, concise Hebrew microcopy.
- `hebrew-rtl-best-practices` for directional layout and mixed-direction text.
- `hebrew-i18n` and `hebrew-tailwind-preset` for localization and Tailwind implementation, when appropriate.
- `israeli-accessibility-compliance` for accessibility evaluation. Verify legal or standards claims before asserting compliance.

## Make each element earn its place

- Use literal, plain language. Labels should identify the concept; actions should name the outcome. Remove duplicated headings, filler subtitles, redundant explanations and ornamental characters. Preserve instructions that prevent errors, accessible names, essential disclosures and domain-specific notation.
- Never fabricate users, ratings, coverage, outcomes, metrics or testimonials. Label synthetic demo data clearly and distinguish it from actual operational status.
- Give every view a clear visual anchor and a primary task. Use type, spacing, grouping and alignment before adding decoration. Keep a limited number of meaningful type roles per screen, not an arbitrary global cap.
- Use color, badges, gradients, motion and illustrations only when they carry meaning or support the brand and purpose. A status indicator must reflect the actual state; do not simulate live activity. Use a consistent, semantic icon family for navigation and controls; do not use unrelated emoji as icon substitutes.
- Avoid gratuitous nested cards, repeated accent stripes, excessive shadows and ornamental separators. Retain boundaries, focus rings and contrast when they carry functional meaning.
- Use shared design primitives across sibling views rather than inventing another version of the same button, field, badge or switch.

## Make the interaction reliable

- A single clearly dominant action should guide the main workflow; use secondary actions only when they serve a real task. Make a row's primary link generous and keyboard-operable when the row has one natural destination. Do not capture clicks on nested controls or create invalid interactive nesting.
- Avoid stacked dialogs. Use a single dialog, a step within it or an ordinary page where appropriate. Preserve keyboard/focus management and safe cancellation.
- Provide stable loading, empty, success and error states. Reserve layout space for media and loading placeholders; a skeleton should match the intended layout. Do not flash a false empty state or fake a connected/live status.
- Keep useful filters, tabs and navigation state through reload and back navigation. Put non-sensitive shareable state in the URL where appropriate; never expose private information in URLs. Respect existing storage and sync contracts; never lose or silently overwrite user data.
- Make scrolling discoverable; avoid clipping, hidden content and gratuitous scroll containers. Preserve readable widths, usable touch targets, visible focus and reduced-motion preferences.

## Review evidence, not just appearance

Inspect representative desktop and mobile widths, keyboard navigation, long and mixed-direction strings, and the actual workflow before claiming completion. Test relevant loading/empty/error/saved states, and use existing automated checks when feasible. Read [the acceptance checklist](references/acceptance.md) for a detailed audit or release review. Record what was actually observed, what remains untested, and any regressions.

When reviewing an existing UI, report concrete issues with location/evidence, priority, fix and acceptance criterion. A design critique is not automatic authorization to edit. When authorized to implement, preserve functionality and data; compare before/after at the same viewports, rerun the affected flows, and eliminate only code made obsolete by the approved change. A fresh reviewer or separate review pass is useful for substantial work when available; do not claim an independent review that did not occur.
