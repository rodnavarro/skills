---
name: herdr-product-factory
description: Rules for a team of AI agents that builds a product: coordinator, developer and QA roles, models and usage limits, who runs which tests, pull requests and merges, secrets, hourly reporting, and the board stages an agent moves a card through, from Backlog to Done. Use when starting or running an agent team on a product, when an agent asks how to hand work to QA or when to merge, or when a card must change stage. Also covers running the team in herdr panes.
---

# Product factory: how agent teams build a product

Use this skill when agents build a product together. It holds the **generic rules** only. Each repository keeps its own details (team names, stacks, ports, quotas, boards) in a file named `product-factory.md` at the repository root. **Read that file first.** If something below needs a detail that file does not give, ask the owner once, with a default you will proceed on.

The owner is the human who sets the goal and says "go" for production. "Card" means an issue on the owner's board.

## 1. The team

- **The coordinator**
  - plans the work, sends it to the teams, merges after QA, and reports to the owner;
  - writes no feature code. It may do platform work that no team owns (infrastructure, deploy apps).
- **A team** is one developer and one QA. A big lane can add helper developers.
- **A helper** works in its own worktree, on its own branch, and has no stack of its own.
- **One name per team,** used for the terminal tab, the session name and the team's stacks: `<product>-team<N>-dev` and `<product>-team<N>-qa`. Helpers are `<lead>-<lane>`.
- **Remote control is on** for every agent, so the owner can follow and steer from a phone.
- **An agent that is not in use is parked,** not left open. Push its work first.

## 2. Models and usage

- **Model by role:**
  - **Coordinator: the strongest model.** It plans, decides and reviews. It keeps its turns short.
  - **Developers, helpers and QA: a mid-level model with the strongest model as advisor.** They call the advisor before they commit to an approach, when they are stuck, and before they say a task is done.
  - **QA plans its checks to fit the task** and calls the advisor to read the results before it gives a verdict.
  - **A whole team moves up a level** only for a very hard problem: numbers that do not tie out, an error nobody can explain, a design that is hard to undo. The coordinator decides, within the usage budget, and moves the team back when it is solved.
- **No forks.** A subagent only for a real search, on the mid-level model.
- **Talk briefly.** Short messages. Do not re-read a big file. Do not repeat what the other side knows.
- **The usage window.** The plan has a window (for example 5 hours). Keep a reserve of about 5% for the owner's own work, so the line is 95%. The line covers every agent, the coordinator included.
  - **Pace check, every hour:** project where the window ends at the current pace. If it ends over the line, pause the lanes that are not on the critical path before the line is reached. Helpers pause about 3 points early. If it ends well under the line, start unblocked backlog on idle agents, one lane each.
  - **Last 30 minutes of the window:** if the owner has not used the reserve, the teams may use it. Unused usage is lost at the reset.
- **Context.** At about 85% full, compact with a short state summary, or write the state to the team's notes file and clear.

## 3. Stacks and the machine

- **Only the planned stacks run:** one dev stack and one QA stack per team, plus the production services. Stop anything else. Keep volumes unless the owner says to delete them.
- **A stack starts when it is needed and stops when it is not,** above all the QA stack.
- **Renaming a stack keeps its data:** pin the volumes to the old names, prove the counts are the same, switch only between runs.
- **Memory is the limit,** not CPU. Check free memory before you start another stack or a browser suite.

## 4. Who tests what

- **Developers** run only the tests for the code they change: the new test that fails without the change, the tests of the files they touched, the type check and the lint. **Never a full suite.** The handover lists what they ran.
- **QA** runs the full suites **once per feature:** the full unit or API suite and the end-to-end specs of the screens the feature touches.
- **The whole end-to-end suite** runs once, when a feature's change set is final, before its last merge.
- **One full suite at a time on the machine.** Ask the coordinator before you start one.
- **A bug is filed before it is fixed:** a Bug issue, then a test that fails, then the fix.
- **A verdict from QA:**
  - says ACCEPT or SEND BACK at a named commit;
  - lists what QA ran;
  - names which tests fail without the change;
  - has screenshots at a phone width (390) and a desktop width (1440) for any screen.
  - A mutation check (break the rule on purpose and see the test fail) is the proof that a test means something.
- **Deep checks** (mutations, security probes) run on the parts that touch security, money, data deletion or another tenant's data.

## 5. Pull requests and merges

- **Three levels of branches:**
  - an **integration branch** for a big release that is not ready for `main` (a small product has none and uses `main`);
  - **feature branches** (`feat/<feature>`), one per feature, based on the integration branch or on `main`;
  - **small PRs** into a feature branch, one per change.
  Bring a branch up to date by **merging its base into it, never by a rebase.**
- **Developers merge their own small PRs** into their feature branch when their own tests pass. No QA verdict and no coordinator merge per small PR.
- **QA tests once per feature,** when the feature branch is done, on the PR into the integration branch (or `main`): the feature's own tests against its "done when" boxes, the full end-to-end suite and the deep checks. QA sends all findings in one batch. Developers fix them, and QA re-checks only the fixes.
- **The integration branch goes to `main` once,** after a final broad QA pass. The owner reviews that one PR.
- **Only the coordinator merges a feature branch,** after QA's ACCEPT, at the exact commit QA tested (`--match-head-commit`).
- **Small fixes outside a feature** (a hotfix, a one-line config change) may go to `main` as one PR with a short QA look.
- **Migrations:** when two branches make the same migration number, the second one generates its migration again after the first merges.
- **Public repositories:** before a merge, scan the diff for client names and secrets. Neither ever goes into a public repository.
- **Bypassing a review rule** needs the owner's yes, once per batch. A confirmed merge policy (below) that names bypass for a branch is that yes, for that branch only.

### Merging and deploying: who approves, and how

Each repository writes down, **per target branch** (`main` or `master`, staging, prod), one **policy** (who decides) and one **mechanism** (how the merge happens). The policies apply to merges into these targets. Small PRs into a feature branch follow the rules above.

**Policies:**

| Policy | Who decides | The agent may merge when |
| --- | --- | --- |
| `human-approves` | A named human, with an approval in the host (GitHub review or Azure DevOps vote). | The approval is on the PR. The agent then completes the merge. |
| `qa-gate` | The gate. No human click. | All of these are true: the full end-to-end suite is green on the final change set; a QA agent that is not the author reviewed it and moved the card to In Staging; CI is green. |
| `owner-ok-in-chat` | The owner, with an explicit OK in chat for this one change. | The agent has quoted the OK on the card. |

**Mechanisms:**

- **GitHub:** an approving review from a different account (the QA agent's account or a GitHub App). Or an admin bypass where the branch rule allows it (`gh pr merge --admin`), with the reason in the PR. GitHub does not accept an author's approval of their own PR.
- **Azure DevOps:** a reviewer vote (+10) from a different identity, then complete. Or "complete with bypass", with a bypass reason, if the identity has the permission *Bypass policies when completing pull requests*.
- **A branch with no rule** (the host or the plan does not offer one): a plain merge at the tested commit (`--match-head-commit`). Nothing stops a wrong merge there, so the policy is the only guard.
- **Never:** an agent approves its own PR with the identity that wrote it. The one exception: the repository's policy says `owner-ok-in-chat` and the owner's OK is quoted. The agent's permission check may still refuse. Then ask the owner for the click.

**Always:**

- The card shows the policy used, the evidence (the end-to-end run, the QA review, or the owner's quote) and the PR link.
- The deploy moves the card (In Staging or Done).
- A merge policy does not replace the owner's go for production (section 8, rule 3). If a merge itself deploys to production, it needs that go.
- **No confirmed policy for a target, no merge.** Ask the owner once, and write the answer into `product-factory.md`. A block marked "proposed" allows nothing yet.
- **Write the policy before the first deploy.** One deploy stalled because no policy was written down: the agent could not approve its own Azure DevOps PR, its token had no bypass permission, and the owner had to click.

**Merge policy block** (copy into the repository's `product-factory.md`):

```markdown
## Merge policy
Rules: the `herdr-product-factory` skill, "Merging and deploying". Status: proposed, owner to confirm.

| Repository and branch | Policy | Mechanism | Approving identity | Evidence on the card |
| --- | --- | --- | --- | --- |
| `org/repo` `main` | `qa-gate` | admin bypass, reason in the PR | none (the gate) | e2e run, QA verdict, CI run, PR link |
```

## 6. Infrastructure and secrets

- **Cloud changes go through code and CI,** with a diff on the PR and a deploy run. A manual step is the exception: write it in `docs/manual-steps.md` with the reason.
- **Before a merge, read the diff of every stack.** A change to the template of a generated secret can make the secret again and wipe its values. Freeze such templates.
- **Agents have their own cloud identity** for unattended work, with the least access that works. Its key lives only in the secret store and is rotated on a schedule.
- **Never print a secret.** A script moves it from the store to where it is used.
- **Never launder a permission.** If an agent's permission check refuses an action, no other agent does it for that agent. Ask the owner.
- **Infrastructure configuration is proved on staging, not in review.** Tests and the diff must pass. The coordinator deploys to staging and checks the result live (the address answers, sign-in works). If it fails, fix forward or revert. QA reviews it first only when it touches security, money, data deletion or another tenant's data.

## 7. Planning and reporting

- **Each milestone has its end state written as "done when" boxes** in its story. Done means every box is checked.
- **Everything works locally before anything is deployed** to a cluster, unless the owner says otherwise.
- **The owner's asks are collected and asked once,** each with a default the work goes on with.
- **The board is the backbone; messages are only a view of it.** Move the card first, then report. Every status and ping links the cards it talks about. Work that a message names but the board does not show is a defect: fix the board in the same tick. (The owner once got progress and a staging deploy by Telegram while the board stayed weeks out of date, and had to rebuild it by hand.)
- **Each hour, on the hour,** the coordinator sends the owner a status:
  - first the usage line: the window's percentage now, where it ends at this pace, and the action taken (lanes started or paused);
  - every milestone, with ✅ when reached, read from the board: the cards per stage, with links;
  - an ETA, and what each milestone waits on;
  - **an efficiency check:** look for waste in the last hour, fix one thing in the same tick, and report in one line what you found and changed. **Always check board drift first:** a merged PR whose issue is still open, a card In Progress with no commit or comment for a day, work deployed to staging whose card is not In Staging, a card waiting on the owner without Ball = Me. Fix every drift you find in the same tick. Look for QA depth that does not match the risk (a full review of a docs or config PR), a stack started per PR where one per batch would do, stacked PRs that conflict after a squash, long relays through the coordinator, idle agents, and a check that cannot prove anything before the deploy.
- **Ping the owner (a standalone message, for example Telegram)** when a direct ask is done (what was asked, the result, any link) and when any work is blocked on the owner (what is blocked, why, the one action needed). Send it as soon as the block is known. The message must make sense without the thread.

## 8. Card stages (the agent moves its own card)

The owner works from one board. Each milestone has one card there. The card is blocked by the product's own ticket, so the ticket's state shows on the card. If there is no card, create one.

Stages, in order:

**Backlog > Ready > In Progress > Ready for QA > In QA > In Staging > Ready for Prod > Done**, plus **Obsolete** (dropped, with a one-line reason).

| Stage | Meaning | Who moves it |
| --- | --- | --- |
| Backlog | An idea or untriaged work. | Anyone |
| Ready | Scoped, with "done when" boxes. Next to start. | Coordinator |
| In Progress | A team is working on it. Ball = Team. | The agent that starts it |
| Ready for QA | Works on the local stack. Waits for QA. | The developer, after its own end-to-end pass |
| In QA | QA is testing it. | QA, when it starts |
| In Staging | Deployed to staging. Agents and humans test it there. Also holds finished drafts and research that wait for the owner’s review. | The coordinator after a deploy; the agent when a draft or research is ready |
| Ready for Prod | Passed staging. Deploys when the owner says go. | The agent, after staging passes |
| Done | Shipped and verified. | The agent, after the owner's go and the deploy |
| Obsolete | Dropped. | Anyone, with the reason |

Rules:

0. **No work without a card.** A lane starts by moving its card to In Progress. Work found on the way gets a card before it is built.
1. **The agent moves the card to the next stage itself,** as soon as the exit condition is true. It does not wait to be asked. It goes all the way to Done, or until it needs the owner.
2. **When it waits on the owner,** set **Ball = Me** and comment what to test, where (the address or the stack command), the checkboxes, and the decisions the owner must make. When the work goes on, set **Ball = Team**.
3. **Ready for Prod does not deploy by itself.** Deploy when the owner says go.
4. **The PR that finishes an issue says `Closes #N`.** A PR that does part of it says `Part of #N` and ticks the matching box in the issue. A deploy to staging moves its cards to In Staging in the same step.
5. **When the card is Done,** close the issue **with evidence:** the merged PRs, the commit on `main`, and the tests that ran. A comment with only "done" is not enough.
6. The agent's GitHub login needs the `project` scope to move cards. If it is missing, ask the owner once.
7. A card that is dropped goes to Obsolete, with a one-line reason.

## If you run on herdr

herdr is a terminal workspace that runs agents in panes. These rules add to the ones above.

- **Name every pane.** One name for the pane tab, the session (`/rename`) and the stacks: `<product>-team<N>-dev`, `<product>-team<N>-qa`. A separate agent that helps a lead is named `<lead>-<role>` and sits in the same workspace as its lead.
- **List the panes** with `herdr pane list`. Each has a pane id such as `wS:p4`.
- **Send a message to another agent:**
  1. Read its pane (`herdr pane read <pane>`) and **check that its input box is empty.** If someone is typing, wait. Never type over a person.
  2. Send the text with `herdr pane send-text <pane> "<one line>"`.
  3. Then press enter with `herdr pane send-keys <pane> enter`.
- **Keep a message to one line** that says who it is from, what is needed and the answer wanted.
- **Park agents that are not in use.** Push their work first. Record each parked agent and the tools it needs (for example a browser or connectors) in the parked-agents list in the repository. An agent that comes back gets the same tools.
- **If a task needs a tool that is off** in your pane (a browser, a connector), do not work around it. Say which tool and why, and ask the owner or the coordinator to restart you with it.
- **Remote control stays on** in every pane.

## Per-repo specifics

This skill gives the rules. The repository gives the facts. Before you start:

1. Read `product-factory.md` at the repository root. It should give: the merge policy block (section 5), the team and lane names, the stacks and ports, the usage window and quotas, the model hints, the board and its project, the Telegram or other ping channel, the cloud identity, and the staging address.
2. Read the repository's `CLAUDE.md` for product-specific rules. Those win over this skill.
3. **If a fact is missing, ask once** (a short list, each item with the default you will use), then write the answer into that repository's `product-factory.md` so the next agent does not ask again.
4. Keep the two files separate. A rule that all products share goes in this skill. A fact about one product goes in its own file.
