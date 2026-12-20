---
name: long-generation-timeout-alignment
description: Align timeouts for long-running generation
---

# Align timeouts for long-running generation

## Measure the real generation time first

- Measure the backend time for a real slow generation case before you set or change any timeout.

- Record the slowest honest case you have seen and treat that time as the floor for every layer that waits on the work.

- Read the backend log and the proxy log for the same request before you blame the frontend or the model.

- Treat a fast unit test or a mocked response as no evidence about a slow real generation time.

## Align every layer on one budget

- List each timeout that sits on the request path, including the browser request, the frontend fetch, the backend to model call, the reverse proxy and any gateway in between.

- Set the outer layers to at least the measured backend time plus a clear margin and never leave an outer layer shorter than an inner layer.

- Give a hedged or backup call the same read timeout as the primary call so the backup is not killed before it can answer.

- Share one total budget across primary and backup attempts and cancel in-flight work when the budget ends instead of stacking independent timeouts.

- Change the timeout values in the same deploy as the generation change and re-check every layer after the deploy.

## Prefer async work with polling for slow generation

- Move a generation that can run longer than a safe synchronous window to an async endpoint that returns a job id at once.

- Poll the job status on a steady interval and keep polling until a terminal state instead of stopping after a fixed number of attempts.

- Show the user a clear error state when polling cannot reach the server and keep the job id so the user can recover the result later.

- Deduplicate a repeated submit so a retry does not start a second paid generation for the same request.

- Keep the synchronous route only for work that you have measured to finish well inside every layer timeout.

## Verify the whole path under a slow case

- Run one real slow generation through the browser, the proxy and the backend before you report the fix done.

- Check the proxy access log and the backend log for the same slow request and confirm both record success.

- Test the backup path with a primary that is slow enough to trigger it and confirm the backup can finish inside the shared budget.

- Test the polling path past the old hard stop and confirm it still reaches a terminal state.

- Treat a user screenshot or a live browser run that contradicts your claim as the truth and fix the miss before you claim completion again.


## Alternatives for better results

- Split a large batch into smaller jobs that each finish inside the budget when one job cannot.

- Cache a repeated generation result by its input hash so a retry returns the finished work instead of running again.
