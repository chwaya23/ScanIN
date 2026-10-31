# Problems and fixes

## `docker` command not found in Ubuntu
**Symptom:** Ubuntu suggested installing Docker with `snap` or `apt`.
**Cause:** Docker Desktop wasn't installed or linked to WSL yet.
**Fix:** installed Docker Desktop on Windows and turned on WSL integration for Ubuntu in Settings > Resources > WSL Integration. I didn't install Docker inside Ubuntu, because that creates a second, conflicting Docker.

## `git clone` failed with "Permission denied (publickey)"
**Symptom:** cloning over SSH was refused.
**Cause:** no SSH key existed. `~/.ssh` only held `known_hosts`, which is just the list of trusted servers.
**Fix:** generated an Ed25519 key with `ssh-keygen`, added the public key to GitHub, and confirmed with `ssh -T git@github.com`.

## Nested repo: `ScanIN/ScanIN`
**Symptom:** `ls -a` showed a second `ScanIN` folder inside the project, plus an extra `.git`.
**Cause:** I ran `git init` in the folder and then cloned into it, so the clone went into a subfolder.
**Fix:** moved the cloned folder up a level and removed the empty outer one. Clone from the parent folder, and never inside an existing repo.

## Working on the Windows drive by accident
**Symptom:** the terminal prompt showed `/mnt/c/Users/...`.
**Cause:** opening WSL from PowerShell starts in the current Windows folder.
**Fix:** work in `~/projects`, and check `pwd` before starting.
