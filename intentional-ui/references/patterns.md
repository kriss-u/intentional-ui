# Design patterns

Choose a pattern for the job it does. Review its role, frequency, and effect on the affected task. When reporting misuse, point to where it occurs, explain the consequence, and suggest a change. A meaningful correction may move or regroup content.

## Grouping and emphasis

| Pattern | When it fits | When to flag it and what to try |
| --- | --- | --- |
| Bordered or raised cards | A bounded item has its own meaningful content and actions, such as a listing with a save action. | Equal-weight containers obscure priority or split comparable information. Group with spacing and headings, or use aligned rows or a table for comparison. |
| Thick colored accent rules | A callout needs emphasis and has a clear label or message. | Routine notes repeat the same emphasis as warnings, or color alone distinguishes the warning. Use position, a label, or clearer hierarchy to show which information is consequential. |
| Gradients and glows | A deliberate brand treatment or focal area serves the message and keeps content legible. | Reused gradients draw attention from the task, or a glow blurs state or makes labels harder to read. Use the project's palette and choose emphasis that remains clear across the surface. |
| Inline separators | A compact run of metadata benefits from an explicit boundary between short, related items. | Repetitive dots give every detail equal weight or make wrapped lines hard to parse. Group related fields and put secondary details on another line when that better reflects their relationship. |

Perceptual grouping and relative emphasis explain why placement, similarity, and common boundaries matter. [Wagemans et al., perceptual grouping](https://pmc.ncbi.nlm.nih.gov/articles/PMC3482144/), [Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/).

## Status and feedback

| Pattern | When it fits | When to flag it and what to try |
| --- | --- | --- |
| Status dots and pill badges | A labeled status cue supports scanning, or an actionable chip exposes a filter and its selected state. | Unlabeled color or repeated badges add visual weight without helping users understand state or act. Preserve meaningful labels and control semantics. Remove decorative markers or use a shared status column for comparison. |
| Hover lift and shadow changes | An interactive surface already has recognizable controls and a subtle change helps show what can be acted on. | A static item seems clickable, or motion distracts from selection. Use a state cue tied to the action and equivalent feedback for the supported inputs. Check reduced-motion behavior. |
| Waiting and progress feedback | A person needs to know whether an operation started, how far it has progressed, or whether they can safely continue. | An indeterminate indicator resembles percentage progress, or a changing status gives no useful information. Show what is underway and give an estimate or percentage only when the system supports it. |

State cues should convey what changed and remain understandable with supported inputs and settings. [Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/), [WCAG 2.2, Use of Color](https://www.w3.org/TR/WCAG22/#use-of-color).

## Choice and navigation

| Pattern | When it fits | When to flag it and what to try |
| --- | --- | --- |
| Grouped options or progressive disclosure | People can recognize a category or need secondary detail at a specific step. | Required choices or consequences are hidden. Show task-critical options where the decision happens and put comparable options in a consistent order. |
| Filters and persistent selections | People need to narrow results or adjust several criteria. | Current filters are hard to discover or clear. Name and expose selections and show the result of changing them. |

Check how people recognize, find, and compare the options in the task. [Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/), [Liu et al., Hick's Law in HCI](https://perso.telecom-paristech.fr/rioul/publis/202001liugoririoulbeaudouinlafonguiard.pdf).

## Control and recovery

| Pattern | When it fits | When to flag it and what to try |
| --- | --- | --- |
| Retry, undo, or cancel | The operation can be retried safely, reversed, or left without losing relevant work. | The user cannot tell what was committed or preserved. Label the outcome, keep usable input, and provide the recovery action the system actually supports. |
| Inline error with a summary | An error blocks a task and people need to find and correct one or more fields. | A generic message leaves the cause or next step unclear. Name what went wrong, put guidance near the affected field, and use focus or a linked summary when a long form warrants it. |

[Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/), [WCAG 2.2, Error Identification](https://www.w3.org/TR/WCAG22/#error-identification).
