# Changelog

What's new. The first part of each section is for everyone; "Technical notes" is for developers.

## Unreleased

- SuperHackerGolf is now called Super Battle Balls. Files, folders and settings use the new name, so anything saved under the old name has to be moved across.
- Save Config now keeps rebound keys, Hold/Released bind modes, aimbot, ESP and FOV circle settings, and trail transparency. If the config file cannot be read, it is no longer overwritten.

### Technical notes
- Synced the shared workflow files from luinbytes/workflow.
- Removed code that nothing reached or read, including the never-working Mouse4 aimbot hold key listed in the README, and the per-second aimbot debug log lines.
