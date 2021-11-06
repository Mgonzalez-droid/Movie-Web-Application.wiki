# 0. Pull changes
You need to pull changes before creating new branches or you will be behind. Enter the following command then continue:

`git pull`

# 1. Switch to your team's branch
Type in the following command in git bash or wsl:

`git checkout develop-teamName`

*team-name is FrontEnd or BackEnd

# 2. Create Feature Branch
You will create a feature branch for the specific feature or thing you are working on in your world so if you are working on the map in overworld it will be named develop-overworld-map. To create your branch enter the following command:

`git checkout -b develop-teamName-featureName develop-teamName`

*this command creates new branch and branches off of team branch

# 3. Set your branch to be tracked remote
To have your branch show up on GitHub and allow others to work on it you have to set it upstream. Enter the following command while you are in your new branch:

`git push --set-upstream origin develop-<team-name>-<feature-name>`

# 4. Develop
Now you are good to go a simple command:

`git push`

Will push you changes to your remote feature branch and from GitHub you can create a pull request to merge your changes into your develop- branch as you complete your feature.

# 5. Delete Branch
If you want to delete your branch use the commands below to delete locally and remotely:

Local Delete: `git branch -d develop-teamName-featurename`

Remote Delete: `git push origin --delete develop-teamName-featurename`