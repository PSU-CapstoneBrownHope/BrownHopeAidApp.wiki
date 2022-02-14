# PSU Capstone Project: Brown Hope

**Welcome! Here you will find all of the project's documentation.**

**Team Roster:** Lead Jeffrey Jernstrom, Austin Britton, Mack Foggia, Jim Liu, Blake Loveless, Adrian Perez Gonzalez, Natasha Needham

## Wiki Editing Tutorial

To edit this wiki it is *preferred* that you use a git workflow so that we can all get a little practice working together while the stakes are still low.

This tutorial assumes that you have git installed on your machine. VSCode is an excellent IDE and has some great extensions for editing markdown:
[markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint)
and
[Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)

To get started, clone this wiki to your local machine:

```bash
git clone https://github.com/PSU-CapstoneBrownHope/projectResearch.wiki.git
```

You now should have a local copy of our wiki. You could now start making changes, but it is best practice to create your own branch so your changes don't affect the main branch until you are ready and your work has been reviewed.

Let's create a new branch and switch to it:

```bash
git checkout -b yourname-edit-home
```

When you are working on any document whether it is code or even this wiki, it is good to make commits often. This ensures that you are able to keep track of and potentially unwind the changes that you have made.

In the ```home.md``` file add your name to the team roster. 

Let's stage this change that you have just made and commit it:

```bash
git add .
git commit -m "Added my name to the Home page"
```

Once you have finished your work and are ready to add it to the main branch you will push those changes to our remote repository:

```bash
git push origin yourname-edit-home
```

Unfortunately, unlike our code repository, the wiki repository has no way to show any branches other than master (unfortunate also that GitHub hasn't changed the name of the main branch for wikis). This means that we cannot open a *pull request*. Pull requests will be a critical part of our code workflow in the future. This is where we make a request to the group to merge our changes with the main branch and your teammates would get a chance to review and approve those changes.

For now, to get around this problem, we will be merging to the local master branch and pushing directly from there to the remote master branch:

```bash
git checkout master

git merge yourname-edit-home

git push origin master
```

And just like that, you should now be able to see the changes that you made to the wiki!

It is important that when you want to continue editing the wiki that you are working with the most recent version. That is why you should pull from master before you start working in the future.

```bash
git pull origin master
```

What now? Update the Project Board to show the group you have completed this tutorial. 
