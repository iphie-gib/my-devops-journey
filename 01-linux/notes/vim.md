# Linux Vim Text Editor

## Key Concepts

- Editing text files directly from the terminal.
- Understanding different Vim modes.
- Navigating through text files.
- Inserting, deleting and modifying text.
- Searching for words and patterns.
- Saving and exiting files.

## Vim Modes

| Mode | Purpose |
|------|---------|
| Normal | Navigation and editing commands |
| Insert | Entering and modifying text |
| Visual | Selecting text |
| Command-line | Saving, quitting and searching |

## Commands

| Command | Description |
|---------|-------------|
| vim filename | Opens a file in Vim |
| i | Enters insert mode |
| Esc | Returns to normal mode |
| :w | Saves the file |
| :q | Quits Vim |
| :wq | Saves and quits |
| :q! | Quits without saving |
| dd | Deletes the current line |
| yy | Copies the current line |
| p | Pastes copied text |
| u | Undoes the last change |
| gg | Moves to the beginning of the file |
| G | Moves to the end of the file |
| /word | Searches for a word |
| n | Moves to the next search result |
| :set number | Displays line numbers |

## Practical Examples

From the repository root, open the practice file:

```bash
vim 01-linux/labs/vim/vim-practice
```

### Editing a file

1. Press i to enter insert mode.
2. Enter or modify text.
3. Press Esc to return to normal mode.
4. Type :wq and press Enter to save and exit.

### Searching for text

In normal mode, type:

```vim
/seventh
```

Press Enter to perform the search.

## Troubleshooting

During my Vim practice, I learned the
importance of understanding which mode
I am currently working in.

Pressing Esc before entering commands
helps ensure that commands are not
accidentally inserted into the file.

## What I Learned

I learned how to navigate, edit, save
and exit text files using Vim.

Vim is particularly useful when working
on remote Linux servers where graphical
text editors may not be available.

These skills support server administration,
configuration management and DevOps
troubleshooting.

## Practical Evidence

[Vim Practice Lab](../labs/vim/)

[Practice File](../labs/vim/vim-practice)
