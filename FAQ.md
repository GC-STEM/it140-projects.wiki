# Frequently Asked Questions

## Do I create a new `it140-projects` repository in Modules Six or Seven?

No. You use **one personal `it140-projects` repository across Modules Five, Six, and Seven**.

If the repository already exists in your GitHub account, open your existing local clone or clone that existing personal repository onto the device you are using. Do not create another project repository.

## Should I Fork the public course repository or click Use this template?

No. Do **not** use either GitHub UI option.

Follow the current root README. Its setup commands create the private personal repository and local clone in the form expected by the course workflow.

## Which copy of the project should I edit?

Edit the **local clone of your personal repository**, normally:

`~/Repos/it140-projects`

The public `GC-STEM/it140-projects` repository provides course starter files and instructions. You do not edit that public copy.

## Where are the exact Git commands?

Use the current root README:

https://github.com/GC-STEM/it140-projects

The wiki explains concepts. The README owns the current executable command blocks because those commands are maintained and tested with the repository.

## Does `git push` submit my assignment?

No.

`git push` uploads committed work to your private personal GitHub repository and starts the applicable GitHub Actions checks. You must still submit the files required by the current D2L Brightspace **Guidelines and Rubric**.

## What does a green Project checkpoint check mean?

It means the automated checks passed for the repository state they inspect.

It does **not** prove that every rubric criterion is satisfied, that your map is winnable, that every game path works, or that the project was submitted.

Continue to test your work against the assignment requirements.

## What should I do if the Project checkpoint check is red?

Open:

**Actions → IT 140 Checks → Project checkpoint check**

Read the summary. If it identifies a problem in a student-editable project file, correct that file and push a new commit. If the problem appears to be in a course-managed workflow, starter file, or instruction, report it through the repository's **Issues** area.

## Can I work on the project from more than one device?

Yes, but using one device is simpler and reduces synchronization problems.

If you switch devices, commit and push before leaving the first device, then pull the current work on the other device before editing. Use the same personal GitHub repository on every device.

If Git reports a synchronization or fast-forward problem, stop making changes and get help rather than trying random Git repair commands.

## VS Code opened in Restricted Mode. What should I do?

Your `~/Repos` folder should normally already be trusted after Module One setup.

Follow the root README's current Workspace Trust instructions. Trust the entire **Repos** folder rather than only `it140-projects` so VS Code can use the course workspace settings and recommended extensions normally.

## I use Windows. Which terminal should I use for README command blocks?

Run command blocks labeled `bash` in **Git Bash**, not PowerShell or Command Prompt.

## A course extension or development tool is missing. Where do I get help?

Use the Module One **Setup Problems and Support** guidance:

https://github.com/GC-STEM/it140-m1-setup-tasks/wiki/Setup-Problems-and-Support

Do not make random system or package-manager repairs unless the course instructions or technical support direct you to do so.

## Where should I ask a question about grading or my individual project?

Contact your instructor through the course-approved D2L Brightspace channel. GitHub Issues and Discussions are for repository-related technical problems and general repository questions, not private grading discussions.
