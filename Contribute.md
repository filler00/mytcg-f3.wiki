> I don't expect many oTCG-ers to be familiar with GitHub. If you're uncomfortable contributing via GitHub, or otherwise just don't want to use it, you're more than welcome to just send your code/issues/ideas to me (privately or publicly - up to you!) via the [MyTCG-f3 support forum](https://forum.filler00.com/conversations/mytcg-f3)!

It's very easy to contribute to the MyTCG-f3 project via GitHub! If you're new to the git workflow, I recommend checking out the following learning resources:

* https://try.github.io/
* https://www.git-tower.com/learn/
* http://nvie.com/posts/a-successful-git-branching-model/

## Report Bugs & Request Features
You don't have to be a developer to contribute to MyTCG-f3! If you notice any bugs, or come up with a neat new idea for a feature or plugin, you're very much encouraged to post it to the [GitHub issue tracker](https://github.com/tooblue/mytcg-f3/issues) or to the [MyTCG-f3 support forum](https://forum.filler00.com/conversations/mytcg-f3)!

## Pull Requests
Pull requests are a convenient way to submit code changes (ie. new features or bug fixes) that you've made on your own instance (ie. a branch or fork) to be integrated into the original repository. This allows *everyone* who uses the script to benefit from your work! This is really where GitHub shines - it streamlines the entire process of creating pull requests, and enables anyone with a GitHub account to easily contribute to their favorite open source projects.

Before creating a pull request, you should **fork** the [development branch](https://github.com/tooblue/mytcg-f3/tree/develop) of the mytcg-f3 repository (this essentially creates a copy of the code on your own account). The development branch contains all of the latest code and bug fixes, so it's important to fork this specific branch.

Make a new branch on your forked repository (this isolates your changes) and make all of your changes on the new branch. Once you're done, you should check to see if there are any new commits on the remote "develop" branch, and if so perform a **rebase** in order to pull in the latest changes from GitHub. This involves:

Switch the the "develop" branch, and pull in new code from GitHub:
```
git checkout develop
git pull origin
```

Switch to your new working branch, and rebase!
```
git checkout yourbranch
git rebase develop
```

This will incorporate all of the latest changes from the "develop" branch into your working branch. At this point, you're ready to submit a pull request!

While rebasing can be super handy, there are certain scenarios that you'll want to avoid - I recommend reading the following excerpt in this tutorial by Atlassian (or better yet, read the whole thing for a more in-depth explanation of merging and rebasing): https://www.atlassian.com/git/tutorials/merging-vs-rebasing/the-golden-rule-of-rebasing