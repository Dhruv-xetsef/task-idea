# Security Policy

## Reporting a vulnerability

- Preferred: use GitHub's private vulnerability reporting for this repository
  (Security tab -> "Report a vulnerability").
- Otherwise, open a regular issue that says only that you have a security
  report and asks for a private channel. Do not include private task data
  in a public issue; reproduce with dummy tasks.

## Scope

In scope: the tq CLI, the time-log hook, and the Omarchy plugin in
snowfox-rubait/task-idea — especially anything that could execute commands
from task text or corrupt the Taskwarrior database. Out of scope:
vulnerabilities in Taskwarrior itself (report those upstream too).
