# Linux Text Processing

## Key Concepts

- Reading and inspecting text files.
- Searching for specific words and patterns.
- Filtering and sorting text.
- Counting lines and repeated entries.
- Redirecting search results into files.
- Combining commands using pipes.

## Commands

| Command | Description |
|---------|-------------|
| cat | Displays file contents |
| cat -n | Displays contents with line numbers |
| head | Displays the first lines of a file |
| tail | Displays the last lines of a file |
| grep | Searches for matching text |
| grep -i | Searches without case sensitivity |
| wc -l | Counts newline characters |
| sort | Sorts lines of text |
| uniq -c | Counts consecutive repeated lines |
| pipe | Passes output from one command to another |

## Examples

### Displaying line numbers

```bash
cat -n multiline.txt
```

### Searching for specific lines

```bash
grep -E 'Line [78]:' multiline.txt
```

### Saving search results

```bash
grep -E 'Line [78]:' multiline.txt > search_results.txt
```

### Counting lines

```bash
wc -l multiline.txt
```

### Counting repeated entries

```bash
sort multiline.txt | uniq -c
```

## What I Learned

I learned how to search, filter, sort and
process text files using Linux commands.

I also learned how pipes connect commands
and how output redirection saves results
into another file.

These skills are useful for analysing
application logs, troubleshooting servers
and automating DevOps tasks.

## Practical Evidence

[Text Processing Lab](../labs/text-processing/)
