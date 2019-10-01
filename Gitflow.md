The current gitflow is the features gitflow. The features git flow has three branch types:
* master
* development
* feature branches

The master branch contains major releases and is hopefully bug free at all times. Hopefully there will be at least three releases by the end of the year: one for the November design review, one for the January design review, and one for competition. The development branch contains the most update finished features and can have bugs and experimental new features. The feature branches contain the newest features being worked on.

Any new features should be addressed in a new branch branched off of the development branch (at the most up to date point). Features should be created with the features label in front (i.e features/new-feature). Once the feature has been finished it can be merged to the development branch with a pull request. Merges from feature branch to development requires two reviews (from anyone) to be sure that it is a good addition and doesn't conflict with other features.

Merges from development branch to master branch is done when making a new release and requires  a pull request three reviewers (including team leads) to ensure that the release has the desired functionality. Probably won't be done very often.