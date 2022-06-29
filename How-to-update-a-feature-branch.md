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

2. In the terminal area in VS Code, use the following commands to update your local gh-pages branch:
`git checkout gh-pages`
git status → to check their isn’t any stashed files or other files on your local gh-pages branch
git pull

https://github.com/hackforla/website/wiki/How-to-work-off-of-a-feature-branch#step-1-create-your-branch

git checkout -b update-homepage-branch-[Mmm-DD-YYYY] feature-homepage-launch → Where [Mmm-DD-YYYY] is the Month-Day-Year. For example,  if today is June 28, 2022, the branch would be named update-homepage-branch-Jun-28-2022

git push --set-upstream origin update-homepage-branch-Jun-28-2022

compare the branch you made and the feature-homepage-branch on hackforla/website → they should be the same currently

docker-compose up and check out how the website looks currently in the feature-homepage-launch branch in various views (mobile, tablet, desktop) using developer tools

git merge gh-pages

resolve merge conflicts

git add .

git commit

git push


docker-compose up and check how the website looks in various views (mobile, tablet, desktop) using developer tools
→ I usually do a compare between gh-pages and feature-homepage-launch branch to see what prs are unique to the feature-homepage-launch branch (see https://github.com/hackforla/website/compare/gh-pages...feature-homepage-launch ). You can ignore any prs and commits that are just updating the feature-homepage-launch branch.



