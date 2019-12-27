![branching concept](https://user-images.githubusercontent.com/48162347/71530307-6a0dc600-28e9-11ea-888e-71919a175302.png)

All developments are based on the **dev** branch. This is the default branch of this project. The master is still considered as the master branch, so all releases are created from it.

If a new feature development is started, the **dev** branch is used for branching. All developments for this branch then only take place at the new feature branch. 

The branch should be named as clearly as possible. 
Development branches begin with *dev_*. Branches that are only used for documentation start with *doc_*.
The naming of the branches is in [snakecase](https://en.wikipedia.org/wiki/Snake_case).

When the feature is finished, the feature branch should be forward integrated manually. After that a PullRequest is made against the **dev**.

The reviewer now reviews the changes for functional correctness. In addition, the Pull Request view can be used to check for successful builds (Travis CI), StyleGuide (CodeFactor), Code Issues (Codacy), Unit Tests (Report CI) and Code Coverage (CodeCov).

If all criteria of the review are fulfilled, only the Pull Request must be set to *approved*. Mergify then takes over the merge into the **dev** (blue arrows in the graphic). After the merge, Mergify deletes the obsolete branch (red crosses).