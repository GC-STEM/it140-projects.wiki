# Git and GitHub Workflow

The IT 140 project uses Git and GitHub to help you keep your work organized and backed up across Modules Five through Seven. Follow the repository [README](https://github.com/GC-STEM/it140-projects) for the current commands.

## The Three Related Copies

Your project normally has three related copies:

1. **Public course repository** — `GC-STEM/it140-projects`. This provides the current starter files, instructions, and course-managed support files.
2. **Your private personal repository** — `it140-projects` in your GitHub account. This stores work you commit and push.
3. **Your local clone** — normally `~/Repos/it140-projects`. This is the copy you open in VS Code and edit.

The root README creates your personal repository from the course template and then creates its local clone.

> **Do not Fork the course repository and do not click Use this template.** Those GitHub UI options bypass the course setup workflow. Use the commands in the root README instead.

## Create the Project Repository Only Once

Create your personal `it140-projects` repository when the course instructions first direct you to do so.

Then keep using that same repository for:

- Project One in Module Five
- The milestone in Module Six
- Project Two in Module Seven

If your personal repository already exists, open or clone that existing personal repository. Do not create another project repository for a later module.

## Save Work to GitHub

Saving a file in VS Code changes your local clone. Git then lets you save a history of those changes and send them to your private personal repository.

The usual ideas are:

- `git status` — review local changes
- `git add` — select student-editable files to save in the next commit
- `git commit` — save a snapshot in the local Git history
- `git push` — upload committed work to your personal GitHub repository

Use the exact commands in the current root README. The README command blocks are tested with the repository and may change as the course workflow improves.

## If You Work on More Than One Device

Using one device for the project is the simplest and safest approach.

If you must switch devices:

1. Finish the current work on the first device.
2. Commit and push before leaving that device.
3. On the other device, use the same personal GitHub repository.
4. Pull the current GitHub work before editing.
5. Confirm the repository is synchronized before making new changes.

If Git reports that a pull or push cannot be completed cleanly or that histories cannot be fast-forwarded, **stop making changes on both devices and get help**. Do not try random merge, reset, or force-push commands.

The root README contains the current tested multi-device commands.

## Automated Project Checks

Each push to your personal repository runs **IT 140 Checks** on GitHub. The student-facing **Project checkpoint check** understands that this repository develops across three course checkpoints:

- **Module Five:** after Project One graded work begins, all four Project One design files are expected to be completed.
- **Module Six:** after the milestone source changes, Project One must remain complete and the milestone prototype is expected to be completed.
- **Module Seven:** earlier project work remains required and the final game source is evaluated for the final checkpoint.

To review feedback:

1. Open your personal `it140-projects` repository on GitHub.
2. Select **Actions**.
3. Open the most recent **IT 140 Checks** workflow run.
4. Open **Project checkpoint check** and review the summary.

A green check means the automated checks passed for the repository state they inspect. It does **not** prove that every rubric requirement is satisfied, that the game is winnable, or that every possible path through the game is correct.

GitHub Actions does not submit or grade your work.

## GitHub Is Separate from Brightspace Submission

Committing and pushing protects your project history and lets GitHub run automated checks.

You must still submit the files required by the current **Guidelines and Rubric** in D2L Brightspace for each graded checkpoint.

## Keep Graded Work Private

Your personal project repository is created as a private repository. Keep graded work private and do not post complete graded solutions in the public course repository, Issues, Discussions, or other public locations.
