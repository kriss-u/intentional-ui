# Interaction and states

Walk through what a person can do, how the interface acknowledges it, and what state follows. Make the available action and its effect visible. Keep static content visually distinct from controls and ensure available actions are apparent to the inputs the platform supports.

| State or decision | What to design |
| --- | --- |
| Idle and ready | Show the available action and its effect. Make selection, focus, and availability understandable. |
| Waiting | Acknowledge the action and show that work is underway. Show determinate progress when the system can support it. Keep the next available action clear. |
| Empty | Distinguish first use, filtered results, and missing data. Offer the next relevant step, such as creating an item or clearing filters. |
| Success | Show what changed and where the user can find it. Provide a reversible path when the operation supports one. |
| Failure or interruption | Say what happened, what was preserved, and how to continue. Keep valid input and provide a meaningful retry or correction when available. |

Use controls and action labels that make outcomes predictable. Prevent high-cost mistakes with appropriate constraints or a confirmation that states the consequence. Give people a way to exit a flow or reverse a change when feasible. [Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/).

## Motion and feedback

Use motion when it helps people track a spatial relationship, a change of state, or the result of an action. Keep the state understandable when motion is reduced or disabled through an equivalent cue, such as an updated label, persistent selection, or visible focus. Treat hover as one input's feedback. Check the corresponding action on keyboard, touch, or remote when relevant. See [patterns](patterns.md#status-and-feedback) for lift, progress, and feedback examples. [WCAG 2.2, Animation from Interactions](https://www.w3.org/TR/WCAG22/#animation-from-interactions).

For a failed form submission, keep the entered values, identify the invalid field in plain language, and place focus where the user can understand and correct the error. Check where focus lands, the next navigation step, and the outcome after retry. A change in visual emphasis alone cannot demonstrate that traversal works.
