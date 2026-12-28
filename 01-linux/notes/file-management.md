# Linux File Management

## Key Concepts

- Navigating the Linux filesystem.
- Creating and organising files and directories.
- Combining multiple text files.
- Using output redirection.
- Moving files safely between directories.

## Commands

| Command | Description |
|---------|-------------|
| pwd | Displays the current directory |
| ls -la | Lists all files with detailed information |
| cd | Changes directory |
| mkdir -p | Creates directories and parent directories |
| cat | Displays or combines file contents |
| mv -i | Moves files with overwrite confirmation |
| find | Searches for files and directories |
| > | Redirects output into a file |

## Practical Examples

### Combining two files

```bash
cat myfile.txt myfile2.txt > combined.txt
```

### Verifying the combined file

```bash
cat combined.txt
```

### Creating a directory

```bash
mkdir -p 01-linux/labs/file-management
```

### Finding files

```bash
find 01-linux -type f
```

## What I Learned

I learned how to create, navigate, organise and
combine files using Linux commands.

I also learned how output redirection works and
how to verify the results of my commands.

Using mv -i helps prevent accidental overwriting
of existing files.

## Practical Evidence

[File Management Lab](../labs/file-management/)
