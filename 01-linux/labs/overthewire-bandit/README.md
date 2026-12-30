# OverTheWire Bandit – Linux and Security Lab

## Project Overview

This project documents my hands-on Linux and cybersecurity learning through the OverTheWire Bandit wargame, as part of my DevOps and Cloud Engineering journey.

**Date:** 30 December 2026  
**Environment:** Ubuntu, WSL2, VS Code and SSH  
**Current milestone:** Level 20 reached  
**Status:** In progress

## Learning Objectives

- Develop Linux command-line proficiency.
- Understand file permissions and ownership.
- Learn secure remote server administration.
- Develop networking and troubleshooting skills.
- Understand Linux security fundamentals.
- Build practical DevOps engineering experience.

## Learning Summary

| Level transitions | Technical concepts |
|---|---|
| 0–5 | SSH, file navigation, hidden files and unusual filenames |
| 5–10 | File discovery, ownership, filtering and text processing |
| 10–15 | Base64, ROT13, hexadecimal data, compression and SSH keys |
| 15–20 | SSL/TLS, port scanning, file comparison, shell behaviour and SUID |
| 20–21 | TCP communication, Netcat and background process management — practice in progress |

## Linux Command Reference

| Command | Purpose |
|---|---|
| ssh | Secure remote server access |
| ls | List files and directories |
| cd | Change directory |
| cat | Read file contents |
| find | Locate files and directories |
| grep | Search and filter text |
| sort | Sort text |
| uniq | Identify repeated or unique lines |
| strings | Extract readable text |
| file | Identify file types |
| base64 | Encode and decode data |
| xxd | Work with hexadecimal data |
| tar | Manage file archives |
| gzip | Compress and decompress files |
| openssl | Secure network communication |
| nmap | Network port discovery |
| diff | Compare files |
| nc | TCP and UDP communication |
| ss | Inspect network sockets |
| jobs | Display shell background jobs |
| fg | Bring a background job to the foreground |

## Troubleshooting Experience

### Connection Failure

Encountered a connection failure while practising TCP communication.

Key lessons:

- Verify that the required network service is listening.
- Ensure that the client and listener use matching port numbers.
- Use socket inspection tools to investigate connectivity.
- Check background processes using job management commands.
- Understand that a waiting terminal does not necessarily indicate a failure.

### Linux Permissions

Explored file ownership, executable permissions and the SUID permission mechanism.

This reinforced the importance of least-privilege access and secure system administration.

## Application to DevOps and Cloud Engineering

The skills developed through this lab are relevant to:

- Linux server administration.
- Cloud infrastructure troubleshooting.
- Network connectivity diagnostics.
- Application and service monitoring.
- Identity and access management.
- Infrastructure security.
- Incident investigation and resolution.
- Secure remote administration.

## Security Best Practices

- Never commit passwords or private SSH keys to GitHub.
- Apply the principle of least privilege.
- Use authorised environments for security testing.
- Verify configurations before making changes.
- Document troubleshooting steps and outcomes.

## Progress Tracker

- [x] Levels 0–5
- [x] Levels 6–10
- [x] Levels 11–15
- [x] Levels 16–20
- [ ] Levels 21–25
- [ ] Levels 26–30
- [ ] Remaining levels

## Resources

- OverTheWire Bandit: https://overthewire.org/wargames/bandit/
- Linux manual pages
- Ubuntu documentation

## Author

Iheyinwa Nwadi Oji

MSc Data Science and Artificial Intelligence

DevOps and Cloud Engineering Learning Portfolio

*Continuous learning through practical implementation, experimentation and technical documentation.*