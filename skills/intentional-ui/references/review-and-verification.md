# Review and verification

Review the task the user named. Use the design, viewport, device, source, or runtime available to you. On a broad review, choose representative tasks and states with the largest consequences for completion or accessibility. Say what the review covered when important states or input methods remain to be checked.

## Walk the task

1. Identify the expected starting state, the user's goal, and what counts as completion. Reuse existing project conventions as context.
2. Follow the likely path and consequential edge states. Ask whether people can tell what happened, recognize their choices, find a way back, and correct errors. For a static graphic, check hierarchy, legibility, and whether the main message comes through at the intended size. [Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/).
3. Give each substantive finding a location and state, evidence, likely user impact, and a practical change. Put blocked tasks, access barriers, and high-cost errors ahead of preference or polish. Qualify inferred consequences when nobody has performed the task.

**Example.** On the settings screen, Account recovery has the same emphasis as five unrelated settings. That makes recovery harder to distinguish in the screenshot and may slow people who came specifically for it. Group routine preferences and give the recovery action a recognizable place in the security section.

## Verify with the right evidence

| Evidence | What it supports |
| --- | --- |
| Screenshot or design frame | What is visible in the provided state and size, such as labels, alignment, or a focus indicator. |
| Source inspection | What the code declares or appears to do, such as the intended focus order or accessible names. |
| Rendered or interactive walkthrough | What happened under the tested conditions, such as which control received focus or what content remained after a failure. |
| User observation or research | What people actually did in that study context. State the limits of that evidence. |

For a TV menu, a screenshot can establish whether focus is visible on a tile. Source can show a declared directional order. Test with the remote or an equivalent input path to verify which tile receives focus and what happens on Back.

Judge an artifact at its intended fidelity. When a static mockup leaves interaction behavior unspecified, identify the check needed in a runnable design. Describe a missing action as a defect when the evidence shows the reviewed implementation should support it.

After an edit, exercise the primary affected task and the relevant failure, recovery, or alternate input states. Check underlying state when the outcome promises a saved change. Report the environment, observation, and any important checks still pending. Apply accessibility criteria appropriate to the scope. [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
