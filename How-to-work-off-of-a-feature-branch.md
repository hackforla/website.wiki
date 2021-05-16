This guide is describing how to set up your local branch while working off of a feature branch.

### Step 1: Create your branch
- Find a shared commit between the feature branch on the remote repo and your local main branch (gh-pages)
- Copy the Sha hash value
- Run the following command
    ```bash
    # example: git checkout -b wins-comma-fixes 72f2cc4
    git checkout -b {NEW BRANCH NAME} {DESIRED COMMIT HASH}
    ```
- Update the branch with the latest changes using the following command
    ```bash
    # example: git pull upstream wins-feature-1
    git pull {NAME OF REMOTE} {NAME OF REMOTE BRANCH}
    ```
### Step 2: Update your branch with upstream changes
- Update the branch with the latest changes using the following command
    ```bash
    # example: git pull upstream wins-feature-1
    git pull {NAME OF REMOTE} {NAME OF REMOTE BRANCH}
    ```
### Step 3: Create a pull request
- Stage and commit your changes
    ```bash
    git add {FILES CHANGED}
    git commit -m "{COMMIT MESSAGE}"
    ```
- Push changes to your remote
    ```bash
    # this is the same as always
    git push origin {NAME OF YOUR LOCAL BRANCH}
    ```
- Create a pull request that is comparing across forks, from your branch to the feature branch
