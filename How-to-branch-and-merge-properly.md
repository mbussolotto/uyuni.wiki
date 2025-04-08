## Branching

- As far as possible/reasonable, keep one branch per topic
- Try to make an extra effort to keep one commit per (unrelated) change
- Try to make an extra effort to use a good commit message
- Please rebase at least once when you are close to merge time
- Consider [[squashing|How-to-automatically-squash-Git-commits]] your commits:
  - Following a myriad commits with slight changes, especially when commit 3 partially modifies commit 1, is hard
  - Combine all related commits that implement sensible and easy-to-understand changes in one commit
  - But do not squash all your changes together! Only when it makes sense

In doubt? Just ask.

## Merging

### tl;dr

Pull target branch, rebase PR branch, push, click **"Create a merge commit"**

### Reasoning

- Because we enforce commit signatures, the other merge options are disabled ("Squash and Merge", "Rebase and Merge") as they break the signatures because commits added by GitHub are added.
- This means we want:
   - the topic branch to be rebased to the latest branch we are merging into (`master`, `4.0`, etc.) in order to simplify history and help `git bisect` to work better
   - the merge to happen in "non-fast-forward" mode, that is retaining the merge commit. Difference is explained below:


![difference between fast-forward and non-fast-forward modes](images/merge-without-ff.png)

Note that using the "non-fast-forward" mode:
 - creates a visual grouping of commits that were created together
 - allows one-commit revert by reverting the merge commit

### Good Guy Example

![screenshot of good merges in gitk](images/merges-good.png)

## Bad Guy Example
![screenshot of good merges in gitk](images/merges-bad.png)
