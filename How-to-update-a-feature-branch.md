1. Update your gh-pages on your forked remote repository by
   - Going to your forked repository and make sure you are on the gh-pages branch
   - Check your forked remote gh-pages branch is "...behind hackforla:gh-pages" or "This branch is up to date with hackforla/website:gh-pages."
     <details>
       <summary>Example of a forked remote gh-pages branch that is "...behind hackforla:gh-pages"</summary>
       <img width="960" src="https://user-images.githubusercontent.com/31293603/176553513-399f220a-5654-4714-8253-ce8e4f8cbaed.png">
     </details>
     <details>
       <summary>Example of a forked remote gh-pages branch that is "This branch is up to date with hackforla/website:gh-pages."</summary>
       <img src="https://user-images.githubusercontent.com/31293603/176553592-34310d50-fb6d-45b1-84d5-66b1cab22dce.png">
     </details>
     If it is "...ahead hackforla:gh-pages, you need to fix your forked remote gh-pages branch or re-fork hackforla/website repo. **You cannot proceed with the rest of the steps below until you fix your gh-pages branch.**
   - Click "Fetch upstream" and then the "Fetch and merge" button.
     <details>
       <summary>Animation showing clicking "Fetch upstream" and then the "Fetch and merge" button</summary>
       <img src="https://user-images.githubusercontent.com/31293603/176555221-84265c73-6717-4c92-8580-319384daddca.gif")
    </details>

2. In the terminal area in VS Code, navigate to the correct directory on your computer and then use the following commands to update your local gh-pages branch:
   - ```bash
     git checkout gh-pages
     ```
   - ```bash
     git status # To check there are no uncommited files in your local gh-pages, so it should say, "nothing to commit, working tree clean"
     ```
   - ```bash
     git pull # To update your local gh-pages branch
     ```

3. Create a new branch based on the feature branch
   - Fetch the most recent changes on the upstream remote
     ```bash
     git fetch upstream
     ```
   - Create the local feature branch off of the upstream remote feature branch
     ```bash
     # example: git checkout -b feature-homepage-launch upstream/feature-homepage-launch
     # {FEATURE-BRANCH-NAME} needs to be identical to the feature branch name on the upstream remote repo
     git checkout -b {FEATURE-BRANCH-NAME} upstream/{FEATURE-BRANCH-NAME}
     ```
   - Create your new branch off of the new feature branch that you just created
     ```bash
     # example: git checkout -b update-feature-homepage-launch-on-June-29-2022
     # Make sure your branch name includes what feature branch you are updating and the date you are doing the update
     git checkout -b {YOUR-BRANCH}
     ```
   - Push your local branch to your remote repo.
     ```
     # {YOUR-BRANCH} is the name of the branch you just created
     git push --set-upstream origin {YOUR-BRANCH}
     ```
   - On your forked remote repo, compare the branch you made and the branch on hackforla/website and they should be the same. To do this, 
     - Go to your forked remote repo
     - Click on "Pull requests"

     - Click on "New pull request" button. (We are not going to actually make a pull request. Just use the comparison feature.)

     - To do the comparison, set the following:
       - base repository: hackforla/website
       - base: {FEATURE-BRANCH-NAME}, where {FEATURE-BRANCH-NAME} is the name of the feature branch you want to update.
       - head repository: {YOUR-GITHUB-HANDLE}/website, where {YOUR-GITHUB-HANDLE} is your GitHub handle.
       - compare: {YOUR-BRANCH}, where {YOUR-BRANCH} is the branch you just created.
       The result should be "There isn’t anything to compare".

       <br>
       <details>
          <summary>Click here for an example of the settings and the result</summary>
            This example uses
            <ul>
              <li>base repository: hackforla/website</li>
              <li>base: {FEATURE-BRANCH-NAME}, where {FEATURE-BRANCH-NAME} is feature-homepage-launch.</li>
              <li>head repository: {YOUR-GITHUB-HANDLE}/website, where {YOUR-GITHUB-HANDLE} is JessicaLucindaCheng.</li>
              <li>compare: {YOUR-BRANCH}, where {YOUR-BRANCH} is the branch update-feature-homepage-launch-on-June-29-2022.</li>
            </ul>
            <img src="https://user-images.githubusercontent.com/31293603/176592071-67147132-1b4c-40ef-bfd5-cee9f0589a81.png">
       </details>
     
4. In VS Code on your computer, `docker-compose up` and familiarize yourself with how the website looks in the feature branch in various views (mobile, tablet, desktop) using developer tools. 

5. 

git merge gh-pages

resolve merge conflicts

git add .

git commit

git push


docker-compose up and check how the website looks in various views (mobile, tablet, desktop) using developer tools
→ I usually do a compare between gh-pages and feature-homepage-launch branch to see what prs are unique to the feature-homepage-launch branch (see https://github.com/hackforla/website/compare/gh-pages...feature-homepage-launch ). You can ignore any prs and commits that are just updating the feature-homepage-launch branch.



