Update your gh-pages on your forked remote repository
In the terminal area in VS Code, use the following commands to update your local gh-pages:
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



