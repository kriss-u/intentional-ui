# Accessibility and input

Identify supported inputs and the conditions in which people use them. Verify the primary task and consequential states with the relevant inputs. A layout can look clear in a screenshot while leaving an action out of the keyboard or remote path.

| Input or setting | Check in the affected flow |
| --- | --- |
| Keyboard | Reach and operate controls in a meaningful order. Keep focus visible through overlays and scrolling. Check where focus returns after closing an overlay or correcting an error. |
| Pointer | Align the hit area with the visible control. Check that information shown on hover is available on focus where relevant. Give actions clear feedback and space adjacent targets to reduce accidental activation. |
| Touch | Check the actual hit areas with representative screen sizes. Provide an available alternative for gestures such as drag when users need it. Keep essential actions apparent without hover. |
| Remote or controller | Check initial focus, directional movement across groups, entry and exit from overlays, and focus recovery on Back. Inspect focus visibility and text legibility at the intended distance. |
| Assistive technology | Check that controls convey their name, role, state, and value. Preserve reading order and relationships between labels, fields, and errors. Ensure status changes can be announced when needed without making routine updates intrusive. |

Fitts's Law models pointing time in relation to target size along the movement direction and distance. Use it to reason about the effective area of frequently used controls and risky neighboring actions. Use focus traversal to evaluate keyboard and remote paths. [MacKenzie, Fitts's Law in HCI](https://www.yorku.ca/mack/hci1992.html).

## Check readable and perceivable states

- Use text, shape, position, or another meaningful cue with color when conveying state. Check both the visual treatment and its accessible equivalent.
- Measure contrast in the actual states and across changing backgrounds. Under WCAG 2.2 AA, the text contrast criterion generally uses 4.5:1 for regular text and 3:1 for large text, with defined exceptions. Check the separate criteria for non-text contrast and focus when they apply. [WCAG 2.2, Contrast (Minimum)](https://www.w3.org/TR/WCAG22/#contrast-minimum), [WCAG 2.2, Non-text Contrast](https://www.w3.org/TR/WCAG22/#non-text-contrast), [WCAG 2.2, Focus Visible](https://www.w3.org/TR/WCAG22/#focus-visible).
- Test text resizing, reflow, and longer translated labels. Keep meaning and navigation intact in supported reading directions. Account for large text and zoom when sizing containers and locating actions.
- Respect reduced-motion preferences and keep the same state and action feedback available. For audio or visual media, provide the applicable text alternative, captions, or equivalent cues.

Use platform guidance and the standard version applicable to the project. A source inspection can check declared semantics. Run the relevant input or assistive-technology path to check how it behaves. Report the tested states and any gaps. [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
