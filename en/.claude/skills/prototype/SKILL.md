---
name: prototype
description: Plans and, after approval, builds an interactive prototype from TASK.md criteria and an agreed design or written scenario.
---

# Prototype

1. Read the active `TASK.md`, `DESIGN.md` from the same folder, and relevant decisions. Use the agreed written scenario when the task specifies going straight to Build without a mockup. Inspect the existing code for reusable components and checks.
2. Propose one short plan. Include the flow, files or components, simulated data, and how to check each criterion. For an empty project, propose the simplest format that can demonstrate the flow. If the scope or design still needs approval, or a conflict prevents implementing a criterion, state the decision needed.
3. Wait for approval before changing code. Then implement the agreed flow and required states. Use test data and provide a reproducible way to trigger failures or delays when acceptance depends on them.
4. Run the available project checks and walk through the flow in a browser when possible. For each criterion, record what you observed and under which conditions. For checks you could not run, give manual steps.

Return the result path, launch command, data needed to reproduce the flow, changes, and check results. The owner makes the final acceptance decision. Publish or perform remote operations only when explicitly asked.
