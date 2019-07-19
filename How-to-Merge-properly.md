## tl;dr

 - Multiple commits? Pull target branch, rebase PR branch, push, click **"Create a merge commit"**
 - Single commit, or just want to squash into one? Use **"Squash and Merge"**

In doubt? Use `gitk` to take a look.

## Reasoning
 - if we need to merge a single commit, or commits which can be squashed into one single commit (ie. cases in which history is very limited or irrelevant), we do not want an extra merge commit
 - otherwise, we want:
   - the topic branch to be rebased to the latest branch we are merging into (`master`, `4.0`, etc.) in order to simplify history and help `git bisect` to work better
   - the merge to happen in "non-fast-forward" mode, that is retaining the merge commit. Difference is explained below:


![difference between fast-forward and non-fast-forward modes](images/merge-without-ff.png)

Note that using the "non-fast-forward" mode:
 - creates a visual grouping of commits that were created together
 - allows one-commit revert by reverting the merge commit

## Good Guy Example

![screenshot of good merges in gitk](images/merges-good.png)

## Bad Guy Example
![screenshot of good merges in gitk](images/merges-bad.png)
