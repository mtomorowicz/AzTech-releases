# Re-review after a push

You reviewed a PR, the author pushed fixes, and you want to know if they're right without going through everything again.

1. Open the PR. The review's summary says how many **new iterations** were pushed since the review (on GitHub, each new commit counts as one).
2. Click **Review new changes**.
   The agent reviews only what changed since its review. Your decisions carry over: kept stays kept, dismissed stays dismissed. Findings the push fixed are marked **resolved**, and new ones are added. An earlier finding moves with its code (lines added above it move it down); when the push changed its lines and the agent doesn't say where it is now, it's no longer on lines and is posted as a comment naming its file.
3. Go through the new findings and post as usual.

**Full re-review** instead starts again from scratch, as if there had been no review.

To read the push yourself, pick **Since you last looked** or **Since Claude's review** in the menu next to **Files**: the file list and the diff then show only what changed since. See [Only what's new since you last looked](../pull-requests.md#only-whats-new-since-you-last-looked).

## When the history was rewritten

If the author rebased or force-pushed, the summary says the PR's commits changed. **Review new changes** still reviews what changed in the code. If the commit the review read is gone, it does a full review instead.

## On your own PR

After pushing fixes from [fix mode](../fix-mode.md), **Re-review the changes** in the fix window does the same, by the agent that reviewed the PR. It uses the fix session's model and effort when that's the agent that fixed it.

## Automatically

Turn on **Re-review a PR after its author pushes** in Settings → Notifications, and this happens on its own: once the author stops pushing for 10 minutes, the agent that reviewed the PR reviews what changed, and a notification says what got fixed. See [Re-review after a push](../notifications.md#re-review-after-a-push).
