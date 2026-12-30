# OverTheWire Bandit – Linux and Security Lab

## Project Overview

This project documents my hands-on Linux and cybersecurity learning through the OverTheWire Bandit wargame, as part of my DevOps and Cloud Engineering journey.

Each level presents a practical technical challenge on a remote Linux system, requiring problem-solving, command-line proficiency, security awareness and systematic troubleshooting.

My approach focuses on understanding the underlying concepts, documenting troubleshooting methods and identifying how these skills apply to real-world infrastructure and cloud environments.

- **Date started:** December 2026
- **Last updated:** 30 December 2026
- **Environment:** Ubuntu on WSL2, Visual Studio Code and SSH
- **Current milestone:** Level 20 reached
- **Completed transitions:** Level 0 to Level 20
- **Current challenge:** Level 20 → Level 21
- **Status:** In progress

## Learning Objectives

- Develop Linux command-line proficiency.
- Understand file permissions, ownership and privilege management.
- Learn secure remote server administration.
- Develop networking and systematic troubleshooting skills.
- Understand Linux security fundamentals.
- Strengthen technical problem-solving capabilities.
- Build practical DevOps and Cloud Engineering experience.
- Develop professional technical documentation and version control practices.

## Lab Environment and Tools

| Technology | Purpose |
| --- | --- |
| Ubuntu | Linux operating environment |
| WSL2 | Local Linux development environment on Windows |
| Visual Studio Code | Development and technical documentation |
| SSH | Secure remote server access |
| Bash | Command-line operations and process management |
| Git | Version control and change tracking |
| GitHub | Technical portfolio and documentation |
| OverTheWire | Authorised Linux and security training environment |

## Learning Summary

| Level transitions | Technical concepts |
| --- | --- |
| 0–5 | SSH, file navigation, hidden files and unusual filenames |
| 5–10 | File discovery, ownership, filtering and text processing |
| 10–15 | Base64, ROT13, hexadecimal data, compression and SSH keys |
| 15–20 | SSL/TLS, port scanning, file comparison, shell behaviour and SUID |
| 20–21 | TCP communication, Netcat and background process management — in progress |

## Practical Linux Command Reference

The following commands represent the tools explored during my practical Linux exercises. The examples demonstrate their general usage within authorised learning environments.

| Command | Purpose | Example |
| --- | --- | --- |
| `ssh` | Secure remote server access | `ssh -i key.pem -p 2220 user@host` |
| `pwd` | Display the current working directory | `pwd` |
| `ls` | List files and directories, including hidden files | `ls -la` |
| `cd` | Change directory | `cd /var/log` |
| `cat` | Read file contents | `cat readme` |
| `find` | Locate files by name, owner, size or permissions | `find /tmp -type f -size 33c 2>/dev/null` |
| `grep` | Search and filter text | `grep -r "pattern" .` |
| `sort` | Sort text | `sort file.txt` |
| `uniq` | Identify repeated or unique lines | `sort file.txt \| uniq -u` |
| `strings` | Extract readable text from binary files | `strings data.bin` |
| `file` | Identify file types | `file mystery` |
| `base64` | Encode and decode data | `base64 -d encoded.txt` |
| `tr` | Translate or replace characters | `tr 'a-z' 'A-Z'` |
| `xxd` | Work with hexadecimal data | `xxd -r hexdump.txt` |
| `tar` | Create and extract archives | `tar -xzf archive.tar.gz` |
| `gzip` | Compress and decompress files | `gzip -d file.gz` |
| `openssl` | Investigate encrypted network communication | `openssl s_client -connect host:port` |
| `nmap` | Discover network ports in authorised environments | `nmap -p 31000-32000 localhost` |
| `diff` | Compare files and identify changes | `diff config.old config.new` |
| `nc` | TCP and UDP communication | `nc -l -p 23456` |
| `ss` | Inspect network sockets | `ss -ltn` |
| `jobs` | Display jobs managed by the current shell | `jobs -l` |
| `fg` | Bring a background job to the foreground | `fg %1` |
| `man` | Access Linux command documentation | `man find` |

## Troubleshooting Methodology

Throughout this lab, I have been developing a structured approach to technical troubleshooting:

1. Identify and understand the problem.
2. Examine the error message and expected behaviour.
3. Inspect the relevant files, permissions, processes or network services.
4. Form a hypothesis about the possible cause.
5. Test the hypothesis using appropriate Linux commands.
6. Apply corrective action where necessary.
7. Verify the outcome.
8. Document the findings and lessons learned.

This approach is applicable to infrastructure support, production incident management, cloud operations and DevOps engineering.

## Practical Troubleshooting Experience

### Case Study 1: TCP Connection Failure

#### Problem

While practising TCP communication, the client application failed to connect to the intended listener.

**Error encountered:**

`Could not connect`

#### Diagnostic Approach

- Investigated whether the required TCP listener was active.
- Checked listening sockets using `ss -ltn`.
- Filtered socket information to identify the relevant port.
- Inspected background processes using `jobs -l`.
- Brought the background process into the foreground using `fg %1`.
- Used separate SSH sessions to distinguish client and listener behaviour.
- Ensured that both processes were configured to use the same TCP port.
- Investigated whether an apparently unresponsive terminal was waiting for input rather than experiencing a failure.

#### Outcome

Developed a better understanding of TCP communication, network listeners, Linux job control and client-server interactions. Final completion of the challenge is pending confirmation.

#### Key Lessons

- A running process does not necessarily mean that a network service is ready to accept connections.
- A waiting terminal does not necessarily indicate a failure.
- Client and listener port configurations must match.
- Process state and socket availability should be investigated independently.
- Multiple terminal sessions can be useful when troubleshooting client-server communication.

#### Real-World Relevance

These diagnostic techniques are relevant when investigating application connectivity failures, unavailable services, cloud virtual machines and containerised workloads.

### Case Study 2: Linux Permissions and SUID

#### Objective

Understand how Linux file ownership, executable permissions and special permission mechanisms influence system security.

#### Concepts Explored

- File ownership and group ownership.
- Read, write and execute permissions.
- Executable file identification.
- Standard user privileges.
- SUID (Set User ID) permissions.
- The principle of least privilege.

#### Key Lessons

SUID allows an executable to run with the effective user ID of its owner rather than that of the user executing it, subject to operating system security restrictions.

Although this mechanism has legitimate administrative uses, improperly configured SUID executables can introduce significant security risks.

This exercise reinforced the importance of understanding privilege boundaries, reviewing file permissions and applying appropriate access controls.

#### Real-World Relevance

- Securing Linux servers.
- Reviewing application and service permissions.
- Supporting infrastructure security assessments.
- Understanding privilege-escalation risks.
- Implementing least-privilege access controls.

## Real-World DevOps and Cloud Engineering Applications

| Skill developed | Practical application |
| --- | --- |
| SSH | Secure remote administration of cloud virtual machines |
| Linux file permissions | Securing application files and deployment scripts |
| File ownership | Managing access to system resources |
| grep, sort and uniq | Application log analysis and incident investigation |
| find | Locating configuration files and investigating storage issues |
| Netcat and ss | Diagnosing application connectivity and listening services |
| OpenSSL | Investigating TLS certificates and encrypted connections |
| Archive management | Backup, recovery and application packaging |
| Background processes | Understanding Linux process and job management |
| File comparison | Identifying configuration changes and configuration drift |
| SUID | Understanding privilege management and infrastructure security |
| Git and GitHub | Version control, documentation and change tracking |
| Technical troubleshooting | Infrastructure support and incident resolution |

These exercises provide a foundation for further practical learning in:

- Docker and containerisation.
- Kubernetes and container orchestration.
- CI/CD pipelines.
- Microsoft Azure and AWS cloud infrastructure.
- Infrastructure as Code (IaC).
- Configuration management.
- Infrastructure monitoring and observability.
- DevSecOps and cloud security.
- Infrastructure automation.

## Security Best Practices

The following security principles guide my practical learning and technical documentation:

- Never commit passwords, authentication tokens or private SSH keys to GitHub.
- Exclude sensitive credentials from technical documentation.
- Apply the principle of least privilege.
- Use authorised environments for security testing.
- Understand the security implications of elevated permissions.
- Verify configurations before making changes.
- Review staged files before committing them to version control.
- Document troubleshooting steps, outcomes and lessons learned.
- Maintain a clear separation between learning environments and production systems.

## Version Control and Documentation

This project is maintained using Git and GitHub to support structured technical documentation and continuous learning.

My documentation workflow includes:

1. Completing practical exercises.
2. Recording technical concepts and troubleshooting findings.
3. Updating project documentation.
4. Reviewing changes for accuracy and sensitive information.
5. Creating meaningful Git commits.
6. Synchronising approved changes with GitHub.

This workflow reinforces professional engineering practices, including traceability, documentation, version control and responsible information management.

## Progress Tracker

- [x] Level 0 → Level 5
- [x] Level 5 → Level 10
- [x] Level 10 → Level 15
- [x] Level 15 → Level 20
- [ ] Level 20 → Level 21 — In progress
- [ ] Level 21 → Level 25
- [ ] Level 25 → Level 30
- [ ] Remaining levels

## Key Takeaways

- Linux command-line proficiency is fundamental to DevOps and Cloud Engineering.
- Understanding how a command works is more valuable than memorising its syntax.
- Systematic troubleshooting reduces unnecessary configuration changes.
- Networking, operating systems and security are closely interconnected.
- Security must be considered throughout infrastructure administration.
- Technical documentation is an essential engineering skill.
- Practical experimentation helps translate theoretical knowledge into operational understanding.

## Next Steps

- Complete the remaining OverTheWire Bandit challenges.
- Strengthen Bash scripting and Linux automation skills.
- Continue developing practical server log analysis projects.
- Expand Linux networking and security knowledge.
- Apply Linux fundamentals to Docker and Kubernetes environments.
- Build practical CI/CD and cloud infrastructure projects.
- Continue maintaining a structured GitHub engineering portfolio.

## Resources

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
- [Ubuntu Documentation](https://documentation.ubuntu.com/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)
- [Microsoft WSL Documentation](https://learn.microsoft.com/en-us/windows/wsl/)

## Author

**Iheyinwa Nwadi Oji**

MSc Data Science and Artificial Intelligence

Experienced IT Professional | DevOps and Cloud Engineering Learning Portfolio

Building on my professional background in IT infrastructure, technical support, systems administration and data science to develop modern cloud engineering, infrastructure automation and DevOps capabilities.

*Continuous learning through practical implementation, experimentation, systematic troubleshooting and technical documentation.*