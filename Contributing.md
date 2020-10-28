If you want to make a contribution to Uyuni heres a quick guide with the steps that are needed.

# Git

We work with [Pull Requests](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-pull-requests), so you need to be familiar with them and with the concept of [forking](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/fork-a-repo).

1. If this is your first contribution: fork the [git repository](https://www.uyuni-project.org/pages/source-code.html) you want to change, and then clone it to your computer.

   If this is not your first contribution: Go to your local clone and make sure your master branch is synced against `upstream`.
2. Create an new branch from master.
3. Develop the feature or the bugfix on that branch: code *and* tests (where applicable).

   You can freely commit and push. Pushes will go to your forked repository at this stage.

   Amend commits or squash them together when it makes sense.
4. Create a Pull Request. For the [uyuni-project/uyuni](https://github.com/uyuni-project/uyuni) repository you will need to fill a template explaining the changes.

   Use the checkboxes and pay attention to the data requested (for example screenshots if it makes sense)
5. If you are developing a new feature (or changing an existing one) that is covered by the [documentation](https://github.com/uyuni-project/uyuni-docs), you need to prepare Pull Request for this.

   Reference the Pull Requests for the documentation at the Pull Request for the code.
6. A reviewer should self-assign soon and will either merge the Pull Request or request clarifications or changes.
 
   **NOTE:** We plan to add automation to assign reviewers automatically.

# OBS

We work with OBS branches