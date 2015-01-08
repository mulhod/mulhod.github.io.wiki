# Using the Git Workflow

## In order to edit the site in a "big" way, i.e., by implementing a feature, use the Git workflow

A tutorial can be found [here](http://nvie.com/posts/a-successful-git-branching-model/)

Basically, you will want to switch to (i.e., "check out") the ``develop`` branch first (if on the ``master`` branch). First, you can always find out which branch you're on by running the following command:

`$ git branch`

This will display the branches that are present in your remote clone and the one you are currently in will be highlighted.

Now you will need to switch to the ``develop`` branch. If it does not already exist (which you can find out using the `git branch` command), create and switch to it by running the following command:

`$ git checkout -b develop`

If this type of workflow has already been established, the ``develop`` branch will already exist. If it does, run the following very similar command to switch to ``develop``:

`$ git checkout develop`

It might seem a little confusing at first, but the edit you will make will actually be in yet another branch, which will be based on ``develop``. For example, say you wanted to implement a new "feature", such as adding a new tab section for "Trips". Let's call this new feature "feature/add-trips-tab". Now you will create and switch to a new branch with that name. You do this by running the ``checkout`` command with the flag ``-b`` and with one argument, which is the name of the feature branch (the "feature/" part is not strictly necessary, but it is used to distinguish the branch from something like a "hotfix" branch, in which you might just be changing something about an already-existing feature due to some bug in the code, in which case you might use "hotfix/" instead of "feature/"). Run the following command:

`$ git checkout -b feature/add-trips-tab`

This will create the new branch based off of ``develop`` remotely and it will switch you to that branch. Now make your changes and then commit and push them. Note: after running the push command, it might ask you to run some other push command instead if this is the first time you're pushing a commit from this branch. If so, run the suggested command. Afterwards, switch back to the ``develop`` branch with `git checkout develop` and run the following command to merge in changes from the new feature branch:

`$ git merge --no-ff feature/add-trips-tab`

Note that this will prompt you to add a message. Pressing Ctrl+O will close the editor and merge in the changes, but you might want to paste in the message you used when you committed your changes to the ``feature/add-trips-tab`` branch and then press Ctrl+O to save the changes and Ctrl+X afterwards to close the editor and continue on with the merge. (Pressing Ctrl+X without making any changes will close the editor and cancel the merge.) Now run `git push`. Note: it might ask you again to run some other push command instead if this is the first time you're pushing a commit from this branch. If so, run the suggested command.

Finally, switch to ``master`` by running `git checkout master` and then merge in the changes that were made in the ``develop`` branch using the same method. Run the following command:

`$ git merge --no-ff develop`

Then, push your changes with `git push` and you're all done!

## If you just want to fix some typos or some other minor kinds of changes:

It is recommended that you first switch to the ``develop`` branch and then make your changes. Then, all you have to do is make a commit, push your changes, and then merge in your changes into the ``master`` branch. You would do this by switching to ``master`` and then running the following command:

`$ git merge --no-ff develop`

Afterwards, push your changes and you're all set.

If, however, you're very confused by this process and just want to make changes to ``master`` directly, just make your changes and then commit and push them.