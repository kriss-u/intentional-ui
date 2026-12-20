# Comparing alternatives

Build a preview when seeing or trying alternatives can resolve a consequential choice. Use the project's existing conventions for routine decisions. When input is needed, explain the trade-off and gather related preferences together.

## Set up one comparison

- Name the user task and the decision. Include a baseline when there is an existing design. Keep representative content, relevant state, display size, and input conditions comparable across alternatives.
- Show meaningfully different solutions to that decision. If replacing a separator would leave the grouping problem in place, show a layout that changes the grouping. Combine compatible preferences into one direction and recheck the result.
- Choose the smallest working surface that answers the question. Keep it temporary, use representative non-sensitive data, and isolate actions from live writes.

| Decision | Appropriate surface |
| --- | --- |
| Reading order, hierarchy, spacing, or visual contrast | Compare static frames or matched screenshots. An HTML page can display a standalone SVG at its intended size. |
| Motion, focus, gestures, timing, or transitions between states | Use a runnable scratch surface that exercises the relevant input and state, such as an existing component story or temporary app screen. |
| Review within an existing design workflow | Use a frame in an authorized draft or comparable project-native surface. Match the fidelity to what the user needs to judge. |

Use shared destinations and temporary changes within the user's authorized scope. If the runtime or suitable isolation is unavailable, use a local or static comparison when it can answer part of the decision. State the interaction that still needs testing.

## Hand back the decision

Give the user the preview location, how to try the relevant action, the trade-off each alternative makes, and which observations remain unverified. Wait for the decision when their choice affects the production work. For example, show both focus destinations after the same failed submission and ask which recovery path belongs in the product after the user can try it.

Use scratch files, routes, or frames that can be removed cleanly. Remove preview artifacts you created after they have served their purpose unless the user asks to keep them.
