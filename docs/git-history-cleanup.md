# Git history cleanup

On December 12, 2026, the `renewal_hacker` branch was cleaned so it could be pushed to GitHub without oversized historical video blobs.

## What changed

Two video blobs in the unpublished history exceeded GitHub's 100 MiB per-file limit: approximately 203 MiB and 124 MiB. The smaller video files at the current project state were retained.

The history cleanup used `git-filter-repo` with `--strip-blobs-bigger-than 100M`. That rewrote the branch's ancestry, so the final project snapshot was then placed in a new commit on top of the existing GitHub branch tip. This preserved the already-published history and avoided a force push, but condensed the unpublished changes into one commit.

The cleaned state was pushed as commit `83b7a4d` (`Add current video files`). No blob larger than 100 MiB remained in the branch history. GitHub accepted the push and noted that two videos exceed its recommended 50 MiB size; both are below its 100 MiB limit.

## Commands used

These are the key commands from the cleanup. The commit IDs are specific to that operation and should not be reused:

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

## Notes for future cleanups

- Check the working tree and make a backup before rewriting history.
- `git-filter-repo` changes commit IDs; inspect the resulting branch ancestry and tree before pushing.
- Removing large blobs does not reduce the size of the current files unless those files are also changed.
- For files that need to remain over GitHub's 100 MiB limit, use Git LFS instead of ordinary Git blobs.
