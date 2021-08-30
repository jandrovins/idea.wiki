# Quality protection of `master` branch:
* Require pull request reviews before merging
* Dismiss stale pull request approvals when new commits are pushed
* Administrators included

# Guidelines for adding new features
## Branches
* Each new feature must have its own branch with the pattern `dev_<feature>`. E.g. `dev_implementing_reviews_functionality`.
    *  This is preferred over forking the repository, since one needs not search other repos in order to check the current developments (one would only need to check `dev_` branches).
## Commits
* Commit linearly every functional change.
    * An example of a functional change might be "Added route to `routes/web.php`", even if the controller to which it routes does not exist (the route is functional, but the controller is not). This way, if the controller is ill implemented, we can go back to exactly the point when everything was good.
    * I.e., commit every functional change as soon as you implement it and avoid committing all your work only when you have finished the new feature. 
    * "Linearly" means that if you implemented functional change *A* before functional change *B*, you should commit it in the order in which they were implemented. *B* should not be committed before *A*.
    * This particular rule's purpose is to maintain Git history clean and be prepare to reverse changes when needed.