# Security Policy

Ayayron runs installation scripts on your machine, some of them with administrator rights (pkexec, osascript or a UAC prompt). The scripts are embedded in the binary; the app keeps a local SQLite history of install runs and has no server. Please report privately anything that could make it run a script or command you didn't choose, run something with elevated rights unexpectedly, or load scripts from outside the binary.

## Supported versions

Only the latest version on the default branch receives fixes.

## Reporting a vulnerability

Please **do not open a public issue** for security problems. Use GitHub's [private vulnerability reporting](https://github.com/muriarty1893/ayayron/security/advisories/new) instead. You can expect a reply within a week.
