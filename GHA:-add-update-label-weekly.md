## Summary
Checks the in-progress column from the project board. Goes through each issue, and if there is an assignee, checks the timeline for the issue. If it is outdated, posts a comment to update the issue and ensures the label is changed to 'to update.' Else, change the label so it is 'updated'

### Scheduled
- Scheduled to run at 7:00 every Friday

### Workflow: 
- [add-update-label-weekly.yml](https://github.com/hackforla/website/blob/gh-pages/.github/workflows/add-update-label-weekly.yml)

### Supporting Files/Folder: 
- [add-update-label-weekly](https://github.com/hackforla/website/tree/gh-pages/github-actions/add-update-label-weekly)
    * File: https://github.com/hackforla/website/blob/gh-pages/github-actions/add-update-label-weekly/add-label.js references
      * https://github.com/hackforla/website/blob/gh-pages/github-actions/add-update-label-weekly/update-instructions-template.md (same folder)
      * https://github.com/hackforla/website/blob/gh-pages/github-actions/utils/find-linked-issue.js (utils folder)
<!--OLD PAGE SAVED IN COMMENT BELOW-->
<!--
## Summary
Checks the in-progress column from the project board. Goes through each issue, and if there is an assignee, checks the timeline for the issue. If it is outdated, posts a comment to update the issue and ensures the label is changed to 'to update.' Else, change the label so it is 'updated'

### Scheduled
- Scheduled to run at 7:00 every Friday

### Workflow: 
- [add-update-label-weekly.yml](https://github.com/hackforla/website/blob/gh-pages/.github/workflows/add-update-label-weekly.yml)

### Supporting Files/Folder: 
- [add-update-label-weekly](https://github.com/hackforla/website/tree/gh-pages/github-actions/add-update-label-weekly)
    * File: https://github.com/hackforla/website/blob/gh-pages/github-actions/add-update-label-weekly/add-label.js references
      * https://github.com/hackforla/website/blob/gh-pages/github-actions/add-update-label-weekly/update-instructions-template.md (same folder)
      * https://github.com/hackforla/website/blob/gh-pages/github-actions/utils/find-linked-issue.js (utils folder)
-->


