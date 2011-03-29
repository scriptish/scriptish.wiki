This page is meant for collaborators and contributors.

## Before you start working on a issue

If there is not an existing issue for the problem that you want to attempt to solve, then please make one. Then create a branch for the issue off of the master by doing the following:

```
$ git checkout -b issue-1 master
```

The above would create a branch called `issue-1` from the `master` branch, see [git-checkout](http://www.kernel.org/pub/software/scm/git/docs/git-checkout.html) and [git-branch](http://www.kernel.org/pub/software/scm/git/docs/git-branch.html) for more information on creating branches.


**Note (for collaborators):** If the change you are considering is very small, and very obvious, then don't bother creating an issue, just make the fix and prepend the commit message with `bug fix:`, `minor fix:`, or something similar.


## Pulling a branch (for collaborators)

