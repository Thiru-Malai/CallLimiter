---
name: git-integrity
description: Use when creating commits, manipulating Git metadata, pushing branches, or diagnosing rejected pushes; prevents malformed trees, invalid indexes, and false delivery claims.
---

# Git integrity and delivery

Use normal Git commands or a Git-aware library whenever available. Do not hand-write `.git/index`, refs, trees, or commits merely because a shell command is inconvenient. If the Git executable is unavailable, stop and ask the user to run the Git operation unless there is a reviewed, deterministic fallback.

Before committing or pushing:

- Confirm the target branch, parent branch, remote URL, and exact intended file scope.
- Inspect `git status`, `git diff`, and `git diff --cached`; never include generated or unrelated files.
- Validate the commit and index with `git fsck --full`, `git cat-file -p <commit>`, and a fresh `git status`.
- Do not claim a push or PR succeeded until the remote branch or PR is confirmed remotely.

If Git objects must be constructed manually, apply Git’s tree ordering recursively: compare entry names bytewise, treating a directory name as if it has a trailing `/` when one name is a prefix of another. Validate every tree, commit hash, parent, index checksum, and object before changing the branch ref. A remote `treeNotSorted`, `fsck`, or `index-pack` error means the generated objects are invalid; rebuild the commit rather than force-pushing or deleting objects.

When a push fails, preserve the exact remote error and distinguish local object/index errors from authentication, permission, branch-policy, and non-fast-forward failures. Never diagnose a remote rejection as repository corruption without evidence.
