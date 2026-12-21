---
name: proposal-to-linear
description: Create Linear issues from the OpenSpec proposal.
---

Create each task from tasks.md as a seperate issue.

Confirm the following from the user:
- Linear dependencies: Which item(s) are these issues going to be a dependent of?
- Openspec proposal: Which proposal is this?

For each task:
1. Preserve its intent and scope. Use a concise, actionable issue title. Use the tasks.md, proposal.md, design.md and spec.md files within the proposal/artifact to create detailed but clear issues.
2. Write enough context for an engineer to start without needing to infer requirements.
3. Include numbered (functional requirements) success criteria using `SC-1`, `SC-2`, and so on, restarting at `SC-1` for each issue. Make each criterion observable and independently pass/fail verifiable. Include how to verify it where that is not self-evident.
4. Do not invent requirements or success criteria. If the task lacks enough detail to write useful, verifiable criteria, flag what is missing to the user rather than guessing before proceeding.
5. Form non-functional requirements based on existing documentation.
6. The OpenSpec proposal artifact in the form of a changes/ or archive/ will not be permanent, it will be deleted once the implementation is signed off for production therefore any necessary information should be captured in the Linear issues rather than relying on the artifact as a source of truth.

Linear placement:
- If a project is provided, associate the issues with it.
- Match tasks to existing, appropriately named milestones when the mapping is clear.
- If no project is provided, do not associate issues with a project. Use a milestone only if its intended match is clear in the available context.
- Do not guess, create a project or milestone, or silently choose a different one. If required placement is ambiguous or unavailable, ask before creating the affected issues.

Report the issues created and note any tasks you could not create, with the reason.