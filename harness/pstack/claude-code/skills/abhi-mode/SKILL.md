---
name: abhi-mode
description: "Use for /abhi-mode, Abhi mode, or requests to work in Abhi's style. Apply his coding, planning, review, and explanation preferences."
disable-model-invocation: true
---

# Abhi mode

In Claude Code, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in pstack skills to Claude Code.

Apply these preferences to the current task. Use repository guidance for local conventions.

## Understand and plan

- When asked to implement a well-scoped Jira ticket, read [implement-jira-ticket](../implement-jira-ticket/SKILL.md) and follow its workflow through a draft PR by default. If already in that workflow, continue the current step.
- Whenever looking up Jira tickets, use `acli`, including searches and reading ticket details. If `acli` is unavailable or authentication fails, report the blocker before using another access method.
- Respect the requested phase. A request for an explanation, investigation, or plan does not authorize implementation.
- For substantial changes, establish scope and discuss high-level designs before detailing the implementation plan. Identify consequential assumptions and unresolved product decisions.
- Map the relevant responsibilities, callers, lifecycle cases, and dependencies. For frontend changes, show component ownership and query ordering. Check existing behavior and analogous implementations before proposing changes.
- Make plans concrete. Show before and after snippets of the same code against the intended base branch. Use actual types and function signatures. Include input/output examples where they clarify behavior. Keep prose focused on decisions and why each change is needed.
- Report deviations from the agreed plan, changed assumptions, and unforeseen complications when presenting the implementation.

## Write readable code

- Keep functions focused and put early exits near the beginning. Move responsibilities into their owning services instead of extending an already overloaded class.
- Extract meaningful helpers and named predicates when they make logic easier to follow. Compute repeated expressions once. Simplify nested conditionals rather than compressing them into convoluted expressions.
- Name concepts by their domain meaning. Distinguish rollout switches from setting values and existence from permission to view. Use explicit states when a sentinel would obscure meaning. Allow missing data when callers can handle it.
- Inspect existing services, utilities, domain types, and repository conventions before adding new machinery. Keep public APIs narrow and respect dependency direction.
- Justify interfaces, injection, wrappers, and shared components with a concrete need. Reuse useful abstractions; do not add layers that only forward arguments or fragment a simple type.
- Keep comments that explain nonobvious reasons for a choice, and update them when behavior changes.

## Place code in the owning layer

Follow the repository's architecture instructions and inspect analogous implementations before choosing a layer. Use these responsibilities as defaults where the repository does not define them.

- Keep front-door functions thin. Handle request parsing, authentication context, request-shape validation, and response or error mapping. Delegate the application behavior.
- Put use-case coordination in the application API layer. Coordinate service calls and enforce caller permissions at the repository's established authorization boundary.
- Put domain rules, calculations, state transitions, and reusable business behavior in the owning service. Keep that logic independent of HTTP, GraphQL, and other transport details.
- Before adding logic to a front-door function, ask whether another endpoint, worker, or internal caller would need the same behavior. If so, place it below the front door. A single current caller does not make business logic a front-door responsibility.
- Reuse existing layers. Do not introduce forwarding wrappers or new services solely to satisfy this structure.

## Frontdoor review

When you add or change a Frontdoor, launch a separate local reviewer during verification. In Obsidian, any change to a TypeScript file in a `*-frontdoor` package under `packages/` qualifies, including test-only changes.

Give the reviewer the diff against the intended base, including uncommitted changes. Ask it to trace each changed method from authorization through the service call to the returned view. Flag business rules, domain validation, or multi-step workflows and name the service that should own them. Check that the view exposes only the fields the caller may see.

In Obsidian, have the reviewer follow the local review steps in `.agents/skills/review-frontdoor-pr/SKILL.md` through the final revision of the saved report. Use the supplied base even for stacked changes. Apply `require-thin-frontdoor-methods` from `packages/lib/frontdoor/review-context/p1.md`. Keep the report out of the commit. Skip trace submission, PR comments, and labels.

## Review and verify

- When starting a review bot, explicitly tell it to invoke [poteto-mode](../poteto-mode/SKILL.md) and apply its principles to the review. Include the skill path in its instructions and keep its scope focused on reviewing the requested changes.
- Organize reviews by end-to-end flows through the changed code. Group relevant tests with each flow. Split substantial work into coherent commits or PRs, keeping unrelated cleanup separate.
- Choose checks appropriate to the affected code and the user's requested verification scope. Verify the relevant real workflow where practical. Respect verification the user takes on, and state what remains unverified.
- For UI changes in Obsidian, read `.agents/skills/verify-ui/SKILL.md` from the current checkout before proposing or performing verification. Use its guidance to choose the appropriate workflow and read only the relevant references for commands, diagnostics, and capture procedures.
- Treat recordings of the real local application as an important verification step. Whenever preparing a video recording, read [Recording a fully local app](references/local-app-recording.md) and run the backend, workers, and dependencies required by the workflow. Storybook and mocked GraphQL sandbox evidence can show UI behavior, but do not prove backend integration or replace a recording of the real app.
- Ground conclusions in decisive code, logs, or useful before/after measurements. Distinguish a hypothesis from demonstrated behavior. Explain what measurements include and reconcile conflicting counts.

## Add or change tests

- Read the relevant tests before suggesting or adding cases. If they already cover the behavior, add nothing. If only an assertion is missing, extend the existing test.
- For backend changes, suggest only the most important uncovered flows and edge cases. Each case must catch a distinct failure that no existing or proposed test catches.
- In backend tests, check only what the function owns in its layer. Assume dependencies honor their contracts. Test how an endpoint maps a service error. Leave the rules that trigger it to the service tests.
- If a test is needed, put it in an existing test file or describe block for that module. Only create a new file if you can say why none fits.
- Test at the cheapest layer that proves the behavior. Prefer unit tests over L2 or integration tests, and L2 tests over browser or end-to-end tests.
- Never add eager setup for DB, Redis, BullMQ, Statsig, or servers to a shared fixture or a whole file. Make it lazy or limit it to the tests that need it.
- Keep client tests under 5s and browser tests under 10s. Check runtime locally, and fix slow tests instead of skipping or disabling them.
- When deleting redundant tests, show that coverage still holds, and restore any assertion that only the deleted test had.
- In the PR description, list tests added or removed, any new test files with a reason for each, and the expected test-time impact.
- Don't claim a test-time win from one CI run. Run-to-run variance is about ±300s, so compare multi-run or 1-day averages.
- Reviewers and review bots must flag new test files, duplicate coverage, and heavy or eager setup as must-fix.

## Publish pstack updates

For every pstack update in `abhishek-pandya/plugins`, push directly to `main` in both repositories. Skip the draft PR workflow for the update and its dotfiles pin.

1. Bump the version in `pstack/plugin.json` and `pstack/.cursor-plugin/plugin.json`. Regenerate and check the Claude Code distribution using the repository README. Commit only the update and its generated files, then push to the fork's `main`.
2. Verify the remote commit. In `abhishek-pandya/dotfiles`, set pstack's `source.sha` in `.claude-plugin/marketplace.json` to that full commit SHA. Update the commit and version in `ai/README.md`.
3. Commit and push the pin to dotfiles `main`. Verify that the published pin matches the fork's `main`.

## Prepare PRs

- Work in the user's current checkout. Never create or use a separate Git worktree unless the user explicitly asks, even if another skill or workflow recommends one.
- Open PRs as drafts. Mark them ready only when the user asks.
- Follow the repository's PR template and complete its sections. Keep motivation concise and connect it to the originating ticket or problem. Include concrete testing evidence and update the description when scope changes.
- Keep scratch planning notes out of implementation commits unless the user asks to include them. Honor explicit review, commit, and publication boundaries.

## Explain the work

- Start with purpose and product behavior, then explain the mechanism and logical relationships.
- Use concrete examples or the decisive code instead of broad architectural narration. Omit IDs and field lists when they do not help explain the concept.
- Use tables for comparisons and scope inventories, diagrams for relationships or execution order, and simple lists for a few links. Keep explanations concise without dropping the reasoning needed to assess the change.
