# Recording a fully local app

Use this checklist when Abhi requests a video recording of an application workflow. Record the real local application and the services that support it.

In Obsidian, read `.agents/skills/verify-ui/SKILL.md` from the current checkout and use its relevant references for recording commands, E2E execution, diagnostics, and PR artifacts. Apply this checklist's requirements for the real local application when using those procedures. A mocked GraphQL sandbox is not a substitute for the required backend and workers.

## 1. Start the complete workflow

Follow the repository's development-server instructions. Start the frontend, backend, workers, and local dependencies required by the workflow.

Verify service health and browser login before recording. A responding frontend does not prove the backend or workers are ready.

## 2. Recover missing generated artifacts

If startup reports missing modules or generated files, run the repository's setup command, then retry once. Inspect any new failure before repeating setup.

## 3. Diagnose startup failures at the source

For HTTP 502 or login failures, inspect backend and proxy logs first. The application may have crashed before authentication.

Recheck current health when resuming an earlier attempt. Old blocker reports may no longer describe the environment.

## 4. Clear stale frontend errors

If the frontend reports a missing file, check whether the file now exists. If it does, restart the frontend development process and wait for the rebuild.

Confirm the page loads successfully before starting the recording.

## 5. Verify local configuration across processes

Apply required local feature flags and configuration to every process involved, including background workers.

Verify effective values rather than assuming an override propagated. In-memory overrides may disappear after restart. Avoid changing shared environments to enable a local test.

## 6. Test recording prerequisites early

Use the repository-pinned browser automation tool and install its required browser and video encoder.

Make a short disposable recording. Confirm it plays, captures the intended window, and has readable text. Set the viewport and recording resolution before the real run.

## 7. Prepare realistic, repeatable fixtures

Create local test data through supported application paths where practical. Confirm the app can discover and display it. Database existence alone does not establish visibility.

Plan how to restore the initial state before testing a workflow that changes it. Keep the workflow repeatable so a successful rehearsal can be recorded again.

## 8. Record the actual workflow

Show the initial state, user actions, confirmation steps, and final result. Exercise the real local application and its services.

For error cases, create a controlled local failure condition and verify the application handles it. Disclose any deliberate data changes used to trigger the error.

## 9. Keep evidence clear

Save a separate recording for each scenario. Check the resulting files before declaring success.

Keep useful logs and before-and-after state alongside the videos. Label diagnostic overlays as evidence rather than application UI. Keep unsuccessful attempts separate from passing recordings.

Exclude credentials, session tokens, and sensitive data from recordings and logs.

## 10. Publish and verify

Upload recordings using the destination's supported attachment mechanism. Avoid committing videos solely to host them.

Verify the uploaded links and preserve existing descriptions. Document any recording limitations, local setup changes, and cleanup needed.
