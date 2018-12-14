# Commit Philosophy

## Never on the master branch

* The master branch (no matter what name it is) should _always_ be in a working state (for whatever definition "working" means)
* A release branch should be started from your master branch, and should not be merged into your master branch until the release branch in a working state
* A set of feature branches should be incorporated into a release (also known as integration) branch using a pull request against the release branch.
* When a release branch is merged into the master branch, the master branch should be a direct predecessor of the release branch.
* Bugs found on a feature branch during integration (release branch) should be made on a feature branch.
* Interactions between features causing integration issues may require a redesign of one or more features.
    - This may include refactoring (*another topic needed here*)
* Changes dealing with a release (Version strings, release notes (*more topics needed*)) should be done after integration is complete.

## Collect commits into feature branches

* A feature branch is used to collect a set of changes implementing a 
## Small and Self-contained

A change should be as small as possible.  A change should be as large as necessary.

* If you change a variable name, all uses of the old variable name should also be changed and included in the commit.
* If you change the name of a method, all uses of the old method name should also be changed and included in the commit.

## Always valid

Ideally, you should always be able to compile the code that is checked in.  It may not work as expected - that is a bug.

* If someone else needs to pick up your work, they should have a starting point that is able to at least compile.

