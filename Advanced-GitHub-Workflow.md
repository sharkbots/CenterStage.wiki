# How to create your own fork, download the code, and push a pull request.

## Create a user fork.
* User on GitHub: create a GitHub account: <<USER NAME>>.
* Admin on GitHub: log in as sharkbots, invite user.
* User accept invite received as an email.
* User on GitHub: create fork from the sharkbots repository.
* User on GitHub: copy clone string (main page, green code button): `https://github.com/<<USER NAME>>/SharkbotsFtcRobotController.git`
* User on shell script: `git clone --recursive https://github.com/<<USER NAME>>/SharkbotsFtcRobotController.git`
* User on shell script: `cd` into the newly created clone directory.
* User have to update config user.email user.name ssh (see below)
* User on shell script: 
  * `git remote add upstream https://github.com/sharkbots/SharkbotsFtcRobotController.git`
  * git remote set-url --push upstream no_push

## Changing name/setting 
* type in shell script in cloned directoryL
  * `git config [--global] user.name <<USER NAME>>`
  * `git config user.email <<USER EMAIL>>`

## Creating changes
* User create a new branch (shell: `git checkout -b <<BRANCH NAME>>`)
* User update the repo (typically only under `TeamCode`)
* User add his changes to the current branch (shell: git add <FILES>)
* When the code is good, and all the changes have been added, user commit the changes (shell: `git commit -s -m "<<COMMIT MESSAGE>>"`)
* User has to ensure his repo is in sync with the latest from upstream (the main repo). Shell commands are below.
  * `git checkout main`
  * `git pull upstream main`
  * `git checkout <<BRANCH NAME>>`
  * `git merge main`
  * fix any conflicts there might be. If there are conflicts, a `git commit` will be needed to save the changes after the resolution of conflicts.
* After cycles of commits, user is ready to create a Pull Request (code review)
  * Push the code to the repo (shell: `git push origin <<BRANCH NAME>>`)
  * Go to the GitHub repo, create the Pull Request (PR for short). A web site address was given in the last command.
  * Get a friend to review the code, request any changes, and and approve the code with the typical "Looks Good To Me" (LGTM) message.
  * Once the PR is approved, the original user can merge the changes in the main branch.