Git is how we manage changes across different features and computers without stepping on each other's toes. To make things go smoothly, every feature that gets worked on should be worked on in its own `branch`. 

## Branches

Branches provide each person with their own environment to work without needing to deal with half-finished work from others. The `master` branch is the polished version of the game. Features are only merged into `master` once they are completed (Chris or Alex can handle this part). 

When you start working on something in Unity, open Github Desktop and choose your branch by clicking in the button that says `Current branch` and choosing the branch you want/creating a new one (when creating a new branch, it is a good idea to switch to `master` first. Make sure you click `Fetch origin` to get any recent changes on your branch.

If changes from another branch have been completed and merged to master, you can merge them into your branch by navigating to `Branch > Merge into current branch` and choosing master. You can also pull in any other branch if you need to build on top of someone's work-in-progress feature. When you are finished with a feature, you should use this process to pull in the latest features from `master` to test that everything is still working and nothing recently added to `master` is incompatible with your feature.

## Commits

Commits are individual chucks of changes 

Check off only the files you want to include,  fill in the Summary, commit to your branch (never master)