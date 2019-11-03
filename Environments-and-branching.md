### Environments
We have two environments for our sports tracker webapp.

A production environment: https://sports-trackerr.herokuapp.com/ <br>
Our `master` branch reads into production.

A development environment: https://sports-trackerr-dev.herokuapp.com/ <br>
Our `develop` branch reads into development.

### Branching strategy
![](https://raw.githubusercontent.com/schmitty890/laliga/master/public/assets/images/branching.jpg)

We will use the above strategy, as we don't plan on making `release` branches for this project, this project will just simply be continuously working on pushing into our `develop` branch and testing in our `development environment` to ensure all is well prior to merging into `production`