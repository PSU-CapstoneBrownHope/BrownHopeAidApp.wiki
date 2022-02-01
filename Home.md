# PSU Capstone Project: Brown Hope

Welcome! Here you will find all of the projects documentation.

To edit this wiki it is *preferred* that you use a git workflow so that we can all get a little practice working together while the stakes are still low.

To get started, clone this wiki to your local machine:

```git clone https://github.com/PSU-CapstoneBrownHope/projectResearch.wiki.git```

You now should have a local copy of our wiki. You could now start making changes, but it is best practice to create your own branch so your changes don't affect the main branch until you are ready and your work has been reviewed.

Let's create a new branch and switch to it:

```git checkout -b <yourname>-edit-<wikisection>```

When you are working on any document weather it is code or even this wiki, it good to make commits often. This ensures that you are able to keep track of and potentially unwind the changes that you have made.

Let's commit the change that you have just made:

```git commit -m "Added my name to the Home page"```

Once you have finished your work and are ready to add it to the main branch you will push those changes to our remote repository:

```git push origin <branchname>```

Unfortunately, unlike our code repository, the wiki repository has no way to show any branches other than master (unfortunate also that GitHub hasn't change the name of the main branch for wikis). This means that we cannot open a *pull request*. Pull request will be a critical part of our code workflow. This is where we make a request to the group to merge our changes with the main branch and your teammates would get a change to review and approve those changes.

For now, to get around this problem, we will be pushing directly to master:

```git push origin master```

And just like that, you should now be able to see the changes that you made to the wiki!

It is important that when you want to continue editing the wiki that you are working with the most recent version. That is why it is important to pull from master before you start working.

```git pull origin master```
