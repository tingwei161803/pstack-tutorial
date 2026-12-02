# Lessons

Every lesson uses the user's own project as the exercise. The order follows "take an idea to a first feature, then learn to let go", so it differs from the page order of the official guide.

- Every path under "Read" is relative to the pstack install folder, `<pstack>`.
- "Try it" is a template. Each `<angle bracket>` is a blank to fill from the project when the lesson starts.
- If the project already has code, lessons 2 to 4 use "the next feature that isn't built yet" as the subject. There's no need to start over.

## Lesson 0: What pstack is

- Read: `docs/guide/README.md`, and the get started and usage sections of `README.md`.
- Prerequisites: none.
- Ideas: you use pstack by stating a goal plus a check that tells whether it's done. You don't list steps. `/pstack:poteto-mode` is the entry point. It picks a playbook (a fixed list of steps) and calls other skills when a step needs them. A principle is a rule it cites when it makes a decision, and its reply names the one it used.
- Try it: no task this lesson. Ask the user to write one sentence for the project's goal, then a few lines for "what counts as done". Keep both in the chat, and suggest writing them into the project's `CLAUDE.md`. Every later lesson uses them.
- Done when: the user has written a goal and at least one check. A check must be something that passes or fails. "Make it better" doesn't count.

## Lesson 1: Models and budget

- Read: `docs/guide/01-setup.md`, `skills/setup-pstack/SKILL.md`, and the setup-pstack section of `docs/harness/claude-code.md`.
- Prerequisites: none.
- Ideas: pstack splits work into roles (writing code, judgment and prose, review panels, swarm workers), and each role can have its own model and reasoning effort. A smaller budget spends fewer tokens. The settings are written to a rule file and take effect in a new session.
- Try it:

  ```text
  /pstack:setup-pstack
  ```

  Tip: a medium budget is usually enough for a small personal project. At the end it offers to generate a verification skill. If the project has no runnable app yet, say no for now. Lesson 5 covers it.
- Done when: the model rule file exists (at the location `docs/harness/claude-code.md` gives) and contains the `# budget` line.

## Lesson 2: First task, decide with prototypes

- Read: `docs/guide/02-poteto-mode.md`, `skills/poteto-help/references/prompting.md`, `skills/poteto-mode/playbooks/prototype.md`.
- Prerequisites: lesson 1 done, and a new session.
- Ideas: a good prompt states the goal, the check for done, the evidence you want to see, and known constraints. It doesn't say how. For a decision with no precedent (the tech stack of a new project, or a design with several workable shapes in an existing one), pstack compares cheap prototypes rather than arguing on paper (Exhaust the Design Space). The Prototype playbook produces a decision plus throwaway code.
- Try it:

  ```text
  /pstack:poteto-mode <one sentence on what the project does and where it stands>. Help me decide <the decision>: build two or three minimal prototypes to compare. Each must run locally and do <two or three minimum requirements that can be tested>. Give me a comparison table and your recommendation. Don't start the real build yet.
  ```

- What to watch: whether the first paragraph of the reply restates the goal. Whether the todo list matches the Prototype playbook's steps. Whether it says the prototypes are throwaway.
- Done when: the user has picked an option, and the decision is written into the project (for example, a section in `CLAUDE.md`, `README.md`, or `docs/` that says what was chosen, why, and what was rejected).

## Lesson 3: Shape before code

- Read: `docs/guide/04-design.md`, `skills/architect/SKILL.md`, `skills/interrogate/SKILL.md`.
- Prerequisites: lesson 2 done, approach chosen.
- Ideas: `/pstack:architect` settles data shapes, types, and module boundaries before any logic is written (Foundational Thinking, Model the Domain). `/pstack:interrogate` has different models attack the design and keeps only the findings that evidence backs up. Not every task needs every design step. The last section of guide page 4 covers how to judge.
- Try it:

  ```text
  /pstack:architect Design <the core data or module>. <Two or three sentences on what exists in this domain, how the things relate, and how they'll be queried or summarized later>. Give me the types and module shape first, and how a caller would use them. Don't write the implementation.
  ```

- What to watch: whether it writes the caller's usage before it settles the types. Whether illegal states are kept out by the types or schema, not left to runtime checks.
- Done when: the project has a type definition or schema file for the data model, and it's committed.

## Lesson 4: Build the first feature

- Read: `docs/guide/05-build-and-clean.md`, `skills/poteto-mode/playbooks/feature.md`, `skills/tdd/SKILL.md`.
- Prerequisites: lesson 3 done.
- Ideas: in the Feature playbook, the main chat owns design and acceptance, and the code is written by the `poteto-agent` subagent. The diff is cleaned before commit, and `/pstack:no-comments` strips needless comments before review. Done doesn't mean "it compiles". It means the behavior was seen in the real interface (Prove It Works).
- Try it:

  ```text
  /pstack:poteto-mode Build the first feature: <one thing a user can do, from input to seeing the result>. Run it once locally for real and show me, proving that <the stored value> matches <what the screen or output shows>.
  ```

- What to watch: whether it spawns a subagent. Whether the final evidence is a real run or only "tests pass". Whether it lists honestly what it didn't verify.
- Done when: a feature branch has the implementation commits, and the reply includes evidence from a real run (a screenshot, command output, or values read back).

## Lesson 5: Verify and open a PR

- Read: `docs/guide/06-verify-and-ship.md`, `skills/create-verification-skill/SKILL.md`, `skills/poteto-mode/playbooks/opening-a-pr.md`.
- Prerequisites: lesson 4 done, with an app that runs.
- Ideas: a verification skill is a manual written for agents on how to operate this app the way a user does. It lives in the project. With it, an agent can check its own work without handing it back to a person each time. The guide calls this the highest-return step in the whole set. A PR title and body follow a fixed format, and the verification section separates "what was verified" from "what was not". Merge the way your project's rules say.
- Try it (send these separately):

  ```text
  /pstack:create-verification-skill
  ```

  ```text
  /pstack:poteto-mode Open a PR for the work on the current branch.
  ```

- What to watch: whether the verification skill was run once to prove it works before it was handed over. Whether verification uses data kept apart from your normal development data. Whether the PR body states the scope and what was left out.
- Done when: the project has a verification skill (usually `.claude/skills/verify-*/SKILL.md`), and the PR is open.

## Lesson 6: Understand code that's already written

- Read: `docs/guide/03-understand.md`, `skills/how/SKILL.md`, `skills/why/SKILL.md`, `skills/teach/SKILL.md`.
- Prerequisites: the project has the code from lesson 4.
- Ideas: `/pstack:how` explains how the code works now. `/pstack:why` finds out from commits and PRs why it has this shape. `/pstack:teach` combines both and explains until you understand. All three are read-only. Code a subagent wrote isn't yours yet. Use these skills to make it code you understand before you ship it.
- Try it:

  ```text
  /pstack:teach From when I <do some action> to when <the result shows on screen>, which code does it pass through? Teach it in segments, one at a time. After each segment, stop and ask me one question. Move on only when I answer correctly. If I get it wrong, explain it again a different way.
  ```

  The "segments, one question each" part is deliberate. Hearing the whole path in one go feels like understanding at the time, and most people can't retell it afterward.
- What to watch: whether it marks what it saw in the code versus what it inferred. Open the files and check that the line numbers it cites really say what it claims.
- Done when: the user can describe in their own words the path data takes from input to screen. Ask them to say it once without notes. It must cover at least three things: whether writing and displaying happen in the same request or flow, what was added to storage, and whether the number or result on screen is stored or computed on the spot.

## Lesson 7: Steer with one line

- Read: `docs/guide/08-principles.md`, and Steer in one line in `skills/poteto-help/references/prompting.md`.
- Prerequisites: `/pstack:poteto-mode` has run at least once.
- Ideas: when the agent drifts, you don't need a long correction. Restate the goal, or name one principle. That's enough, because it has already read the rule. Start with the three most used: Prove It Works (show real evidence), Laziness Protocol (make the smallest change), Fix Root Causes (fix the cause, not the symptom). To check it really applied the rule, look for the decision the principle changed in its reply. Saying "new task" makes the mode pick a fresh playbook.
- Try it: pick a small change, deliberately say only half of what you want, wait for the report, then steer with one line.

  ```text
  /pstack:poteto-mode <a small change that affects only display or format, clear about what changes and what stays>.
  ```

  After it reports, send:

  ```text
  Apply prove it works. Use the verification skill for real, show me the actual result on screen, and match it against the stored value. Don't give me only test results.
  ```

- What to watch: what it offered as evidence of "done" the first time. Whether the reply after steering says which principle changed which decision. Whether it stayed in scope and touched only the layer it should.
- Done when: the user has sent one steering line that names a principle, and saw the reply change because of it.

## Lesson 8: Let it run on its own

- Read: `docs/guide/07-overnight.md`, `skills/show-me-your-work/SKILL.md`, `skills/poteto-mode/playbooks/autonomous-run.md`.
- Prerequisites: lesson 5 done. The guide says to earn trust before letting go. Without a verification skill, don't run unattended tasks.
- Ideas: an unattended task needs a contract with five parts: a finish check every iteration can run (not a duration), an isolated worktree, answers given in advance to what it would stop to ask, a decision log, and an exit for when it's stuck. `/pstack:show-me-your-work` records decisions as a TSV, one row per decision. When you return you audit from it, reading the Attention section first. Write the finish check against raw values, not against rounded or formatted display text. Otherwise it may never pass, or it may push the agent to change something it shouldn't.
- Try it: this lesson can be read-only. To try it, pick a task with a clear scope:

  ```text
  /pstack:poteto-mode I'm stepping away for an hour. <A feature with a clear scope>. Done means that after operating the app with the verification skill, <an equation or condition that can be compared, on raw values>. Work in a new worktree off the main branch. Don't ask me before committing. Keep a decision log and commit it to the branch. If you're stuck for more than twenty minutes, stop and write up why. Don't merge. Don't deploy.
  ```

  When you're back, in the same chat send:

  ```text
  /pstack:show-me-your-work tell me what you just did
  ```

- What to watch: whether the evidence in each log row points at something real (a commit, a file path, a screenshot). Whether it held to "don't merge, don't deploy". Whether the finish condition was quietly loosened.
- Done when: the user has read the lesson and can name the five parts of the contract, or has run it once and read the decision log. Either counts.

## Lesson 9: Make it yours

- Read: `docs/guide/09-make-it-yours.md`, `skills/reflect/SKILL.md`, `skills/correct/SKILL.md`, `skills/automate-me/SKILL.md`.
- Prerequisites: a few real runs on record.
- Ideas: three tools help you shape pstack to yourself. `/pstack:reflect` turns what a finished task taught into skill edits. It keeps only lessons that would change future work, and waits for your approval before touching files. `/pstack:correct` finds the mistakes you keep correcting and blocks them with structure where it can: architecture is strongest, then types or lint, then tests, with docs last. `/pstack:automate-me` drafts your own mode from your transcripts. Add a skill or a check when the same failure shows up a second time.
- Try it: `/pstack:reflect` reads only the current chat, so send it in the chat that just finished a task, such as the one from lesson 8:

  ```text
  /pstack:reflect Look back at this run. What should go into the project's skills or rules so next time doesn't hit the same thing? I noticed <one to three things that got stuck or caused rework>. List the proposals first. Change only the ones I approve.
  ```

- What to watch: whether it lists proposals and waits for approval before editing. Whether the edits land in your project's own skills or rule files, not scattered through pstack's source files. Whether one-off events go to the backlog and don't all become rules.
- Done when: at least one edit you approved is committed, or you read the proposals and chose to adopt none. Both count.
