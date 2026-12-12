# Git history cleanup

On December 12, 2026, the `renewal_hacker` branch was cleaned so it could be pushed to GitHub without oversized historical video blobs.

## What changed

Two video blobs in the unpublished history exceeded GitHub's 100 MiB per-file limit: approximately 203 MiB and 124 MiB. The smaller video files at the current project state were retained.

The history cleanup used `git-filter-repo` with `--strip-blobs-bigger-than 100M`. That rewrote the branch's ancestry, so the final project snapshot was then placed in a new commit on top of the existing GitHub branch tip. This preserved the already-published history and avoided a force push, but condensed the unpublished changes into one commit.

The cleaned state was pushed as commit `83b7a4d` (`Add current video files`). No blob larger than 100 MiB remained in the branch history. GitHub accepted the push and noted that two videos exceed its recommended 50 MiB size; both are below its 100 MiB limit.

## Follow-up 99 MiB cleanup

A later repository-wide audit found the original large blobs still reachable from the local `renewable_hacker_sarah` branch's history and reflogs. That branch was rewritten with a stricter 99 MiB cutoff, the affected reflog entries were expired, and unreachable objects were pruned. The videos in the current worktree were not changed.

The final audit checked both objects reachable from every ref and all objects stored in Git's object database; none exceeded 99 MiB. The GitHub remote branch was not rewritten by this follow-up.

## Commands used

These are the key commands from the cleanup. The commit IDs are specific to the first operation and should not be reused:

```sh
git filter-repo --force --strip-blobs-bigger-than 100M --refs refs/heads/renewal_hacker
git commit-tree HEAD^{tree} -p origin/renewal_hacker \
  -m "Add current video files" \
  -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>"
git update-ref refs/heads/renewal_hacker \
  83b7a4de440fc5aa58963cacdf35521cba3417aa \
  4b892d004a1fe09eb409b9a9f50548fe317d4e40
git push origin renewal_hacker
```

The follow-up cleanup and verification used:

```sh
git filter-repo --force --strip-blobs-bigger-than 99M --refs refs/heads/renewable_hacker_sarah
git reflog expire --expire=never --expire-unreachable=now \
  refs/heads/renewable_hacker_sarah refs/heads/renewal_hacker HEAD
git gc --prune=now
```

To audit all stored objects against the 99 MiB limit:

```sh
git cat-file --batch-all-objects --batch-check='%(objecttype) %(objectname) %(objectsize)' |
  awk '$3 > 99*1024*1024 {print; found=1} END {exit found}'
```

## Notes for future cleanups

- Check the working tree and make a backup before rewriting history.
- `git-filter-repo` changes commit IDs; inspect the resulting branch ancestry and tree before pushing.
- Removing large blobs does not reduce the size of the current files unless those files are also changed.
- For files that need to remain over GitHub's 100 MiB limit, use Git LFS instead of ordinary Git blobs.
