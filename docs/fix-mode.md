# Fix mode

For your own PRs: an agent fixes what the review found, or what a reviewer asked for, in **your own clone** of the repository. You see every change, and you commit and push when you're happy.

**Fix…** is in the header of PRs you created, on each finding of their reviews, and in <kbd>Ctrl</kbd>+<kbd>K</kbd> ("Fix this PR…"). It opens a window of its own. **Help**, in that window, opens this page.

## Set it up

![Fix mode's setup: your folder, the agent, and how commands are approved](images/fix-setup.png)

1. **Link your checkout…**: pick the folder of your clone. You do this once for each repository (the same link is used to [review a branch before its PR](reviews.md#review-a-branch-before-its-pr)).
   The app checks that the folder is a clone of the PR's repository, on the PR's branch, with its latest commit (commits of yours that aren't pushed yet are fine). If files have uncommitted changes, it says so, and **Start fixing** waits until you tick **Start anyway**: the agent's changes would mix with yours. **Start anyway** covers only those changes: anything in red under **Your checkout** has to be sorted out first (see [Troubleshooting](troubleshooting.md#fix-mode)). Beside **Start fixing**, a line says what it's waiting for.
2. Pick the **agent** (Claude, Copilot or OpenCode, among those set up on this machine), its **model** and **effort** for this session. They start as in Settings.
3. Pick how commands are approved:
   - **Ask me**: each command waits for your OK.
   - **Controlled**: the commands on this repository's list run without asking, and anything else waits for your OK. You choose what's on the list (see [Controlled mode's list](#controlled-modes-list)). With nothing on it, Controlled works like Ask me.
   - **Full**: every command runs without asking. The first time you pick it, the window explains what it means and asks you to confirm; **Keep asking** leaves the mode as it was.

   You can switch between the three at any time in the session, in the window's title bar. Switching to Full lets the commands waiting for you run; switching to Controlled, the waiting ones on the list.
4. **Skills**: the [skills](how-to/skills.md#in-fix-mode) from your library that apply to the PR go to the agent too, each as its **Fix sessions** setting says. Click one off, or **None this time**, to leave it out of this session; **Choose…** picks among many one by one.
5. **Start fixing**.

## Tell it what to fix

Write in the box at the bottom, like a chat: "fix the findings", "do what Tom asked in the comments", "the off-by-one in retry.ts". The agent knows the PR (its description, its linked work items, and the required builds that failed, with their first errors), the reviews' findings still to fix, the open comment threads, and your skills: the ones in its instructions, and the ones it can read when it needs one (the transcript says which, and **Read skill …** when it reads one; the title bar counts them).

**From a finding**: **Fix…** on a finding of your own PR's review opens this window with a message about it in the box: what it says, where, and the suggested fix. **Fix the kept findings…**, under the findings, does it for those you kept and those you posted that aren't fixed yet. Nothing is sent until you send it: read it, take out what you don't want fixed, add what you like. With the window open already, the message goes into its box. Leave the line with a finding's title as it is: that's how the app tells the agent which finding you mean, and marks it **Fixed** when the agent says so.

If you've run [Verify findings](reviews.md#verify-findings) and nothing has changed since, the agent is told what the check said of each finding: one that isn't an issue, or was fixed since, isn't fixed blindly.

Sent here from [Answer your reviewers](comments.md#answer-your-reviewers), the threads to fix are your first message, ready in the box: the start screen shows it, and once you start, read it, change it if you like, and send it.

When the agent says it fixed findings, they're marked **Fixed** in their review, and the session says which. You can take a mark back on the finding in the main window. A re-review after you push checks them.

When it says it fixed what a comment thread asks, the session says which thread too. Nothing changes on the PR yet: once you've pushed, **Changes** offers to reply to those threads and resolve them (see [Check the fixes](#check-the-fixes)).

![A fix session: the agent asks to run the tests](images/fix-session.png)

- **Edits** to files in your folder go ahead.
- **Commands** (a build, the tests, a code generator) wait for **Allow** or **Deny**, shown exactly as they'll run. **Always allow** lets that kind of command through for the rest of the session, and the card lists what it would let through, one line each: the program and its subcommand, such as `dotnet test`, or a script such as `npm run build`, "with anything after it"; or "exactly this" command, for a script or an interpreter (`node build.js`, `python script.py`, `pwsh -File fix.ps1`) and for a command with something in front of its program (`FOO=1`, `env`), a program given by its path, or output sent to a file (`> out.txt`). A command of several parts, such as `cd src && rm -rf out`, has a line for each: allowing it would let any later `rm` through, so read them all. The button says "this exact command" only when that's all it allows. In **Controlled** mode, the button **Add to the list** runs the command and puts it on the repository's list, for this session and the next ones. In **Full** mode, commands run without asking. Commands the agent's own tools consider read-only, such as listing files, run without asking, marked "read-only". OpenCode also runs a line it finds no command in (setting a variable, say) without asking: it's marked "ran without asking". Where Git Bash is installed with Git, OpenCode's commands run in it, where that's rarely more than setting a variable.
- **Blocked**, in every mode, Full included:
  - git commands that change anything: committing, pushing, switching branches, `add`, `stash`, `reset` and the like (reading, such as `git diff` or `git log`, is fine);
  - the Azure and GitHub command-line tools (`az`, `gh`);
  - the common download and remote-connection tools (`curl`, `ssh`, …);
  - publishing packages (`npm publish`, say).

  The app recognizes these by the program a command starts. It doesn't stop everything that could do the same: a script, a test or another program can still reach the web, run git, or read and change files outside your folder. Allowing a build or the tests also runs code the agent may just have changed. Commands run as you, with your access, though they don't see your Azure DevOps and GitHub tokens (nor, with Claude, the key it signs in with). That's why they ask first: read each one before you allow it. Put on Controlled mode's list only commands you'd run yourself without reading them each time, and turn on **Full** only for work where you'd let the agent run commands on your computer unattended.

**Somewhere else meanwhile?** When the session waits for you (a command to allow, a question, its turn over) and its window isn't in front, the bell and a Windows notification say so. Click it to go to the window. See [Notifications](notifications.md).

What the session has cost so far is in its title bar, and it counts in [Usage and spend](reviews.md#usage-and-spend) and towards your monthly budget.

Scrolled up? The button at the bottom (or <kbd>End</kbd>) goes back to the latest message.

## Controlled mode's list

Each repository has its own list of commands that Controlled mode runs without asking. You see it on the setup screen when you pick **Controlled**, and at the top of the session while Controlled is on.

- **Add a command**: type it in the box and press **Add**, or press **Add to the list** on a command that waits for you. The list keeps it the way **Always allow** would: `dotnet test` lets through `dotnet test` with anything after it, and for a script or an interpreter, such as `node build.js`, only that exact command.
- **Take one off** with its **×**.
- A command made of several parts, such as `cd src && dotnet test`, runs without asking only when every part is on the list.
- A command with a substitution, such as `$(…)`, can't be listed: what it runs can't be told in advance.

The list is kept in Settings on this computer, and the next session on the repository starts with it. A listed build or test still runs the code it builds or tests, which the agent may just have changed.

## Commit and push

![The Changes tab: what changed, file by file, with Commit and Push](images/fix-changes.png)

The **Changes** tab shows what changed in your folder, file by file, and which changes are staged. Submodules aren't listed: the app leaves them alone. <kbd>F</kbd> hides the list of files, and you can drag its edge to resize it. Point at a file for what you can do with it:

- **Stage** (+) puts the file's change in git's index, as `git add` does. **Commit…** then starts with it ticked.
- **Unstage** takes a staged change out of git's index. The change stays.
- **Discard…** undoes the file's changes, after you confirm: it goes back to its last commit, or, if it's new, it's deleted. When the file also had changes from before the session, the confirmation says those go too.
- **Keep out of git** is for a file git doesn't know that you never want to commit, such as a local settings file. It's listed in the folder's `.git/info/exclude`, on this machine only, and stops showing as a change. The file stays.

A repository inside your folder (a folder with its own `.git`) is listed as one, marked **repository**: it can be kept out of git, but not staged, committed or discarded here (git would record it as a submodule link).

Then:

- **Commit…**: tick the files to commit: only those are committed, so one file on its own is fine. What the agent changed in this session, and what you staged in the window, is ticked at first. **All** and **None**, beside the count, tick or untick every file at once. Files that were already changed before the session started aren't, and say so: tick them if you want them in. One the agent changed too is ticked, and says it also has changes from before the session: yours go into the commit with the agent's. A message is suggested, and you can change it: it names what the agent said it fixed since your last commit (one finding by its title; several counted, each on a line of its own), or, when it named nothing, what you asked for. The dialog shows the branch and commit your folder is on, and commits only on the PR's branch: if the folder was switched to another (in your editor, say), or a rebase or merge is under way, it says so and waits.
- **Push…**: shows the commits and files that will be pushed, and pushes after you confirm, in the window and then in a second, smaller window that lists them again. It never force-pushes. It pushes to the remote whose push goes to the PR's repository. When there's nothing to push yet, the tab says why under the buttons.

Both wait while the agent is working. The agent is refused `git commit` and `git push`: you commit and push, with these buttons. **Commit…** runs your repository's git hooks, without your Azure DevOps and GitHub tokens. A hook runs on the folder as it is now: one that lints or runs the tests runs what the agent changed, and a hook script your repository keeps (in `.husky`, say) may itself have changed. After a session in which the agent changed files, the dialog says so; it lists a hook script that has changes, to look at before you commit. Either way you can tick **Commit without running hooks**. **Push…** runs a pre-push hook, if your repository has one, as you: the confirmation says so.

## Check the fixes

After a push, the comment threads the agent said it fixed before it are listed under the push, each ticked, with "Fixed in" and the pushed commit as the reply. Untick a thread whose fix you didn't push (the list says when your folder still has changes), change the reply or clear it, and **Reply and resolve** them together after one confirmation. A thread someone resolved in the meantime is left as it is.

**Re-review the changes** reviews what changed since the review, and checks whether the findings are fixed. The agent that reviewed the PR does it: the fixing agent if it did, with the session's model and effort; otherwise the agent that did, with its own model and the session's effort. The button's tooltip says which. The re-review shows in the main window, with the open comment threads the push looks to address: tick the ones to resolve, change the reply if you like, and **Resolve** them together after one confirmation.

See [Fix your own PR](how-to/fix-your-own-pr.md) for a walk-through.
