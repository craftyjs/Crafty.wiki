If you're interested in contributing to Crafty, here is an outline of the workflow you should use:

* Fork Crafty on github.
* Clone the forked repo locally
* From develop, create and checkout a new branch to work upon.
* Make your changes in that branch
* Push the changes to your github repo
* Submit a pull request from your repo back to the original repository
* Once it is accepted, pull those changes back into the develop branch

Some tips

* Each new feature should go in its own new branch, not on the develop branch.  That lets you work on multiple features at once!
* A pull request on github is keyed to the branch, not a specific commit.  So any further changes you make to the branch will show up on the pull request.
* If you make a mistake in a commit, then `git commit --amend` is your friend.
* Unless someone else is working with you on the branch, it's ok to rebase even after you've submitted a pull request.