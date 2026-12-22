# Keyboard

Shortcuts work when you're not typing in a box, and not while a menu, a dialog or Settings is open.

## Everywhere

| Keys | Does |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>K</kbd> | The command palette: jump to a PR or repository, run an action |
| <kbd>Ctrl</kbd>+<kbd>B</kbd> | Collapse or show the PR list |
| <kbd>F5</kbd> | Refresh |

In a PR's own window (popped out), <kbd>Ctrl</kbd>+<kbd>K</kbd> and <kbd>Ctrl</kbd>+<kbd>B</kbd> do nothing, and <kbd>F5</kbd> reads that PR again.

## Menus, pop-ups and dialogs

A menu or pop-up (the provider and project menus in the title bar, the PR list's filters and repositories, a review's options) takes the keyboard as it opens: on the current choice, or its search box.

| Keys | Does |
|---|---|
| <kbd>↑</kbd> / <kbd>↓</kbd> | The previous / next choice (from the search box: into the list) |
| <kbd>Home</kbd> / <kbd>End</kbd> | The first / last choice |
| <kbd>Tab</kbd> | The next control in it: Tab stays in the menu until it closes |
| <kbd>Esc</kbd> | Closes it, back on the button that opened it |

In a dialog, <kbd>Esc</kbd> and <kbd>Ctrl</kbd>+<kbd>Enter</kbd> work after you select some of its text too. <kbd>Tab</kbd> to a button shows its tooltip, as resting the pointer on it does.

## A pull request

| Keys | Does |
|---|---|
| <kbd>R</kbd> | Start a review; once the PR has new commits since its review, review what's new |
| <kbd>Esc</kbd> | Closes what's open. Anything typed and not yet sent or saved (a comment, a reply, a question, an edit, a message) is asked about first; while a review runs, asks whether to stop it (the **Cancel** button stops it at once) |
| <kbd>J</kbd> / <kbd>K</kbd> | Next / previous finding (with the findings list on screen), or issue (in the **Verified** list) |
| <kbd>A</kbd> / <kbd>E</kbd> / <kbd>D</kbd> | Keep / edit / dismiss the highlighted finding; after Keep, the next one you haven't decided on is highlighted, and after a dismiss the next one. <kbd>A</kbd> on a kept one puts it back to undecided |
| <kbd>O</kbd> | Roll the finding up to one line, or open it (<kbd>Shift</kbd>+<kbd>O</kbd>: all of them) |
| <kbd>1</kbd> / <kbd>2</kbd> / <kbd>3</kbd> | Layout: the diff, both side by side, the panel |
| <kbd>F</kbd> | Show or hide the file list |
| <kbd>/</kbd> | Filter the files (<kbd>↑</kbd> / <kbd>↓</kbd> open the previous / next one, <kbd>Esc</kbd> clears) |
| <kbd>W</kbd> | The diff: only the changes, or the whole file |
| <kbd>N</kbd> / <kbd>P</kbd> | The next / previous change in the file |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Find in the file |
| <kbd>F12</kbd> | Go to definition of the name at the cursor |
| <kbd>V</kbd> | Mark the file on screen viewed and open the next one you haven't viewed (again: not viewed) |
| <kbd>C</kbd> | Comment on the selected lines of the diff |
| <kbd>Ctrl</kbd> + scroll | Text size of the review and comments panel |

## Fix mode

| Keys | Does |
|---|---|
| <kbd>Enter</kbd> | Send your message (<kbd>Shift</kbd>+<kbd>Enter</kbd> for a new line) |
| <kbd>End</kbd> | Go to the latest message |
| <kbd>F</kbd> | On Changes: show or hide the list of files |
| <kbd>F5</kbd> | Read the folder's changes again |

## The command palette

<kbd>Ctrl</kbd>+<kbd>K</kbd>, then type. It finds PRs by title or number, repositories, projects, and actions such as:

- Show my PRs, Show PRs that need my review, Show all active PRs
- Run a review on this PR
- Review & post kept comments… (with none kept: Post, vote or write a summary…)
- Verify the findings of this PR…
- Export this review to Markdown…
- Export the combined report to Markdown… (with two or more agents' reviews)
- Switch project…, Switch to GitHub / Azure DevOps
- Review focus areas…
- Your instructions for a repository…
- Review a branch before its PR…
- Saved replies…
- Coding agents…
- Write the description of this PR… (your own PR)
- Answer your reviewers on this PR… (your own PR)
- Larger / smaller text in the review panel
- What's new, Check for updates, Settings
