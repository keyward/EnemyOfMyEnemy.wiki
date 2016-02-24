# Creating a Branch

First and foremost, let's discuss creating a branch to work in. A branch is simply a copy of the project that you create to complete a task. This task can be anything from create a feature, fix a bug, or import an asset.

For the sake of simplicity and understanding of others, as well as avoiding complications, it is best to keep a branch small and simple. It's easy to think that a body of work is all connected so it needs to be done all at once, but it's best to not get ahead of yourself. A branch should be, to quote Gideon, as large as it needs to be and as small as possible.

**Note: before you begin work and when you finish working**

* Sync you branch
* Update if needed
* Push after any updates

## Step 1: Branch

To create a branch click on the branch icon.

Give the branch an appropriate, descriptive name based on what you'll be working. If you're adding AI to an enemy name it addEnemy1AI. Always base a new branch on master. This is paramount in avoiding conflicts

Keep it simple and always know what you plan on doing before you start and don't wander from that task unless it's absolutely essential.

## Step 2: Publish Publish Publish!

Always make sure that the first thing you do after creating your branch is to publish. Publishing adds the branch to your GitHub so it can be access from other locations. Without publishing the branch and all work will only exist in your local environment.

## Step 3: Commit to memory

Committing is the action of taking a set of changes and placing a marker on it. Try to commit for every change you make that has any significance.

When making a commit always give it a description explaining what the commit is. This helps when your code is being reviewed and when a revert is needed. 

For example, if creating a script you would make a commit after creating the new file. **Created Health Script**

Then when working on the script you would make commits for significant additions like **Added variables** or **Created damage funcion**

After you commit **_always_** push your work. To push your work all you need to do is click on the Sync button

## Step 4: Keep it updated

As you work on your branch it is likely that someone else work will be finished and added into master before you.

Pay attention to the changes and updates. When you see that there has been an update make sure to stop all of your work and update your branches.

To do this you need to select the branch to update. You select it by clicking on the dropdown next to the branch icon. The selected branch is also the branch that you're currently working in.

In the dark grey box is the comparison section. Select the master/master branch to compare to (keyward/master in this case) and if you can update the "Update from ..." button will be enabled. All you need to do is click on this button and update your branch. After you're done you can commit your changes and sync them.

## Step 5: Pull request

A pull request is making a request to another branch to merge your changes.

This part of the process is the most important, but also the most simple. All that you need to do is either click the pull request button in GitHub desktop with the branch you want merge or go to GitHub.com and make the pull request from there.

It is important to keep your branch updated until it is merged in. A branch cannot be merged if there is a merge conflict and updating regularly helps prevent these conflicts.

## Bonus round! Merge conflicts

Merge conflicts are handled on a case by case basis. To learn how to resolve a merge conflict is a matter of experience over following a tutorial.

The best way to handle merge conflicts are prevention. Pay attention to what your fellow team members are working on, keep your work updated, keep your changes as simple as possible, and keep others informed of your work.

**Do not continue working until the conflict is resolved**