# Troubleshooting

## Signing in

**"Azure CLI is not signed in"**
Run `az login` in a terminal, then retry. If your organization is in another tenant than your default one, the message shows the command with the tenant (`az login --tenant …`). You can also set the tenant in Settings → Azure DevOps.

While the sign-in keeps failing (or Azure DevOps keeps refusing the account `az` is signed in with), the app checks it again after a minute, then 5, 15 and 60 minutes, instead of asking `az` on every request. **Check sign-in** in Settings, or coming back to the app's window, checks at once.

**Posting to GitHub: "You have a pending review on GitHub"**
You started a review on github.com and didn't submit it, and GitHub takes no other review of yours on that PR until you do. Submit or discard it there, then post again: nothing was posted.

**"GitHub CLI is not signed in"**
Run `gh auth login` in a terminal (for GitHub Enterprise, with `--hostname` and your host), then retry.

**The PR list is empty**
- Check the project in the title bar, and the **Needs me** / **My PRs** / **All active** tab.
- Check the filters: when they hide every PR, the list says how many and offers **Clear filters**.
- On GitHub, check the organization in the title bar.

## Agents

**"…no key is stored. Add one in Settings."**
In Settings → Claude, choose **API key**, paste your Anthropic key and click **Save key**, then **Save changes**.

**Copilot: the check fails, or a model is missing**
**Check Copilot** in Settings says why. With **GitHub sign-in**, sign in with the Copilot CLI or `gh auth login`. With a **GitHub token**, it needs to be a fine-grained token with the Copilot Requests permission, saved with **Save token**. The models listed are the ones your Copilot plan offers.

**Reviews start with another agent than your Default reviewer**
Your default didn't pass its last check, so reviews start with one that did. Settings says so under **Default reviewer**. Fix what its check said (sign in, say), then click **Check … again** there. The app also checks it again each time it starts.

**OpenCode: no models**
Connect a provider in OpenCode first: `opencode auth login`, then **Check OpenCode** in Settings.

**The first review is slow**
Each agent's runtime is downloaded once (about 40–110 MB): Claude's with its first review, Copilot's and OpenCode's when you check them in Settings or open their tab. The first review of a repository clones it. Both are kept for next time.

**A review failed**
The review says why, with **Try again**. Its **Activity** tab shows what the agent did up to then. If it stopped at your **budget cap**, raise the cap in Settings.

**"This review didn't read the diff"**
The agent couldn't run git in the review's checkout, so it read the files without seeing what the PR changed, and its findings may be off. The box says why; click **Review again**. If it happens again, the review's **Activity** tab shows each git command and what went wrong.

**A question cost more than the last one**
The agent's session wasn't cached any more, so it was read again in full. See [What a question costs](ask.md#what-a-question-costs).

## Limits

**"GitHub's limit for your account is used up until …"**
GitHub allows each account so many requests an hour, and other tools signed in to GitHub as you use the same allowance. The app sends GitHub nothing more until then, and the list and the background checks pick up again on their own. **Usage and spend** → **Limits** shows how much of the hour is used.

**"Azure DevOps asked the app to slow down"**
Azure DevOps limits how much each person asks of it in a few minutes, and other tools signed in as you count too. The app waits as long as it says, usually a minute, then carries on.

**A notification says a usage limit passed 80%**
You asked to be told (Settings → Notifications → **A usage limit passes**). Click it for **Usage and spend**, which shows each limit and when it starts again.

## Notifications

**No Windows notifications**
- Check Settings → Notifications: each kind has its own switch.
- **Send test notification** there. If it doesn't show, check Windows Settings → System → Notifications (is AzTech PRador allowed?) and Do not disturb.
- The app needs to be running: in the tray counts. Turn on **Keep AzTech PRador running in the system tray when the window is closed**, in Settings → **General**, under **Refresh and budget**.

If the background checks are failing, Settings → Notifications says so, with **Open log**.

## Fix mode

**Fix… isn't there**
It's only on PRs you created.

**"The folder is on …: check out … first", "The branch is behind the PR: pull first" or "The folder doesn't have the PR's latest commit"**
Switch your clone to the PR's branch and pull, in your usual git tool, then press <kbd>F5</kbd> in the fix window to check again.

**"The branch's latest commit isn't the PR's, though its files are the same"**
You reworded or amended a commit you'd already pushed, and haven't pushed it again: the files are the PR's, the commit isn't. In your git tool, push it with a force-push (with lease), or reset your branch to the PR's. Then click ↻ next to the folder, or press <kbd>F5</kbd>.

**"The branch and the PR have gone different ways"**
Your branch and the PR's each have commits the other doesn't: it says how many. Sort it out in git (say, reset your branch to the PR's, keeping a copy of any work of yours), then press <kbd>F5</kbd>.

**Start anyway is ticked, and Start fixing still can't be pressed**
**Start anyway** covers only uncommitted changes. Whatever is in red under **Your checkout** has to be sorted out first; the line beside **Start fixing** says what it's waiting for.

**"A rebase is in progress in the folder" (or a merge, a cherry-pick, a revert)**
Git is in the middle of something in your clone. Finish it or abort it in your git tool, then press <kbd>F5</kbd>. The Commit dialog waits for the same, and for your folder to be back on the PR's branch.

**"This folder is a clone of …, not of …"**
Link the clone of the PR's repository: **Change…** next to the folder.

**"This folder has an .opencode folder"**
OpenCode would run the plugins in that folder outside fix mode's checks, so it can't fix there. Fix with Claude or Copilot instead.

## Disk space

The clones and PR checkouts are kept for the next review. **Local repo cache**, in Settings → **General**, under **Refresh and budget**, shows how much space they take: **Clean up now** removes the ones no longer needed, and **Clear everything** removes them all (they come back on the next review).

## Still stuck

Settings → Notifications → **Open log** opens the folder with the app's log. It helps to say what you were doing and when.
