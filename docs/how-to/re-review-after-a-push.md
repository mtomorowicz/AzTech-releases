# Re-review after a push

You reviewed a PR, the author pushed fixes, and you want to know if they're right without going through everything again.

1. Open the PR. The review's summary says how many **new iterations** were pushed since the review (on GitHub, each new commit counts as one).
2. Click **Review new changes** (or press <kbd>R</kbd>).
   The agent reviews only what changed since its review. Your decisions carry over: kept stays kept, dismissed stays dismissed. Findings the push fixed are marked **resolved**, and new ones are added. An earlier finding moves with its code (lines added above it move it down); when the push changed its lines and the agent doesn't say where it is now, it's no longer on lines and is posted as a comment naming its file.
3. Go through the new findings and post as usual.

When another agent's review is out of date too, **Also review with** under the button lists it: tick it, and both review what's new.

## Full re-review

**Full re-review** (and **Re-run**, when nothing new was pushed) reads the whole PR again. The agent isn't told what it found before, so it looks with fresh eyes. What you decided is kept all the same:

- a finding it makes again, at the same lines and about the same thing, stays as you left it: dismissed, kept with your edits, or posted, and never posted twice. The summary says how many those are.
- another finding at lines where you dismissed or posted one is yours to decide on. Its card says what you did there, and **Show the comment** opens the one you posted. The post dialog says it too.

To read the push yourself, pick **Since you last looked** or **Since Claude's review** in the menu next to **Files**: the file list and the diff then show only what changed since. See [Only what's new since you last looked](../pull-requests.md#only-whats-new-since-you-last-looked).

## When the history was rewritten

If the author rebased or force-pushed, the summary says the PR's commits changed. No diff shows only what's new then: comparing the old commits with the new ones would show everything the target branch gained in between too. So **Review new changes** reads the whole PR again and checks the earlier findings against it. Your decisions carry over and fixed findings are marked **resolved**, as after any push.

## On your own PR

After pushing fixes from [fix mode](../fix-mode.md), **Re-review the changes** in the fix window does the same, by the agent that reviewed the PR. It uses the fix session's model and effort when that's the agent that fixed it.

## Automatically

Turn on **Re-review a PR after its author pushes** in Settings → Notifications, and this happens on its own: once the author stops pushing for 10 minutes, the agent that reviewed the PR reviews what changed, and a notification says what got fixed. See [Re-review after a push](../notifications.md#re-review-after-a-push).
