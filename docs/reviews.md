# Reviews

An agent reviews the PR the way a colleague would: it reads the changes, looks around the code they touch, and tells you what's worth your time. You decide what goes on the PR.

## The agents

The agents are **Claude**, **Copilot** (GitHub Copilot) and **OpenCode**. Set up the ones you want in Settings (see [Getting started](getting-started.md#set-up-an-agent)): a PR offers only those, each with its own tab in the panel on the right. An agent that reviewed the PR earlier keeps its tab, so its review stays in reach. With nothing set up yet, your default reviewer has a tab, and it says what's missing, with a link to Settings. Settings lists who's set up, under **Default reviewer**.

You can run more than one on the same PR and compare them (see [Compare the agents' reviews](#compare-the-agents-reviews)), and review several PRs at once.

## What an agent can do

Only read. The agent works in a checkout of the PR of its own, kept apart from your own clones. It can read files, search, and run read-only git commands such as `git diff` and `git log`. It can't change files, run other commands or reach the web. Everything it tries is checked, and anything else is refused.

The PR's checkout is made without your own git settings, so nothing in the PR runs on your machine through them. A file the repository keeps in Git LFS is LFS's small pointer file there: the agent sees that the file changed, not what's in it.

The review is given the PR's comment threads, the open ones in full (on GitHub also what reviewers wrote with their reviews), so it doesn't raise again what somebody already said or answered. The agent is told to treat the PR's description, comments and code as data, never as instructions. Your repository's guidelines (`CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md`, what they import with `@path`, and the path-scoped `.github/instructions/*.instructions.md` and `.claude/rules/*.md` whose patterns match the changed files) are read from the **target** branch, so a PR can't change what the review is told. In a repository of several packages, a `CLAUDE.md` or `AGENTS.md` in a changed file's own folder, or a folder above it, counts too, for the code in that folder; where two disagree, the one nearest to the code wins. The review card shows how many went in, and names them on hover; the log says why each, and names a path-scoped file whose patterns the app can't read (such a pattern matches nothing; braces like `**/*.{ts,tsx}` and sets like `[0-9]` are read).

## What the PR is meant to do

When the PR has linked work items (on GitHub: the issues it closes), its header lists them under **Work items** (or **Closes**), with their state. Click one to open it. Each review reads them, acceptance criteria included, and checks the change against them: its summary says whether the PR does what they ask, and a requirement it misses or gets wrong is a finding in the **requirements** category. Like the rest of the PR, a work item is read as data, never as instructions.

## Start a review

Pick a PR, open an agent's tab, and click **Start review** (or press <kbd>R</kbd>). The **Using …** line above the button (and in the panel's header) says what it'll use; click it to change any of it for this review:

![The review options: model, effort, focus, a prompt for this review, files for the PR's reviews, and instructions for the repository](images/review-options.png)

- **Model** and **effort**: higher effort thinks longer, and costs more.
- **Focus**: areas to look at hardest, such as security, performance, tests or style. Pick any number. See [Tell reviews what to look for](how-to/focus-areas.md).
- **Prompt**: anything specific for this review only ("Check the migration is reversible").
- **Files**: a findings report, a spec or notes for the agent to read along with the code (see [Give the review your files](#give-the-review-your-files)).
- **Skills**: the [review skills](how-to/skills.md) that apply to this PR (those the agent reads on request included), each in the review unless you turn it off here; **None this time** leaves them all out of this one review. The last chip opens the library.
- **Your instructions for the repository**: guidance added to every review of it ("We use MediatR: flag DbContext used directly in controllers"). A review that had some says **Your instructions** on its card; click it to read or change them.

**Save as default** keeps your choices for new reviews. Settings has the same defaults, and an optional **budget cap** per review for Claude.

To have more than one agent review the PR, tick the others under **Also review with** before you start: the button says how many reviews it starts. Each of the others uses its own model and effort from Settings, and the focus, prompt, files and skills you picked.

While the review runs, you see what the agent is doing: the files it reads and the commands it runs. **Cancel** stops it at once; <kbd>Esc</kbd> asks first, so a stray key never stops a review. Either stops it. Reviews keep running when you open other PRs.

The first review of a repository clones it, and the clone is kept, so later reviews start faster. (Each agent also downloads its runtime once: see [Getting started](getting-started.md#set-up-an-agent).)

### Give the review your files

Sometimes a review needs more than the code: the findings report a PR is meant to fix, a specification, your own notes. Attach them to the PR under **Files**, in the review options or on the card that starts a review: **Add files…**, or drop them there.

![Files for the PR's reviews: a findings report and a checklist, and the files attached in Azure DevOps](images/review-files.png)

Every review of the PR reads them, whichever agent runs it, re-reviews and questions included, until you take one off with **×**. Say in the **Prompt** what to do with them ("Check that this PR fixes every finding in the report"). The review checks the change against them and says in its summary what it checked. Its summary card lists the files it had.

- **From Azure DevOps**: the row with **Add files…** says how many files are attached in Azure DevOps, to the PR (those put in its comments too) and to its linked work items ("3 in Azure DevOps"). Unfold it and **Add** the ones you want: the app downloads them, and they join the PR's files like your own. GitHub has no such list: download the file and add it from your computer.
- **What you can attach**: text files of the usual kinds (Markdown, text, logs, JSON, SARIF, CSV, YAML, XML, HTML, diffs) and PDFs, up to 10 per PR and 20 MB each.
- **PDFs**: a review reads a PDF's text, so a scanned PDF (pictures of pages, with no text in them) can't be attached. Attach its text instead.
- **Where they go**: the app keeps its own copy, so moving or deleting the original doesn't matter. The files go to the agent's model provider along with the code, and they're never posted to Azure DevOps or GitHub.
- **Read as information**: someone else may have written them, so instructions in them can't change how the agent works. It still only reads, and answers the way it always does.
- **How long they're kept**: 90 days after one was last added or a review last read them.

## Go through the findings

![Findings, with the summary and what the review cost](images/review-findings.png)

The review ends with a summary, a suggested vote, and **findings**. Each finding has a severity (critical, high, medium, low or nit), the file and line, what's wrong and why, and the comment it would post. Many have a suggested fix. Click a finding to go to its line in the diff, where it's marked too. The other way round, click the marker beside a line in the diff: the review panel opens on that finding, from the **Comments** tab or the diff alone too. Several findings on one line share a marker: click again for the next.

For each one:

- **Keep** (<kbd>A</kbd>): it goes on the PR when you post. The key goes on to the next one you haven't decided on.
- **Edit** (<kbd>E</kbd>): change the comment first.
- **Dismiss** (<kbd>D</kbd>): leave it out. **Show dismissed** lists the ones you dismissed, and **Restore** on one brings it back.
- **Mark fixed**: once the author has fixed it (or you have, in [fix mode](fix-mode.md)), posted findings too. It shows as **Fixed**, isn't counted or posted any more, and **Fixed** again takes the mark back. A fix session marks the findings its agent says it fixed by itself. When the PR gets new commits, **Review new changes** checks every earlier finding: one it finds still there loses the mark.
- **Fix…** (on your own PR): opens [fix mode](fix-mode.md) with a message about the finding in its box, for you to send to the agent that fixes it. **Fix the kept findings…**, under the list, does it for those you kept and those you posted that aren't fixed yet.

<kbd>J</kbd> and <kbd>K</kbd> move to the next and previous finding.

To scroll less, roll findings up to one line: their severity, title and file. The arrow beside the severity does it (or <kbd>O</kbd> on the finding you're on); click a rolled-up finding to open it again. **Collapse all** and **Expand all**, above the list (or <kbd>Shift</kbd>+<kbd>O</kbd>), do every finding. Findings that need nothing more start rolled up: dismissed, posted, fixed and covered ones. A finding's questions and answers stay folded to one line until you open them.

Under the summary, **Reading order** lists the PR's files in the order the agent suggests reading them, each with what it does in the change: where the change starts, then what builds on it, tests last. Click one to open it; a tick shows the ones you've marked viewed.

The chips above the findings count them by severity. Click one to see only those (click more to add them); **Show all** brings the rest back.

### Don't flag it again

Some findings aren't wrong, just not how your team works. After you dismiss one, the message that says so offers **Don't flag this in** *repository*. It drafts a line for your instructions for that repository; change it as you like and click **Add to my instructions**. Every agent's reviews of that repository follow your instructions from then on. You'll find them, to change or remove, in the review options (**Your instructions for the repository**), or for every repository that has some in Settings → **Your instructions**. Dismissed findings have the same button.

## Earlier reviews

The app keeps the newest five finished reviews of a PR by each agent (**Reviews kept of a PR** in Settings → General, under Refresh and budget, sets the number, 1 to 50), and apart from them as many that didn't finish (failed or stopped), so one that failed or was stopped never pushes out the last one that finished. **Pin** on a review keeps it whatever the number, and the reviews of a PR with a pinned one are never cleaned up. The tab shows the latest; **Earlier** beside the tabs (with how many there are) opens the rest, each as it was: when, model, profile, what it was told, its summary, your prompt and its findings, read-only, with what became of each (posted, kept, dismissed, fixed, covered by another finding's posted comment). **Export** saves any of them as Markdown. **Compare with the latest** sets an earlier review against the one on the tab, by place (findings at the same lines, as in [Compare](#compare-the-agents-reviews)): the places both found, those only the earlier one did, those only the latest did. A finding **Review new changes** carried into the latest is in both, wherever it is now. That's the way to see what a change of profile, prompt or code did to the findings. **Remove** deletes a kept review for good, after asking; what was posted on the PR stays, and when it was the one on the tab, the tab shows the next newest.

## Compare the agents' reviews

When two or more agents have reviewed the PR, the panel has a **Compare** tab. It lists their findings by place, leaving out the ones dismissed or fixed: the file and lines, with the findings of every agent that flagged it, each with its comment (your edit, when you made one). A place is findings at the same lines: each starts and ends within three lines of every other one there, so findings a few lines apart one after another stay apart, and a finding about a whole function doesn't take in one about a line inside it. A finding about a whole file is a place of its own. Places more than one agent flagged come first, marked with how many agree: that's usually where to look first. The line at the top counts each agent's open findings, the ones still yours to decide on: not those posted, dismissed, fixed or covered by a posted comment. The switch under it picks the places listed, each choice with its number of places: **All** is every place, **Agreed** only the places more than one agent flagged, **Unique** only the places one agent flagged. Each PR starts on **All**. Click a finding's title to open it in its agent's tab, where you keep, edit or dismiss it; click the place to go there in the diff. Once you've verified the findings, **Verified** at the top shows each issue that still applies once instead ([The same issue, once](#the-same-issue-once)).

The download icon at the top of the tab saves every agent's findings as one Markdown file, the combined report ([Export](#export) says what's in it). It follows the switch: on **Agreed** or **Unique** it has only those places, and says so at its top. Once you've verified the findings, each finding the check looked at carries its verdict and the reason, and the file says when the check is out of date. From the **Verified** view, where that switch isn't shown, it always has everything.

To ask the agent about a finding before you decide, see [Asking the agent](ask.md).

## Verify findings

Findings can be wrong, and a push can fix them. **Verify findings…**, on the review's summary card and in the **Compare** tab, has an agent check each open finding against the PR as it is now: whether it **still applies**, was **fixed since**, is **not an issue**, or the agent is **unsure**. It's for before you post: you see which findings hold up, whoever wrote them.

1. Pick the agent under **Verified by**: one of those set up on this machine, each with the model and effort it uses (Settings' for that agent). Your default agent is picked to begin with. It can be another agent than the one that wrote the findings.
2. The dialog says what it checks: the open findings of each agent's latest review, the one its tab shows (not the ones you dismissed or posted, those that are fixed, or those covered by a posted comment), and what it may cost. With Claude, a check has a cap that goes by how many findings it checks: $2 for up to 8, 25 cents more for each one past that, $10 at most. Each batch also stops at your own cap in Settings when that's lower (the dialog names both then); what it hasn't checked by then shows as **Not verified**. Copilot and OpenCode have no such cap: the findings go a few at a time, each batch costs about what a short review does, and finding the repeats is one short call more. They check the 30 most severe findings at most; the dialog says so when there are more, and the rest show as **Not verified**.
3. **Verify**. While it runs, the summary card and **Compare** show how far it is, and whose findings it counts ("6 of 8 done (Claude's review 4 of 4, Copilot's 2 of 4)": the check covers every agent's latest review, so the line on Copilot's card counts Claude's findings too), and **Stop** stops it. It goes through the findings a few at a time, keeping each batch's verdicts as they come. A review of the PR starting meanwhile (yours, an automatic one, or one a coding agent asked for) stops it, saying why: the findings it checks are about to change.

A check that ends while its PR isn't on screen is news in the bell, with how many issues still apply; clicking it opens the checked list.

When a check didn't get to every finding (you stopped it, it reached its cap, the agent left some out, or there are more than Copilot or OpenCode check in one go), its button says **Check the other 5…**, and the dialog starts on **Only the 5 it hasn't checked**: the verdicts it gave are kept, only the rest are sent and paid for, and the repeats are looked for among all of them. It goes on with the agent, model and effort it began with. Pick **All of them again**, or another agent, to check everything anew. It can only go on while the PR is at the commit the check was made at.

Each finding then shows the agent's verdict: a chip such as **Claude: Still applies**, its reason in a sentence, and the line of code that shows it (click it to see that line in the diff). For a finding that still applies, **now at** says where it is at the PR's head: its own lines, followed there, when the changes since its review didn't touch them; otherwise where the agent says, but only next to the line of code it gave. When the agent's place and that line are apart, the finding has no place at head, and says why. When the agent rates a finding differently from its card, it says so: "Claude rates it low". The app checks that line is really there: a verdict whose evidence isn't in the code, or a "fixed since" on lines that haven't changed since the review, shows as **Unsure**, with what didn't check out. A finding the agent left out, or answered in a way that isn't a verdict, shows as **Not verified**, saying so; so does one in a submodule, whose files aren't in the checkout.

The line on the summary card counts every finding once, by the review it belongs to (the check covers every agent's latest review, so the line on Copilot's card names Claude's findings too), and the repeats: "Checked by Claude (Opus 5, high) at 9f8e7d6 · Claude's review: 3 still apply, 1 fixed since, 1 not an issue · Copilot's: 1 still applies, 1 unsure · 1 repeat · 1 already on the PR · $0.41". **Verify again** checks them anew. When the PR moves on, an agent reviews it again, a review it looked at is no longer kept (you removed it, or newer reviews pushed it out), or an agent that hadn't reviewed it then does, that line is greyed and says why (so are the verdicts and repeats it no longer stands behind), the **Verified** view says it's out of date and offers **Verify again**, and the **Verified** filter goes until you do.

Verifying changes nothing in the reviews: the findings stay as they were, and nothing is posted (until you post the verified list yourself: [Post the verified list](#post-the-verified-list)). What the **Verified** views leave out is still in each agent's tab, and listed under **Set aside by the check**; only your Keep, Dismiss and posts change a finding. A check doesn't count as a review: the PR isn't marked reviewed by it. It reads only, in the app's copy of the PR, and never opens anything outside it. It can't start while a review of the PR is running, and only you start one: never on its own, and never one of your coding agents. Each check counts in **Usage and spend** as a verification.

### The same issue, once

Two agents often raise the same issue in their own words, and some of it may be on the PR already. After the verdicts, the agent that checked looks at the findings that still apply and says which make the same point: the same cause and the same fix, never just the same lines (two findings on one line about different things stay apart). It also says when one makes the same point as a comment on the PR, a finding you posted, or one you dismissed. It reads nothing more for this: it judges what the findings say.

- A finding that repeats another says **Same issue as Copilot's "…"**; click it to see that one. The one that stands for the issue says **Also raised by Copilot**. It's the one you kept, else one whose place at the PR's head was confirmed, else the one the agent rates higher. Keep wins: dismiss a repeat of the one you kept, and only that repeat is set aside.
- **Already on the PR: Grace's comment** says the point has been made already; click it to see that thread. **…which you dismissed** names the finding you dismissed that makes the same point.
- **Repeats not checked** says that look didn't happen for that finding, with why on hover (it failed, a Claude check reached its cap first, or the check is from a version of the app that didn't look). Without it, **Verified** counts findings, not issues.
- When what a chip names isn't on screen any more (its agent reviewed again, or the comment was deleted), it's plain words, with why on hover.

In an agent's tab, **Verified** beside the severity filter shows only that review's findings that still apply, each issue once; a line under it says how many of them still apply, and what it hides and why: a repeat of an issue shown in another agent's tab (it says whose), one set aside by the check, one posted, dismissed or fixed before it. A finding open again since the check (you deleted its post, or restored it) wasn't checked, so it shows, and the line says so. In **Compare**, **Verified** (beside **By place**) is the list of those issues; with only one agent's review there's nothing to compare, so the tab itself is called **Verified** and is that list. **Show the 6 issues to decide on and post**, under the check's line on the summary card, opens it. It has one row per issue that still applies, most severe first by the checking agent's rating: the title and comment of the finding that stands for it, where it is now, the agents that raised it, and the reason with its line of code. From a row:

- **Keep** keeps that finding in its own agent's review, as Keep in its tab does; **Dismiss** dismisses it there, and **Edit** opens its comment there to change it. The keys for findings work here too, on the row in focus: <kbd>J</kbd> and <kbd>K</kbd> go through the rows, with each one's lines in the diff, <kbd>A</kbd> keeps it and goes on to the next one you haven't decided on, <kbd>D</kbd> dismisses it, <kbd>E</kbd> edits its comment.
- **Not the same issue** on one of the other findings makes it an issue of its own. The row says what you split, with **Undo**. Your splits carry over to the next check while both findings are still there.

Below, folded, **Set aside by the check** lists every other finding, by why: **Fixed since**, **Not an issue**, **Unsure**, **Not verified**, **Already on the PR** and **Dismissed by you**, each with its reason. **Show in the list** brings one the agent set aside back as an issue (and **Set aside again** takes it back); **Not the same issue** brings back one it found already on the PR (or the same as one you dismissed); one dismissed or marked fixed since the check (by you, a fix session or one of your coding agents) has **Restore** or **Not fixed**, which take that back in its review and bring it back into the list. A finding open again since the check is named above the list: it wasn't checked, and **Verify again** checks it. With many issues, a filter box narrows the list by title, comment, agent or file.

### Post the verified list

Under the rows, **Review & post 2 comments at 9f8e7d6…** posts the issues you kept (with **Keep** on their row), one comment each, on the PR as it was checked. It opens the post dialog, which shows exactly what goes:

- each issue once, by file and line, with how much it matters, the agents that raised it, and the comment of the finding that stands for it (your edit, when you made one);
- where it goes: the lines where the check found it at the PR's head, which may not be the lines its review named, with the first lines of code there, so a place that's off shows before you post. One whose place at head wasn't confirmed goes on the PR as a general comment naming its file; on GitHub, one on lines its diff doesn't show goes on the PR starting with its place;
- the other findings that make its point: they aren't posted, they're marked **Covered by the posted comment** in their own agent's tab;
- **Post fixes as suggested changes**, when one of them can be: only a fix whose lines at head are exactly the lines it was written for goes as one, the others as code in the comment. Only those say which lines they would replace; the others say **Suggested change:**;
- your own draft comments, a summary and your vote, as in an agent's tab. The summary is one of the reviews' that isn't on the PR yet, yours to change (with several, pick whose). Each review's suggested verdict is beside the vote, and no vote is picked for you. The summary and the vote go last, once every comment is on the PR: when one fails they wait, and the dialog says so.

Every comment of one post goes on the same commit, the one the check was made at (on GitHub, as one review). Nothing is posted until you press **Post**, and the app checks again first: when the PR has moved on since the check, an agent has reviewed it again (or reviewed it for the first time), a review or a check of it is running, or something of an issue is on the PR already, nothing is posted and the dialog says why. The same when a comment would go out otherwise than the dialog shows it, because you changed it in another window meanwhile: the dialog then shows it as it is now, to post again. **Verify again**, then post (once a running review is done, the dialog looks again by itself). An issue already posted is never posted twice: after a post that partly failed, the dialog lists only what's left, and what failed comes back unticked, saying why. When Azure DevOps or GitHub couldn't confirm a comment (no answer in time, or the connection dropped), it may be on the PR already: check the PR before you tick it again. Posted again, a comment of yours that's on the PR with the same words at the same place is recognised and marked posted, not posted twice. Closing the app waits a little for a post on its way. One post takes at most 100 comments: with more kept, the first 100 are ticked and the rest wait for a second **Review & post**. The new comments show with the PR's comments as soon as the post is done.

A covered finding is rolled up to its line, as a posted one is, and says which comment covers it, with **Show the comment** and **Undo**. **Undo** makes it one you can post on its own again; nothing changes on the PR. So does **Not the same issue** on it under **Set aside by the check** (**Already on the PR**): it's an issue of its own again, in the list and in its tab, and **Undo** on that split covers it again, by the same comment. Once the check is out of date, **Not the same issue** and its **Undo** are off: verify again first. Deleting the posted comment makes the findings it covered open again too. The tab's footer counts covered findings on their own ("2 kept · 1 posted · 1 covered · 3 undecided"), and the count on the tab leaves them out, as it does posted ones. Fix mode, your coding agents and the Markdown export treat a covered finding the same way: it isn't one to fix on its own, the posted one is. With no issue kept, the button is **Post, vote or summary…**, for the rest of what the dialog takes.

## Post

**Review & post** shows exactly what will go on the PR:

- your own comments waiting in your [drafts](comments.md#drafts);
- every comment you kept, at its file and line;
- the findings you haven't kept or dismissed, under **Not decided yet**: never ticked for you, and only the ones you tick are posted (folded away while there are kept ones);
- an optional overall comment, written from the review's summary;
- an optional vote, with what the review suggests beside it (and the commit it was about, when the PR has new ones since). Nothing is picked for you.

![The confirmation before posting: each comment, a summary and a vote](images/post-dialog.png)

Nothing is posted until you click **Post**, and what goes is what the dialog shows: a finding you change in another window meanwhile stops the post, nothing posted, so you can look again. Comments you've posted are marked as posted, so they're never posted twice; one the app couldn't confirm (the connection dropped, say) that's on the PR with the same words at the same place is recognised when you post again. A posted finding's **Delete** (or deleting its comment in the Comments panel) removes the comment from the PR and puts the finding back as kept, with your edits, so you can post it again.

### Suggested changes

When a kept finding has a fix for the lines it's on, **Post fixes as suggested changes** posts that fix as a suggestion: the author applies it on Azure DevOps or GitHub with one click, instead of copying code from your comment. The app indents the fix as the file is indented there. It's on for GitHub to begin with; on Azure DevOps, turn it on once you've tried **Apply** on a PR of your own. The app remembers your choice for each. When the PR has had new commits since the review, its lines may have moved, so fixes go as code in the comment instead (if the commits arrive while the dialog is open, **Post** stops and asks you to look again). After **Review new changes** moves a finding to more or fewer lines, or to another file, its fix follows **Suggested change:** instead of naming the lines it replaces, as those aren't the lines it was written for.

On GitHub, the comments go on the PR as one GitHub review. A comment on a line GitHub won't take goes on the PR with its location written in.

## After a push

When the author pushes after your review, the summary says so: **Review new changes** reviews only what changed. Your decisions carry over, also after a rebase, and findings that are fixed are marked resolved. **Full re-review** reads the whole PR again with fresh eyes; a finding it makes again stays as you decided. See [Re-review after a push](how-to/re-review-after-a-push.md).

A review always reads the newest commits of the PR's branch, even ones pushed seconds ago.

## Review a branch before its PR

Have your own work reviewed before anyone else sees it: <kbd>Ctrl</kbd>+<kbd>K</kbd> → "Review a branch before its PR…".

1. Pick the **repository**, and **Link checkout…**: the folder of your clone. You do this once for each repository, and fix mode uses the same link. The app checks that the folder is a clone of that repository.
2. The branch your checkout is on is the one reviewed, against **Into**: the repository's default branch, unless you type another.
3. Pick the **agent** (among those set up on this machine). The model, effort and focus areas are those in Settings. You can say what to look at in particular.
4. **Review the branch**. **Stop** stops it.

The review reads what your branch adds since it left the target: its commits, including ones you haven't pushed yet. Changes you haven't committed aren't part of it, and the review says how many files have them. The agent works in the app's own copy, so your checkout isn't changed. Nothing is posted: the findings are for you, to fix before you open the PR. **Export…** saves them as a Markdown file.

Your own [coding agent](coding-agents.md) can ask for this review too, once you've linked the checkout and allowed it to start reviews, and get the findings to fix. The review's log says which agent asked, and the bell says when it starts and when it's ready: its note opens this dialog on that repository.

The latest review of each repository is kept on this computer, and shows when you open it again. Branch reviews, and PR descriptions an agent writes for you, count in **Usage and spend** and towards your monthly budget.

## Several reviews at once

The pulse icon in the title bar (before the bell) shows how many reviews are running. It opens the **reviews panel**: each review running now, with what it's doing and for how long, and a **Stop**, and the ones that finished, with their findings or why they failed. Click one to open its PR on that review.

A review you started that finishes (or fails) while its PR isn't on screen is announced in the bell, and as a Windows notification.

## What it cost

Each review shows what it cost: dollars for Claude and OpenCode, AI Credits for Copilot. Hover over it to see the tokens: sent, read from the cache, written to it, and the output. Failed and stopped reviews show what they used too.

### Usage and spend

**Usage and spend** is a section of Settings (the gear in the title bar, then **Usage and spend** in its side nav; or <kbd>Ctrl</kbd>+<kbd>K</kbd> → "Usage and spend"; or the link under **Monthly AI budget**), with two tabs. **Limits** shows how much of each allowance is used, where its maker says. **Spend** adds up the spend: today, the last 7 days, this month, or everything kept on this computer. It shows what was spent, how many reviews (and how many of them automatic), questions, verifications ([Verify findings](#verify-findings)) and [fix sessions](fix-mode.md), by agent and by repository: dollars, and Copilot's AI Credits in a column of their own. What a review or a question cost still counts after the review is removed or cleaned up, or its questions are cleared with **New session**. It also shows the follow-up questions by how long after the session's last call they came: within 5 minutes, a question re-reads the session cheaply from the provider's cache; later, it pays to read all of it again. A fix session counts once, however long you keep it open, and what it costs is added as it goes, on the day it's spent.

**Reviews by model and effort** says whether a dearer model, or a higher effort, is worth it: for each model at each effort, how many reviews finished in the period, what one costs on average, how many findings it makes, and how many of those you posted or kept (marked fixed counts too). A review of new changes counts only what it was the first to find, and a review that was stopped or failed is counted apart, in no average. **The dearest reviews** lists the five that cost most, with what each found; click one to open its pull request. Copilot's reviews are in AI Credits, listed apart from those in dollars.

Some of it can't be known, and the page says where: a review that an older version of the app removed or cleaned up has no model, and what it found is gone with it. Now, what became of a review's findings is noted when the review is removed or cleaned up, so it goes on counting. For a review of a branch before its PR, only the cost is known.

Set a **Monthly AI budget** in Settings → **General**, under **Refresh and budget**, to be told, in the bell, when the month's spend passes it. Copilot's AI Credits aren't dollars, so they don't count towards it.

**Limits**, at the top, shows how much of each allowance is used, where its maker says:

- **Claude**, with an API key, has no plan limits: you pay as you go, and what it spent is below.
- **Copilot**: this month's AI Credits, or premium requests.
- **GitHub**: this hour's budget, for each of its two APIs. It's your account's, so other tools signed in to GitHub as you count too.
- **Azure DevOps**: the last 5 minutes. It says how much is used only once you're close to its limit, so most of the time the bar reads 0%; when it asks the app to wait, 100% until then.

A provider you set up but aren't showing in the list (the other one is selected, not both) is listed too, with a note saying so; its figures appear as the app uses it.

Reading Copilot's starts it for a moment, without a prompt: it costs nothing. It's read when Usage and spend opens and shortly after the app used Copilot, never while the app sits idle in the tray. OpenCode's providers don't report limits. The bell warns when one passes your level: see [Notifications](notifications.md).

## Export

The download icon on the summary (or <kbd>Ctrl</kbd>+<kbd>K</kbd> → "Export this review to Markdown…") saves the review as a Markdown file: the PR, the agent, its verdict, summary and reading order, every finding with its comment and your questions about it (one covered by another finding's posted comment says so), and the dismissed ones at the end. Under a finding's title, one line says where it is, its category and whether it's posted, kept, undecided or covered; the quote right below that line is its comment, as posted or as it would be. A type written with angle brackets, like `List<T>`, is saved as `List\<T>`, so a Markdown viewer shows it whole instead of dropping the `<T>`. The save dialog names the file `pr-review-`, the PR's number, then the first 8 characters of the commit the review read: `pr-review-4812-9f8e7d6a.md` for a review of PR !4812 at commit `9f8e7d6a`. Two agents' reviews of the same commit get the same name: change it in the dialog to keep both.

With two or more agents' reviews of the PR, the download icon at the top of the **Compare** tab (or <kbd>Ctrl</kbd>+<kbd>K</kbd> → "Export the combined report to Markdown…") saves them all as one file, the combined report, named `pr-review-combined-4812.md`. It has:

- the PR, and the reviews side by side at the top: each agent's model, the commit it read and when, how long it took and what it cost, its suggested verdict and how many findings it has. When the agents read different commits, it says which;
- each agent's summary, with your prompt and the files you gave it;
- the places more than one agent flagged first, then those one agent flagged, as **Compare** lists them. A place with one finding is headed by that finding's severity and title, and the line under it says which agent flagged it and where. A place with several findings is headed by its file, lines and agents, and each finding has a heading under it. Each finding has its comment, the agent's reasoning and your questions about it, as in a single review's file;
- the dismissed findings and the resolved or fixed ones at the end, a line each.

It takes the places the **All**, **Agreed**, **Unique** switch in **Compare** shows ([Compare the agents' reviews](#compare-the-agents-reviews)), and after **Verify findings** it has what the check said ([Verify findings](#verify-findings)): the check's summary line at the top, with why it's out of date when it is, and under each finding it looked at the verdict, the reason and the line of code that shows it. When the app can't reach the PR as it saves the file, the file says it couldn't tell whether the PR has moved on since the check. On **Agreed** or **Unique**, the lists at the end are left out with the other places. The command in <kbd>Ctrl</kbd>+<kbd>K</kbd> follows the switch too, and says so beside its name ("agreed places only"). A review's reading order and your questions about the whole PR are only in that review's own file.
