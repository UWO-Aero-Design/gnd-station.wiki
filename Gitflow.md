The current gitflow is the features gitflow. The features git flow has three branch types:
* master
* development
* feature branches

The master branch contains major releases and is hopefully bug free at all times. Each release to the master branch will generally have an accompanying Github release (and Git tag). Each release will follow [semantic versioning](https://semver.org/).

Any new features should be addressed in a new branch branched off of the development branch (at the most up to date point). Features should be created with the features label in front (i.e features/new-feature). Once the feature has been finished it can be merged to the development branch with a pull request. Merges from feature branch to development requires a review (from anyone) to be sure that it is a good addition and doesn't conflict with other features.

Merges from development branch to master branch is done when making a new release and requires a pull request with at least one reviwer to ensure that the release has the desired functionality.
