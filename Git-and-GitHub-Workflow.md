# Git and GitHub Workflow

The most important Git rule for the projects sequence is simple:

> **Use one personal `it140-projects` repository from Module Five through
> Module Seven.**

## Why One Repository?

Later activities depend on earlier artifacts:

- Project Two needs the Project One map and pseudocode.
- Project Two may reuse/adapt lessons from the Module Six prototype.
- Instructor feedback can affect later work.

Keeping everything in one Git history preserves that progression.

## Save by Checkpoint

### Project One

```bash
git add design/game_storyboard.md design/game_map.drawio
git add design/move.pseudo design/get_item.pseudo
git commit -m "Complete Project One design"
git push
```

### Module Six Milestone

```bash
git add prototype/move_between_rooms.py
git commit -m "Complete Module Six movement milestone"
git push
```

### Project Two

```bash
git add src/text_based_game.py
git commit -m "Complete Project Two text game"
git push
```

You may also commit optional SDW/test-plan notes when you use them.

## Returning in a Later Module

Do not create another repo from the course template.

Open the existing local repository and run:

```bash
cd ~/Repos/it140-projects
git status
```

If you are on another configured computer, clone your **existing personal
repository** instead of creating a new one.

## GitHub Is Not the Submission System

GitHub stores development history and backup copies. Submit graded files in D2L
Brightspace according to each activity's current What to Submit instructions.
