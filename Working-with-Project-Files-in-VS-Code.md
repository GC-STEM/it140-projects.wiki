# Working with Project Files in VS Code

The project repository uses several file types because each module emphasizes a
different part of the SDLC.

## Module Five Files

### Markdown (`.md`)

Use Markdown Preview for the storyboard and repository instructions.

Useful VS Code actions:

- Right-click a Markdown file → **Open Preview** or **Open Preview to the Side**
- Keep instructions visible beside the file you are editing

### Draw.io (`.drawio`)

`design/game_map.drawio` is a graded Project One deliverable.

Open it with the Draw.io integration configured by the Module One setup tasks.
Keep it in `.drawio` format for submission.

### Pseudocode (`.pseudo`)

Edit `move.pseudo` and `get_item.pseudo` as structured design text. Use clear
indentation to make loops and branches understandable.

Do not convert pseudocode into Python syntax merely because Project Two will be
written later.

## Module Six File

`prototype/move_between_rooms.py` is the milestone source file.

Use the terminal to run it repeatedly while developing:

```bash
python3 prototype/move_between_rooms.py
```

## Module Seven File

`src/text_based_game.py` is the final Project Two source file.

Open earlier design artifacts beside it while coding. The repository is
structured so you can refer back to the map and pseudocode without leaving VS
Code.

## Explorer Strategy

Expand only the folder for the current checkpoint when the repository feels
busy:

- M5: `analysis/` + `design/`
- M6: `prototype/` + `tests/`
- M7: `design/` + `prototype/` + `src/` + `tests/` as needed

This keeps the three-module repository manageable without creating separate
repos.
