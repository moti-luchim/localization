# UI acceptance checklist

Use the checks that match the product and the change. An observed pass requires evidence; a screenshot alone is not functional or accessibility proof. Do not claim legal or WCAG compliance from this checklist alone.

| Area | Test / observation | Pass criterion |
|---|---|---|
| Task hierarchy | Ask what the user can do on the first screen | Main workflow is identifiable; secondary actions do not compete with it. |
| Copy | Inspect headings, labels, CTA, errors and duplicate facts | Plain words, clear action result, useful guidance retained; no invented claim or unlabeled synthetic data. |
| Visual system | Compare repeated controls and sibling pages | Tokens, typography roles, spacing, icon style and semantic colors remain consistent. |
| Attention | Inspect accents, badges and motion | Decorative effects are purposeful; live/error/warning states reflect true conditions, not arbitrary animation. |
| Primary row | Use pointer, keyboard and any secondary row control | Primary link works from generous target area; nested actions do not accidentally navigate. |
| Dialog | Open, cancel, confirm (with test data), use Escape/Tab where appropriate | No unnecessary dialog stack; focus is predictable and restored, cancel does not commit. |
| Loading/media | Throttle or simulate slow loading where supported | Expected layout is reserved; no misleading empty flash or shift that disrupts interaction. |
| Errors/empty | Use empty fixtures and simulated failures, without changing live data | Specific recovery or next action; meaningful status is visible and accessible. |
| State persistence | Filter/sort/tab, navigate away/back, reload | Appropriate state survives; private data is not leaked through URL; no data loss or stale sync overwrite. |
| RTL and mixed strings | Test Hebrew labels with English, numbers, dates and long names | Correct text and icon direction; logical alignment; readable wrapping; date/time and numbers are not reversed. |
| Responsiveness | Inspect 320–390 px and representative desktop width; test zoom | Core content is reachable; no unintended horizontal scrolling (except legitimate data content); touch controls remain usable. |
| Accessibility | Keyboard, focus, semantic labels, contrast, zoom, reduced-motion and screen-reader checks as available | Essential controls and text remain perceivable and operable; report which tests were manual, automated or unavailable. |
| Regression | Repeat the impacted user journey and compare with baseline | Previously working actions, data and states continue to work; new defects are documented, not hidden. |
| Evidence | Save screenshot(s) and relevant test results when the environment supports them | Claim only what was actually verified; mark blocked or untested scenarios explicitly. |

## Context-dependent examples

- A legal citation's section or paragraph sign is functional notation, not decoration. Keep it where the audience needs it.
- In a calendar or appointment app, meaningful badges may flag overlap, cancellation, or a confirmed change; normal entries should not all demand attention. A live dot is valid only if the indicated source is genuinely live.
- In a learning platform for children, purposeful illustration, color, or emoji within instructional content may aid learning. Navigation still needs understandable and accessible labels. Do not remove teaching material simply to reduce word count.
- A mockup can show metrics with explicitly labeled synthetic data, but a deployed marketing claim requires a verifiable source.

## Review report

For each finding record: priority (blocking/high/medium/low), route and viewport, observable evidence, impact on the user's task, proposed fix, and a reproducible acceptance test. Separate aesthetic preference from functional or accessibility defects. Conclude with the highest-impact next actions and evidence gaps.
