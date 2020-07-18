1. Click the green Code button and copy the URL to clone with HTTPS.
2. In a terminal, go to the directory you want to put the project. For example: <code>cd Documents/projects</code>
3. Clone the repo using <code>git clone https://github.com/cdw-2014/bruh-counter.git</code> in the terminal. If you don't have git installed, install it [here](https://git-scm.com/).
4. In Github, switch to the "develop" branch, then in the textbox labeled "Find or create a branch..." enter the name of your branch. Use the following naming schema: <code>type/BC-XX-name-of-story</code>. The type will probably be feature or bugfix (whatever it is labeled as in Jira). For example: feature/BC-14-music-controller-dashboard
5. In your IDE, do a git fetch and git pull, then checkout your new branch.
6. Code your changes. Make commits as you go with `git commit -m "BC-XX: commit message"`.
7. When you are ready, push your changes to the remote feature branch with `git push`.
8. Make a pull request in Github to merge your branch into develop. I will review it, then it can be merged.
9. To keep your local branches up to date, remember to git fetch and git pull in develop after merges are made.

Once all the stories selected for development on the Jira board are complete, a release branch can be created from develop. The README can be updated in this release branch, then pull requests can be made to merge the release branch to both develop and master. When a merge is made to master, it will be auto-deployed to Heroku. After a release, a wiki entry should be made, and the tickets in the done column in Jira should be released.