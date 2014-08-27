We use a branching scheme which allows people to choose between bleeding-edge, stable, and release versions of the code. If you are tracking branches we expect a few things:

1. You are diligent about reading UPDATING, DEPENDENCIES and the README to look for developer messages on major things that have changed.
2. You have the ability to reconcile new dependencies without requiring updates to the crits_dependencies repository.
3. You have a general understanding of git and are comfortable reading commit messages.
4. You are running this code in an environment where bugs don't matter and your data can get messed up without issue (or is at least backed up so it can be restored).

##Master

If you'd like to run the most recent code, you can track the Master branch. All code should run through Master with very few exceptions. Master is considered to be the reference point for where the code is going. We do our best to only accept functional code but there might be times where Master has bugs in it.

##Stable

If you don't want to be bleeding edge and want a little more stability, you can run off of the stable_* branches. For each major release, there will be a stable branch. For example, the 3.0 releases all branch from stable_3. Code that is tested in Master, vetted by users and developers, and we generally agree should go into some X.x.x release will make its way into stable_X.

##Release

When we are ready to cut a release, we will branch off of stable_X and create a release_X_x branch. For example, the 3.1.0 release will have a release_3_1 branch. The actual commit within that branch that is designated as the release will be tagged with a version of v3.1.0. If we need to make any minor bug-fixes, tags will be applied to those commits incrementing the version to v3.1.1, v3.1.2, etc. When we are ready to release 3.2, we will branch off of stable_3 and create a release_3_2 branch and the cycle continues.

##Feature branches

If a new feature is being made it is generally required that a branch be made for that feature. Once the feature is fully developed and ready to be merged into the main project it can be submitted as a PR. If the changes introduced by this feature are considered major (introduces new dependencies, fundamentally changes how an existing feature works, alters how an admin or user interacts with the system) the feature branch should come with appropriate updates to DEPENDENCIES, README, and/or UPDATING files (whichever applies).

##Horrible ASCII example
```
                  Feature_branch_foo------------
                /                                \
master ----------------------------------------------------------------------------------------------->
             \                                                              \
               stable_3 --------------------------------------------->        stable_4 ---------------> 
                           \                        \                                     \
                             release_3_0 ----->       release_3_1 ------------------->      release_4_0
                                           \                        \               \
                                             tag v3.0.0               tag v3.1.0      tag v3.1.1
```

##Versioning

* **Master**
    * Master (and any branches forked off of master) will always have a version which is a full version number ahead of the current available release.
        * Example: 4-master
* **Stable**
    * Stable branches (and any branches forked off stable branches) will have a version which is the full version number of the current available release.
        * Example: 3-stable
* **Release**
    * Release branches (and any branches forked off release branches) will have a version which is the full X.x.x version of the release.
        * Example: 3.0.0