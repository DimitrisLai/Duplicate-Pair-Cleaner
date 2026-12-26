## Duplicate Pair Cleaner 3.5.1

Update before your next cleanup. This maintenance release keeps the existing matching rules and Windows interface.

### What changed

An interruption just after a move could leave the only copy of a file in a backup folder that rollback then deleted. The cleaner now records each intended move before changing the filesystem. It reverses the moves in order from last to first, checks file identity and refuses to replace a newly occupied original path.

On failure, rollback removes only empty directories and its own manifest. If recovery is incomplete, the error shows where to look. Keep that folder and inspect both `duplicates/` and `temporary/` before trying again. A manifest may be missing after an interruption.

### Verification

Regression tests cover interruption immediately after each of five moves, a newly occupied original path, and unexpected data left in staging. Keep a separate backup of important files. Forced shutdown or power loss can still require manual recovery.

Download the Windows Portable ZIP and extract the entire folder. Keep the executable beside its runtime directory. The release includes the source ZIP, PDF manual and SHA-256 checksums.
