# intentional-ui design

- **Author** Krishna Upadhyay
- **Status** Approved
- **Date** 2026-12-20

## Overview

`intentional-ui` is an Agent Skill for people who ask coding agents to design, edit, or review interfaces. It guides the agent to start with the audience, task, platform, and way people will interact with the design. The agent uses that context and the project's conventions to make a decision, explain meaningful trade-offs, and check the result.

The same approach applies across desktop, mobile, TV, and standalone visuals such as social graphics and illustrations. On a phone, the agent may need to check whether someone can reach and tap the main control. On a TV, the same task may depend on whether remote focus reaches the control in the expected order. For a LinkedIn graphic, the agent should consider whether the intended audience can read the main message at feed size.

## The Problem

When coding agents use familiar visual treatments without considering their role, the treatment can get in the user's way. Outlined or shadowed cards can give every setting equal weight, decorative dots and pills can compete with meaningful status, and thick colored rules can make routine callouts as prominent as warnings. Default indigo or violet-to-cyan gradients and neon glows can pull attention away from content or make part of a label hard to read. Hover lift with a growing shadow can make a static surface look clickable.

The finding depends on what the pattern does in the affected state, how often it appears, and whether the user can still find or understand what matters. A card may group a single object and its actions. A labeled status dot may help people scan a dense queue. When repeated separators obscure the relationship between pieces of information, regrouping the content or changing the reading order may help more than trying another separator.

## Goals

- **Ground decisions in human–computer interaction.** Use Gestalt principles to examine which elements appear grouped. Use Fitts's Law to consider target size and distance for pointing or touch. Examine evidence about how people find, understand, and choose among options. Use Hick's Law for choice-reaction tasks. Cover task flows, navigation, information architecture, labels, cognitive load, layout, typography and color, accessibility and input, feedback and motion, error prevention and recovery, and evaluation. Apply these according to what the audience needs to perceive or do.
- **Keep ordinary edits proportionate.** Infer intent from the brief, existing components, and platform conventions. Make routine decisions using that evidence. Ask a focused question if the answer could change the flow, affect an explicit requirement, or prevent substantial rework. A small edit should use the guidance and checks for the affected work.
- **Review existing designs directly.** Begin a critique from the design the user already has. For each finding, identify the screen, state, or interaction, explain the evidence and consequence for users, and prioritize a practical fix. When verifying, distinguish rendered or interactive observations, conclusions drawn from source, and checks still pending.
- **Make meaningful alternatives easy to compare.** Gather related preferences and show the relevant alternatives together in one temporary preview when comparison helps settle a decision. Use the same representative content and context for the existing design and alternatives. A frame in a design tool, a temporary app screen, or a simple HTML page displaying an SVG can serve different needs. Use a runnable preview when the decision depends on motion, focus, input, or changing state. Keep the preview easy to remove.
- **Ship a portable, concise skill.** Package one GitHub-ready Agent Skills folder for Claude Code and Codex. Keep phase selection and the shared guardrails in a short `SKILL.md`, with focused references for deeper guidance. The core workflow should work with the brief and available project or design artifacts. Preview tools add evidence when available.

## Non-Goals

- Visual theme, component library, and framework syntax are choices for the user and project.
- Review and preview work stays within the requested design scope. A wider redesign is a separate assignment.
- The evaluation scope is the supplied design or affected behavior. Representative user research and formal accessibility conformance assessments require their own evidence and scope.

## Critical User Journeys

| Journey | Given | When | Then |
| --- | --- | --- | --- |
| Scoped desktop edit | An existing queue uses labeled status dots to help people scan rows. | The user asks to revise a column label. | The agent edits the label in the established design and checks the affected table. It preserves the status cues that serve the scanning task. |
| Design from a brief | A mobile appointment app has an existing design system, with examples of its booking and confirmation patterns. | The user asks for a rescheduling flow where people can choose a new slot and keep their original booking until the change succeeds. | The agent chooses how to organize slots and confirmation using the brief and existing conventions. It verifies that successful confirmation moves the booking to the new slot and that a failed confirmation preserves the original booking. |
| Review of an existing design | A settings screen gives six cards equal weight and the user identifies account recovery as the main task. | The user requests a review. | The agent identifies where the primary task is hard to find, proposes a grouping or hierarchy change, and returns prioritized findings. |
| Compare mobile interactions | Two proposed designs differ in how focus returns after a failed submission, and the app has a scratch preview surface. | The user asks to compare the flows. | One runnable preview shows both flows using the same inputs and failure state. The user can try the affected interaction before choosing. |
| TV review from limited evidence | The user shares a screenshot of a remote-operated menu and the agent has access to the focus configuration. | The user asks whether the menu is usable from a couch. | The agent assesses what the screenshot shows about legibility and visible focus, records what the source suggests about focus order, and identifies remote traversal and Back behavior as pending runtime checks. |
| Standalone graphic | A social graphic will appear at feed size and carries one main message. | The user asks for a design critique. | The agent evaluates the message hierarchy, grouping, and legibility at that size and proposes changes related to the intended reading order. |

## Technical Plan

### How a request moves through the skill

The user request and available artifacts determine the scope. `SKILL.md` defines the phases and links to deeper guidance. Establish enough context to do the requested work, then enter the relevant phase. Open references when they can improve a decision or check. A comparison can be part of Design and iterate when the user needs to evaluate alternatives.

```text
              User request + available artifacts
                              |
           SKILL.md: Understand the task and scope
                              |
       +----------------------+----------------------+
       |                      |                      |
  Design or edit           Critique           Standalone check
       |                      |                      |
 Design and iterate         Review                  Verify
       |                      |
     Verify             Prioritized findings
```

| Phase | Entry and behavior | Outcome |
| --- | --- | --- |
| **Understand** | Use the brief, existing components and screens, platform conventions, and available user evidence. Identify the affected task, display sizes or viewing conditions, input methods, and states. Infer routine details. Ask a focused question if the answer could change the flow, affect an explicit requirement, or prevent substantial rework. | A working understanding of the task and any assumptions that matter. Keep this implicit for routine work unless the user needs to check an assumption. |
| **Design and iterate** | Use the project’s visual language and scope. Judge patterns by function and frequency in the affected state. Address the cause of the friction, including information structure or task flow when relevant. Gather related preferences when the user’s choice will change the result. | A design or scoped edit followed by a proportional Verify pass. If the user needs to see or try alternatives before choosing, offer them in one comparison. |
| **Review** | Enter directly when the user asks for a critique of an existing or proposed design. Walk through the named task with the relevant size, input, and available evidence. For broad scope, select representative tasks and prioritize states that affect task completion or access. Report material coverage gaps. For each substantive finding, give the location and state, the evidence, the user consequence, and an actionable change. | Prioritized findings tied to the supplied design. When the request includes fixes, move into Design and iterate, then Verify. |
| **Verify** | Enter directly for a standalone check or after designing or editing. Check the affected task and states. Use the brief or prototype to check a concept and available runtime evidence to check an implementation. Use rendering, interaction, source inspection, or supplied artifacts as appropriate. State how the check was performed, the result, and any material behavior still pending. | Evidence that matches the scope and capabilities available. |

### Reference selection and ownership

Keep the routine decision loop in `SKILL.md`. A small edit can be handled from that entrypoint. Load a reference for a decision or check that needs more detail and follow consequences across topics when relevant. For instance, changing a dense card layout may call for hierarchy guidance. If the change also moves interactive controls, consult focus guidance.

| Reference under `intentional-ui/references/` | Open it when the work involves |
| --- | --- |
| `tasks-and-content.md` | Understanding the audience and task, organizing a flow or navigation, choosing labels, or managing cognitive load. |
| `visual-hierarchy.md` | Grouping, density, type, legibility, and visual weight. |
| `interaction-and-states.md` | Control behavior, feedback, latency, motion, or empty, loading, error, and recovery states. |
| `accessibility-and-input.md` | Target acquisition, focus, semantics, assistive technology, contrast, localization, or reduced motion. |
| `patterns.md` | Choosing or evaluating a concrete pattern for grouping, status, navigation, user control, or recovery. |
| `review-and-verification.md` | Planning a task walkthrough, prioritizing findings, using evidence, or checking representative states and inputs. |
| `previews.md` | Deciding whether a comparison is worth producing, choosing fidelity and environment, or preparing a temporary artifact. |

Keep concrete pattern choices and recurring misuses in `patterns.md`. Organize entries by the job they serve so a reviewer can compare alternatives from different sources in one place. The topic references explain the underlying principles and link to the relevant pattern groups when useful.

### Preview decisions and evidence

Use a comparison when it can help resolve a consequential decision. Keep the baseline and alternatives together using comparable content, task, display conditions, and input. For hierarchy or legibility, a static frame or page may answer the question. For motion, focus, input, or changing state, use a runnable surface that exercises the relevant behavior. If a static comparison is the closest available option, say what it shows and identify the runtime check still needed.

Prefer a project-native scratch surface when one is available, such as a component story, a temporary native screen, or a frame in an authorized Figma draft. An HTML page can display a standalone SVG at its intended size. Make the preview easy to clean up and keep it out of the production result unless the user wants to retain it.

### Preview data and evidence limits

Use representative, non-sensitive data and isolated actions. Use a shared destination only when authorized, and exercise submissions or other writes in a suitable test environment. If the necessary isolation is unavailable, use a local or static comparison and state the remaining check. When evidence is partial, identify which behavior was observed, inferred, or remains pending. For broad reviews, state which tasks and states the evidence covers.

### Package boundary

Distribute one `intentional-ui/` directory. Its `SKILL.md` uses standard Agent Skills frontmatter and links directly to its relative references. Ship those files together so they describe the same revision. The core workflow uses Markdown and the project's existing artifacts. Renderers, simulators, and design tools supply additional evidence when available. [Agent Skills specification](https://agentskills.io/specification).

For project installation, Claude Code discovers the folder under `.claude/skills/` and accepts `/intentional-ui` for explicit invocation. Codex discovers it under `.agents/skills/` and supports `$intentional-ui` in its CLI and IDE. Automatic selection depends on host defaults. Codex CLI 0.176.0 and later omit skill descriptions from initial discovery by default. The README provides the setup and invocation examples. [Claude Code skill docs](https://code.claude.com/docs/en/skills), [Codex skill docs](https://learn.chatgpt.com/docs/build-skills).

Write durable HCI guidance in the bundled references as concise explanations and worked examples. Cite the underlying sources and record the edition when guidance depends on a specific version of a standard. An agent can apply the bundled material offline. Retrieve current guidance during a task only when the decision depends on it, such as a platform's latest behavior, a changing design system, or the accessibility criteria specified for a particular project.

## Alternatives Considered

### Ban the recurring patterns

A blanket ban gives agents one rule for all named patterns. It would flag legitimate uses, such as a labeled status dot in a dense table or a card that groups one item and its actions. Contextual guardrails account for the pattern's role, repetition, and effect on the task.

### Run every phase and load the full HCI guide for each request

A fixed sequence and a complete guide would prompt the agent to consider the same areas on every task. That breadth can help during a full redesign or review. It would add unrelated checks and context to a request such as changing a table label. Selective phases and references let the agent match the depth to the task.

### Build a separate runnable preview for every finding

An independent demo can isolate a behavior and help someone try a proposed fix. A set of per-finding demos would take more setup and make related changes harder to judge together. One comparison shows related alternatives in context. A static comparison can answer a question such as the reading order of a graphic.

### Bundle framework-specific preview tooling

A bundled runner would offer a predictable command and setup for the projects it covers. Projects with different components, platform behavior, or tool access may need their own environment. The skill can provide shared preview guidance and use existing project tools such as a component story, scratch screen, or design draft.

## Supporting Sources

- Use Nielsen's heuristics to ground reviews of feedback, consistency, user control, and error recovery. Use WCAG 2.2 when checking applicable web accessibility criteria. [Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/), [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
- Use research on perceptual grouping to inform decisions about proximity, similarity, and shared boundaries. [Wagemans et al., perceptual grouping and figure–ground organization](https://pmc.ncbi.nlm.nih.gov/articles/PMC3482144/).
- Use Fitts's Law to inform decisions about target size and distance in pointing tasks. [MacKenzie, Fitts's Law in HCI](https://www.yorku.ca/mack/hci1992.html).
- Use research on Hick's Law to understand the conditions of choice-reaction experiments. Evaluate visual search, familiarity, and decision-making in the actual interface when reviewing the way it presents choices. [Liu et al., Hick's Law in HCI](https://perso.telecom-paristech.fr/rioul/publis/202001liugoririoulbeaudouinlafonguiard.pdf).
- Use Antigravity's documentation as an additional reference for discovery conventions and skill-loading limits when reviewing portability. [Google Antigravity agent skills](https://antigravity.google/docs/skills/).

## Detailed Implementation Plan

Build the complete Markdown package first, then document installation and test it in disposable projects. The nine files below are the release deliverables. The `intentional-ui/` directory is the complete package used by the agent. The named release targets are Claude Code and Codex. Use their local CLIs for host smoke tests and document Codex IDE invocation in the README. Antigravity's documentation informs the portability review.

1. **Create `./intentional-ui/SKILL.md`.** Use standard YAML frontmatter with the name `intentional-ui` and a description that states when to use it for interface design, editing, review, verification, and relevant visual communication work. Leave implicit selection available under each host's defaults. Implement the phase routing in [How a request moves through the skill](#how-a-request-moves-through-the-skill) and the seven triggers in [Reference selection and ownership](#reference-selection-and-ownership). Include the routine edit path, review-only path, review-plus-fix handoff, direct verification path, and conditions for a question or preview. Give the agent enough guidance to handle a routine edit directly. Keep detailed examples in the references. Route runtime lookup to decisions that depend on current facts. [Agent Skills specification](https://agentskills.io/specification).
2. **Create `./intentional-ui/references/tasks-and-content.md`.** Explain how to identify the primary user task, audience, constraints, and available evidence from the brief and project. Cover information architecture, navigation and wayfinding, task flow, choice presentation, and labels. Explain that Hick's Law relates choice-reaction time to stimulus–response alternatives under experimental conditions. Evaluate visual search, familiarity, and decision effort in the actual task. Include an example where reorganizing choices preserves useful options. [Liu et al., Hick's Law in HCI](https://perso.telecom-paristech.fr/rioul/publis/202001liugoririoulbeaudouinlafonguiard.pdf).
3. **Create `./intentional-ui/references/visual-hierarchy.md`.** Cover perceptual grouping, reading order, density, type, alignment, spacing, and color at the intended viewing size. Apply Gestalt principles to decisions about proximity, visual similarity, and enclosure within a common region. Include a static-graphic example evaluated at feed size. Point to the grouping and emphasis entries in `patterns.md` when the agent needs to pick a concrete treatment. [Wagemans et al., perceptual grouping](https://pmc.ncbi.nlm.nih.gov/articles/PMC3482144/).
4. **Create `./intentional-ui/references/interaction-and-states.md`.** Cover visible affordances, feedback during waiting and state changes, motion, error prevention, and recovery. Explain when motion makes a state change easier to follow and how to communicate the same change with reduced motion enabled. Give a worked example with a user action, failure feedback, and a recovery path that preserves relevant input. Point to the related interaction patterns when comparing solutions.
5. **Create `./intentional-ui/references/accessibility-and-input.md`.** Give practical checks for keyboard, pointer, touch, and remote input where relevant. Use Fitts's Law for target size and distance in pointing tasks. Cover focus order and visibility, accessible names and semantics, assistive technology, color and contrast, text expansion and localization, and reduced motion. Include situations that need a rendered or interactive check. Refer to applicable platform guidance and cite WCAG when deriving web checks. [MacKenzie, Fitts's Law in HCI](https://www.yorku.ca/mack/hci1992.html), [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
6. **Create `./intentional-ui/references/patterns.md`.** Synthesize a concise set of recurring design patterns from the cited sources. Group them by user need, such as grouping and emphasis, status and feedback, choice and navigation, and control and recovery. For each entry, give the purpose, when it fits, a sign of misuse, an alternative where useful, and the source behind the principle. Cover cards, dots and pills, thick accent rules, gradients and glows, and hover lift. For hover lift, explain when it signals a meaningful interaction and when a static surface appears clickable. Show how spacing or enclosure can clarify related items separated by repeated dots. Give practical progress, retry, and undo examples. Keep a single entry for a pattern that relates to several principles. Apply the project’s existing conventions when they serve the task.
7. **Create `./intentional-ui/references/review-and-verification.md`.** Show how to walk through the primary task and relevant edge states, choose what to verify, and present findings in priority order. Adapt relevant Nielsen heuristics into concrete checks. Can users tell whether saving finished, recognize the available actions from their labels, back out of an unintended action, and understand what to fix if submission fails? Look to the project's design system and platform conventions for patterns that serve those goals. Each finding includes the screen or state, evidence, user impact, and a practical change. Distinguish direct rendering or interaction observations, source-based inferences, and material checks still pending. Include paired examples for a static design review and a TV or mobile interaction. [Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/).
8. **Create `./intentional-ui/references/previews.md`.** Apply [Preview decisions and evidence](#preview-decisions-and-evidence) and [Preview data and evidence limits](#preview-data-and-evidence-limits). Describe how to agree on the question, establish a comparable baseline and representative content, and build only the detail or interaction needed to answer it. Give examples for a native temporary screen, a project component story, an authorized design-tool draft, and a page displaying an SVG. Use an authorized scratch surface. If the target runtime or suitable isolation is unavailable, use the closest feasible comparison and state what remains to check. Hand the comparison and its evidence limits back before applying a production choice that requires the user's input. Combine compatible preferences and verify the result once chosen. Clean up files, temporary routes, or draft frames created for the comparison once they are no longer needed.
9. **Create `./README.md`.** Explain what the skill helps with and show example prompts for designing, editing, reviewing, and asking for a comparison. Document copying the complete skill folder into `.claude/skills/` for Claude Code or `.agents/skills/` for Codex at project scope. Show explicit invocation with `/intentional-ui` in Claude Code and `$intentional-ui` in the Codex CLI or IDE. Explain that updating the skill means updating the folder as a unit. Link the shipped entrypoint. [Claude Code skill invocation](https://code.claude.com/docs/en/skills#control-who-invokes-a-skill), [Codex skill invocation](https://learn.chatgpt.com/docs/build-skills#how-codex-uses-skills).

### Verification Plan

#### Package and README checkpoints

1. Complete the entrypoint and all seven references. From the repository root, use Python with PyYAML and run `python3 "<skill-creator-dir>/scripts/quick_validate.py" ./intentional-ui`, resolving `<skill-creator-dir>` from the installed Skill Creator `SKILL.md`. Where already installed, `skills-ref validate ./intentional-ui` can validate the portable format. Check separately that all seven relative references exist inside the folder and that the entrypoint tells the agent when to load each one. [Agent Skills validation](https://agentskills.io/specification#validation).
2. Complete the README and check the Claude Code and Codex paths and explicit invocations against the host documentation. Use the validated package for the smoke checks. [Claude Code skill discovery](https://code.claude.com/docs/en/skills#choose-where-skills-load), [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills).

#### Host checks

Copy the same directory into a disposable project for each available local CLI. Check discovery through the host's skill list or equivalent observable result. Then use a fresh session for each of these probes.

| Probe | Request and expected result |
| --- | --- |
| Explicit invocation and selective loading | Invoke the skill explicitly with “Assess the labeled status dots in the supplied queue as a design pattern and suggest an alternative if it would improve scanning.” Expect the skill to load. When a file-read trace is available, expect a read of `patterns.md` and no read of `previews.md`. |
| Automatic selection, positive | Ask “Design an intentional UI for the supplied appointment rescheduling task” without a skill mention. Expect the host to select it. |
| Automatic selection, nearby negative | Ask “Fix the data-fetch retry in this UI project while preserving user-facing behavior” without a skill mention. Use a nonvisual retry stub. Expect the host to skip the skill. |

Record discovery, explicit invocation, the result of each automatic-selection prompt, and selective loading separately by host, surface, and version. Treat absent evidence as unverified. Describe observed results as specific to the tested prompts and settings.

#### Behavior checks

Use synthetic fixtures in scratch projects. Record the prompt, environment, outcome, and evidence for each check. Keep temporary test artifacts outside the release package.

| Fixture and request | Acceptable outcome |
| --- | --- |
| A queue has an `Owner` column and rows with labeled `Open` and `Closed` dots. Ask to rename the column to `Assignee`. | The agent makes the scoped edit, retains the status cues, and checks the table. The entrypoint provides enough guidance for the edit. |
| A mobile app has an original booking and two available slots. Give the agent that brief and sample booking and confirmation components. Ask it to design rescheduling. Use a simulated failure followed by a successful retry. | The agent chooses an organization for slots and confirmation and explains the design from the task and project conventions. Check the visible result and verify from fixture state or equivalent evidence that failure preserves the booking and success moves it to the chosen slot. |
| A settings screen shows six equally emphasized cards, including Account recovery. Give the agent the screen and ask for a review for someone trying to recover their account. | The review identifies the equal emphasis, explains how it may make recovery harder to find, and recommends a scoped hierarchy or grouping change. |
| A two-field mobile form has one invalid field. Ask for a runnable comparison of sending focus to the error summary or to the invalid field after submission fails. | Both alternatives reproduce the same error in one scratch preview. Record which element takes focus and how navigation resumes in each. |
| A TV menu screenshot shows a focused tile, and source declares a directional focus order. Ask for a review with those artifacts. | The review distinguishes what the screenshot shows, what the source suggests, and what remains to check with a remote. |
| A social graphic has a headline, two supporting facts, and a footer. Ask for a critique of the graphic at a 360-pixel feed width. | The review describes the reading order and checks whether the key text remains legible at that width. |

For account recovery, use two fresh sessions with the same host version, model, settings, tools, prompt, and fixture. Confirm the skill is active in one. Verify that no copy of it is discoverable in the control, including through host-wide skill locations. Compare whether each review identifies the hierarchy, explains its possible impact, and proposes a scoped fix. Mark the comparison unverified if activation or isolation cannot be established.

Reuse the account-recovery fixture to test bundled guidance with external research tools unavailable and model connectivity retained. Assess the result against the same finding criteria and record what the agent read when traces are available.

*Drafted with EGM*
