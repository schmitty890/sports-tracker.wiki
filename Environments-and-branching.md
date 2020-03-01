### Environments
We have two environments for our sports tracker webapp.

A production environment: https://sports-trackerr.herokuapp.com/ <br>
Our `master` branch reads into production.

A development environment: https://sports-trackerr-dev.herokuapp.com/ <br>
Our `develop` branch reads into development.

### Branching strategy
![](https://raw.githubusercontent.com/schmitty890/laliga/master/public/assets/images/branching.jpg)

We will use the above strategy, as we don't plan on making `release` branches for this project, this project will just simply be continuously working on pushing into our `develop` branch and testing in our `development environment` to ensure all is well prior to merging into `production`

```
1. Start on a clean branch

  1.1 Check which branch you're on `git branch`

  1.2 Start on develop branch, `git checkout develop`

  1.3 Do a `git pull` to get the latest copy of develop

  1.4 Create your new branch to code your story, `git checkout -b <branchname>` (Title your branch name the title of the story you're working on, replace spaces with -)

  1.5 Now you're on your own branch. Type `git branch` to see you're on your new branch

  1.6 Now write your code ✏️
2. You're done writing code, time to add your files and commit message to your branch

  2.1 Once you're code is done for the story you're working on, run `npm run lint` to see if any linting errors/warnings. fix anything that is outstanding. next we will add your changes to your branch and commit them.

  2.2 Also run the unit tests with the command `npm test` to see what tests pass and what fail.

  2.3 Type `git status` to see the status of the files you've worked on. (these should be red, because you havent added them yet)

  2.4 To add these files, type `git add .` to add all files

  2.5 Type `git status` again, you will now see the files are green, which indicates they have been added to your branch

  2.6 Now make your commit message that says specifically what code you changed in this story. `git commit -m "your commit message here"`
3. You're ready to push your branch up to github

  3.1 Next, push your code up to the repository, with a `git push origin <branchname>`

  3.2 Once your branch is pushed up, navigate to our repo, and you can see branch under "Your recently pushed branches:". Click on Compare & pull request

  3.3 ❗Choose the base branch `development` as that will be the branch that you merge your branch into. (the development branch will be merged into master daily TODO: determine when we want builds to master branch to happen ❓)

  3.4 On the right hand side, add reviewers to review your pull request. Then click "Create Pull Request"

  3.5 Once your pull request is approved and merged, it will be 🙌built out into master🙌 during the next build to production. (TODO: determine when we want builds to master branch to happen ❓)
```


### Find a bug or want to add an issue? 🕵️

- Document what the issue is, if you can find the root problem, write whatever you have down
- Go to the Issues tab, create a new issue
- Assign it to yourself if you want to work on that issue, or leave it blank and someone else can assign themselves to it if they want to take on the challenge
- Add a label to it. Most are going to be bugs or enhancement
- [See bucky talk about this in more detail](https://www.youtube.com/watch?v=YshvUGgF_3o)