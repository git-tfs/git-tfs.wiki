Here are some things I'd like to do with git-tfs:

* Figure out what 1.0 means and get there.
* Use a newer build of henon/gitsharp to fix [[the out of memory problem|https://github.com/spraints/git-tfs/issues/22]].
* Try using [[nulltoken/libgit2sharp|https://github.com/nulltoken/libgit2sharp]] for git stuff
* Clean up the object model.
* Translate TFS branches into git branches.
* Faster import (clone and/or quick-clone)
  * git-fast-import?
  * TFS get specific version, then add?
* A more robust `git tfs pull` that checks for dirty workspace before merging, and generally works more like a normal `git pull` for non-happy-path situations.