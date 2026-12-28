# Linux File Permissions and Bash Scripting

## Key Concepts

- Understanding file ownership.
- Understanding user, group and other permissions.
- Read, write and execute permissions.
- Symbolic and octal permission representation.
- Creating and executing Bash scripts.
- Troubleshooting script errors.

## Permission Values

| Permission | Symbol | Octal Value |
|------------|--------|-------------|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |
| No permission | - | 0 |

## Common Permissions

| Octal | Symbolic | Description |
|-------|----------|-------------|
| 644 | rw-r--r-- | Owner reads and writes |
| 755 | rwxr-xr-x | Owner has full access |
| 700 | rwx------ | Owner only has access |
| 600 | rw------- | Owner reads and writes only |
| 777 | rwxrwxrwx | Everyone has full access |

## Commands

| Command | Description |
|---------|-------------|
| ls -l | Displays file permissions |
| chmod | Changes file permissions |
| chmod u+x | Adds owner execute permission |
| chmod +x | Adds execute permission |
| chmod 644 | Sets permissions using octal values |
| bash -n | Checks Bash script syntax |
| ./script.sh | Executes a script in the current directory |

## Practical Examples

Run these examples from the permissions lab directory.

### Adding execute permission

```bash
chmod u+x example.txt
```

### Creating a Bash script

```bash
#!/bin/bash

# Give the file owner execute permission
chmod u+x example.txt

echo "Permissions changed for example.txt"
```

### Checking script syntax

```bash
bash -n set_permissions.sh
```

### Executing the script

```bash
chmod +x set_permissions.sh
./set_permissions.sh
```

### Verifying permissions

```bash
ls -l example.txt
```

## Troubleshooting

During my practical exercise, I encountered
"command not found" errors because descriptive
text had been included inside my Bash script.

I resolved the issue by removing the invalid
text and placing the shebang on the first line.

I checked the script syntax and successfully
executed the corrected script.

## What I Learned

I learned how Linux controls access to files
through ownership and permissions.

I also learned how to create, validate,
execute and troubleshoot Bash scripts.

These skills are important for server security,
automation and DevOps engineering.

The principle of least privilege should always
be followed when assigning permissions.

## Practical Evidence

[Linux Permissions Lab](../labs/permissions/)

[Bash Script](../labs/permissions/set_permissions.sh)
