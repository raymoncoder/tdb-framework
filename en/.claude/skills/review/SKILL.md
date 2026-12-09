---
name: review
description: Reviews a design or prototype against TDB acceptance criteria and records evidence for human sign-off. Leaves the deliverable untouched.
---

# Review

1. Read the active `TASK.md` and `DESIGN.md` from the same folder. Record the version being reviewed. Use the frame links for a mockup and the task's launch command and test data for a prototype. Note inaccessible materials.
2. Reproduce each criterion you can verify with the available materials and tools. Check the main path, relevant states, and behavior at the target screen sizes. For a web prototype, check keyboard navigation, visible focus, accessible names, and contrast where relevant. Record runtime checks as `not checked` when reviewing a static mockup.
3. For each finding, report the criterion ID, steps, expected and observed behavior, impact, and a suggested fix. State when a finding comes solely from inspecting code or an image.

Return a table with `ID | pass / fail / not checked | observation or evidence link`, followed by findings in order of impact. Include the tested version, conditions, and manual steps for remaining checks. The task owner decides on prototype changes and final acceptance.
