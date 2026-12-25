# storybookburrow-timer

A timer. Three times a day it starts a posting job that lives in a separate, private repository. This repo holds no tokens.

`media/` holds pictures for Instagram posts. Instagram can only fetch a picture from a public link, so the pictures that are about to be posted are served from here.

## Why it exists
GitHub's built-in schedule often starts hours late or not at all. GitHub's dependable way to wait, an environment wait timer, is free only in public repositories. So the timer lives here.

## How it works
1. A run works out the next slot (12:00, 16:00 or 20:00 US Eastern).
2. It waits in an environment whose wait timer covers most of that time (`w-0`, `w-20` … `w-960`, in minutes). Waiting uses no runner time.
3. It sleeps the last few minutes, starts the posting job, and starts the next run of itself.

The cron in the workflow is only a restart button. It does nothing while a run is already waiting.

## Setup
- **Secret `PUBLISH_KEY`:** a fine-grained GitHub token limited to the posting repository, with the single permission *Actions: read and write*. Only the owner enters it.
- **Environments:** `w-0` (no timer) and `w-20` to `w-960` in 20-minute steps, each with that wait timer.

## Stop or change
- **Stop:** Actions → Timer → ⋯ → Disable workflow, and cancel the waiting run.
- **Other times:** change `SLOTS_UTC` in `.github/workflows/timer.yml` (times are UTC). US summer time starts on 14 March 2027: the slots then move one hour earlier.
