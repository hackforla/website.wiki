## Summary
[get-project-data.js](https://github.com/hackforla/website/blob/gh-pages/github-actions/trigger-schedule/github-data/get-project-data.js) appends new project data to [github-data.json](https://github.com/hackforla/website/blob/gh-pages/_data/external/github-data.json) and commits that to the repository
### Scheduled
Scheduled to run everyday at 11:00am GMT (3am PST)
### Workflow
1. Retrieve old [github-data.josn](https://github.com/hackforla/website/blob/gh-pages/_data/external/github-data.json)
2. Retrieve all tagged and untagged repos
3. For each repo:
    1. Retrieve:
      - id
      - name
      - languages
      - url
      - Issue Contributors
      - Issue Comment Contributors
      - Project Contributors
    2. Append data in format below:
```
  {
        id: repo.id,
        name: repo.name,
        languages: Object.keys(repoLanguages.data),
        repoEndpoint: repo.url,
        commitContributors: {
          data: commitContributors
        },
        issueComments: {
          data: issueCommentContributors
        },
        contributorsComplete: {
          data: projectContributors
        },
  }
```

### Supporting Files/Folders
* Supporting Files Folder 1: [github-data directory](https://github.com/hackforla/website/tree/gh-pages/github-actions/trigger-schedule/github-data)
* Data: [github-data.json](https://github.com/hackforla/website/blob/gh-pages/_data/external/github-data.json)

<!--OLD PAGE SAVED IN COMMENT BELOW - C.Menke 2/7/23-->
<!--
## Summary
Generates a new github-data.json and commits that to the repository
### Scheduled
Scheduled to run everyday at 11:00
### Workflow
- [github-data.yml](https://github.com/hackforla/website/blob/gh-pages/.github/workflows/github-data.yml)

### Supporting Files/Folders
* Supporting Files Folder 1: [github-data](https://github.com/hackforla/website/tree/gh-pages/github-actions/github-data)
* Data: https://github.com/hackforla/website/blob/gh-pages/_data/external/github-data.json
-->