[Русский](https://github.com/raymoncoder/tdb-framework/blob/main/README.md) · English

![TDB Framework · Think, Design, Build](assets/tdb-cover.png)

# TDB Framework · Think, Design, Build

TDB takes a design task from an open question to a tested prototype that another designer can pick up without reading the AI chat history. ChatGPT helps frame the task, Figma holds the approved design, and Claude Code builds and checks the prototype. Figma MCP passes context from selected Figma frames to Claude Code.

## Quick start

1. Clone the private repository and copy the contents of `en/` into a standalone project folder. Include `.claude/`, `.gitignore`, and `assets/`. For an existing project, copy the files to its root and merge any files that already exist. Start Claude Code from the destination project root so it uses that project's instructions and skills.
2. Install Claude Code and sign in. Run `claude --version`, then start `claude`. Use `/skills` to check that `discovery`, `design`, `prototype`, and `review` are available. Use `/memory` to check which project instructions were loaded. [Install Claude Code](https://code.claude.com/docs/en/setup) · [Project skills](https://code.claude.com/docs/en/skills) · [Project memory](https://code.claude.com/docs/en/memory)
3. Fill in the product, audience, and constraints in `CONTEXT.md`. In `TASK.md`, describe one task, its expected outcome, and 2–5 observable acceptance criteria. Mark missing information as “unknown” until it is confirmed.
4. If you have a design, add direct links to the relevant Figma frames in `DESIGN.md`. Connect MCP when you first need it. For an early hypothesis, an agreed written scenario is enough.

## Where each piece of information belongs

| File | What to record | When to update it |
| --- | --- | --- |
| [`CONTEXT.md`](CONTEXT.md) | Product goals, audience, constraints, and sources | When context shared by multiple tasks changes |
| [`TASK.md`](TASK.md) | Active task, scope, acceptance criteria, status, and check results | At the start of the task and after each review |
| [`DESIGN.md`](DESIGN.md) | Frame links, flow logic, states, and requirements that the mockup alone cannot convey | Before handing off to Build and after approved changes |
| [`DECISIONS.md`](DECISIONS.md) | Approved decisions, rationale, owner, and when to revisit them | When a choice matters to people picking up the work later |
| [`CLAUDE.md`](CLAUDE.md) | Shared instructions for Claude Code in the project | When the team's working agreements change |

Keep one `TASK.md` and `DESIGN.md` per task. For sequential work, the pair at the project root is enough. For independent tasks running in parallel, keep each pair under `tasks/<ID>/` and give Claude Code the path to the relevant `TASK.md`. Project instructions and product context stay shared. Link to source material and decision records when someone needs more detail.

## Connect Figma MCP

From the project root, add the remote server manually. This setup uses the TDB skills included with the repository. If the official Figma plugin is already connected, use its MCP server and go straight to the access check. [Figma's setup guide for Claude Code](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)

```sh
claude mcp add --transport http figma https://mcp.figma.com/mcp
claude
```

1. In the new session, enter `/mcp`, select `figma`, then select `Authenticate`. Sign in to Figma in your browser and grant access. Return to Claude Code and check the connection status.
2. Select a frame in Figma and copy its link. Use a link with a `node-id` so Claude Code reads that specific frame. [Figma MCP tools and examples](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/)
3. Try `Use Figma MCP to read only this frame: <link>. Name the frame and list the visible states and components. Leave the design and project files untouched.` Compare its response with the frame in Figma.

If the server is connected but cannot read the frame, open the link in Figma with the same account, confirm the `node-id`, and check `/mcp`. If MCP is unavailable, attach an approved screenshot of the selected frame and record transitions, states, and component names in `DESIGN.md`. Note that the context was provided manually and ask the designer to compare the result with Figma.

## Workflow

```mermaid
flowchart TD
    accTitle: TDB workflow
    accDescr: The designer approves the task and design, then reviews the prototype by hand. An early hypothesis can go straight to Build using an agreed written scenario.
    think["Think · ChatGPT<br/>Scenario and criteria in TASK.md"]
    design["Design · Figma<br/>Frames and states in DESIGN.md"]
    build["Build · Claude Code<br/>Prototype and check results"]
    review{"Human review against<br/>TASK.md acceptance criteria"}
    handoff["Handoff<br/>Version, launch steps, and next action"]

    think -->|Owner approves scope and criteria| design
    design -->|Approved frames via Figma MCP| build
    think -.->|Early hypothesis with an agreed scenario| build
    build --> review
    review -->|Accepted| handoff
    review -->|Prototype needs changes| build
```

Return to Think if review changes the scenario or acceptance criteria. If the agreed interface behavior changes, update the mockup and `DESIGN.md` in Design.

### Think · Frame the task

1. Give ChatGPT the relevant context and research material your team allows you to share. Cite the source for each number or quote. Follow team rules for confidential data and use anonymized examples where appropriate.
2. Ask for observations, hypotheses, open questions, and the shortest way to test the hypothesis. Use the prompt below, or run `/discovery` in Claude Code when the materials are already in the project.
3. Record the scenario, expected outcome, constraints, and criteria in `TASK.md`. The task owner approves them before design work or hypothesis testing starts.

```text
Help me frame a design task. I'll share context and observations with sources.
Separate verified facts from hypotheses. Describe the problem, one scenario,
the scope, and 2–5 criteria using “condition → action → expected result.”
Suggest the quickest way to test the main hypothesis. Flag missing information.
```

### Design · Agree on the flow in Figma

1. Start with the main path. Add the states that apply to the task, such as loading, empty, error, and recovery states, and any layouts needed for the target screen sizes.
2. Choose the team's components and tokens. Copy the frame links. In `DESIGN.md`, map them to the acceptance criteria and record important transitions, exact copy, and accessibility requirements.
3. Use `/design` in Claude Code to spot missing coverage. The designer reviews the flow, components, copy, and accessibility. Record approval and the design version in `DESIGN.md`.

### Build · Put together the smallest usable prototype

1. Run `/prototype`. Claude Code reads the criteria, frames, and existing code, then proposes a short plan and a way to verify it. If the folder only contains the template, agree on a prototype format. HTML, CSS, and JavaScript may be enough for one simple flow.
2. Approve the plan in the same session. Ask for the result path, the launch command, and the checks performed. Use test data for design verification.
3. Ask `Apply the project skill at .claude/skills/review/SKILL.md to TASK.md. Check the acceptance criteria without making edits.` Then walk through the flow yourself, compare it with Figma, and verify interaction behavior.
4. Record the result for every criterion in `TASK.md`. The responsible person records the final decision and date. If review finds a gap, return to the relevant stage. To test an early hypothesis, you can go directly from Think to Build once the scope, criteria, and prototype constraints are agreed.

## Claude Code skills

| Skill | Example | Output |
| --- | --- | --- |
| [`/discovery`](.claude/skills/discovery/SKILL.md) | `/discovery Clarify the profile-name task in TASK.md` | Draft brief, questions, and acceptance criteria |
| [`/design`](.claude/skills/design/SKILL.md) | `/design Check the frames in DESIGN.md against the criteria in TASK.md` | Missing states and a proposed specification |
| [`/prototype`](.claude/skills/prototype/SKILL.md) | `/prototype Propose a plan for the scenario in TASK.md` | Plan followed by a prototype and check results after approval |
| [`review`](.claude/skills/review/SKILL.md) | `Apply .claude/skills/review/SKILL.md to TASK.md` | Findings and a results table for the acceptance criteria |

Call the project `review` skill by its file path as shown above. Claude Code also uses `/review` as an alias for its built-in code review. If another skill with the same name takes precedence, specify the project file path in your prompt and check the source in `/skills`. [Claude Code commands](https://code.claude.com/docs/en/commands) · [Skill name precedence](https://code.claude.com/docs/en/skills#resolve-skills-that-share-a-name)

## Example · Edit a profile name

**Think.** A user wants to correct their display name. In `TASK.md`, describe the path from the profile screen to confirmation. Keep the scope to one field, test data, and a simulated server response. The hypothesis is that the user can correct their name and tell whether it was saved.

**Design.** Prepare the form, empty-field validation, save error, and confirmation frames. Link them in `DESIGN.md` and specify where focus goes after a validation error. If saving takes time, document what happens when the user tries to submit again.

| Criterion | Steps | Expected result |
| --- | --- | --- |
| AC-01 | Open the form using the keyboard, change “Anna” to “Anna K.”, and submit | The profile shows “Anna K.” and the confirmation is available to assistive technology |
| AC-02 | Clear the name and choose “Save” | The form stays open, shows an error by the field, and returns focus to the field |
| AC-03 | Enable simulated failure, enter a new name and save, then disable failure and retry | The input stays filled after failure. Retrying updates the name |

**Build.** Agree on how to switch between success and failure, then build and run the flow. The reviewer walks through all three criteria, adds observations to `TASK.md`, and links the version tested. An example for `DECISIONS.md` is to preserve the entered name after a failed save so the user can retry without retyping it.

## Acceptance and handoff

- For each criterion, record the tested version, `pass` / `fail` / `not checked`, and a short observation. Include the browser or viewport if it affects the result.
- The designer manually checks the flow, copy, states, and target screen sizes. For a web prototype, check keyboard navigation, visible focus, accessible names for controls, and contrast where it affects readability. Record separately whether user testing took place.
- Share the task link, Figma frame links, the prototype path or URL, the launch command, and the next action. A teammate should be able to run the flow and repeat the acceptance checks from those materials.
- Start with one real task. Name an owner and reviewer. After handoff, note which information the reviewer had to request and add it to the relevant template. In a small team, one person can fill both roles.
- To keep context small, share one scenario, a few relevant frames, and the files needed for the task. Save approved conclusions in Markdown after each session. For a new task, start a fresh session and point it to the active `TASK.md`.
