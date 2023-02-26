### Issue
- [CLASP for Google Apps Scripts development evaluation / decision #3722](https://github.com/hackforla/website/issues/3722)
- for background see [Add latest version of Google Apps Scripts to GitHub #3641](https://github.com/hackforla/website/issues/3641) under "List feasibility related issues"

### Problem Statement
- Background: The decision to bring Hack for LA Google Apps Scripts into the hackforla\website GitHub repository has already been established.  CLASP is an npm module which provides commands for pulling/pushing code modules between Google Drive and local workstation, to facilitate local editing and committing of code. 

### Feasibility Determination
- Use of clasp is feasible, however there are pros and cons to its use and so we need to decide if its use should be optional or mandatory for devs.
- Pros: 
  - Some developers will be more productive editing script locally but some will be more productive editing the Google Apps Script IDE.  
  - We can integrate clasp into a custom build npm script which could include prettifier,  linter, spell-checker, transpiler or other tools.  
- Cons:
  - Larger learning curve and setup for new devs, including install of node.js, npm, clasp, and various other npm modules.   
  - For small code changes, use of clasp may feel cumbersome.  All testing must take place in the Google Apps Script IDE

 ### Summary
- Recommend a new issue to develop procedure and documentation for google apps scripts development, including clasp but also other utilities such as spell-checking, ESLint, prettifier, and transpilers.  These could be applied in VS Code or in a custom build npm module. 

