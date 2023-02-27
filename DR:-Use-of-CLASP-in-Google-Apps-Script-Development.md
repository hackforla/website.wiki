### Issue
- [CLASP for Google Apps Scripts development evaluation / decision #3722](https://github.com/hackforla/website/issues/3722)

### Problem Statement
- The decision has already been made to bring Apps Scripts into the website GitHub repository, resulting in issue [#3641](https://github.com/hackforla/website/issues/3641).  In the context of that issue, the suggestion to use clasp was made. 
- The Apps Script CLI, or clasp, is an npm module with commands to create, edit, and deploy Apps Script projects locally.  For Hack for LA, its most useful commands would be pull/push for transferring code modules between Google Drive and the local workstation, to facilitate local editing and committing of code.  The tool would provide an alternative to copying/pasting code between Google Drive and the local workstation, which may be feasible for updates to our current small codebase, but will become unwieldy as our codebase grows.  

### Feasibility Determination
- Use of clasp is feasible and will provide benefits especially for devs who prefer to edit code in their local IDE, and especially if the codebase were to grow. However the benefits are limited by the fact that code can run only in the Google Apps Script IDE. 
- Use of clasp will create a larger learning curve and setup time for new devs, including installation of node.js, npm, clasp, @types/google-apps-script, and others. 
- It would be possible to combine clasp with other npm modules such as prettifier, ESLint, cSpell, Babel and tsgas, to create a custom "build/deploy" module.     

 ### Summary
- Recommend a new issue to develop a procedure, documentation, and possibly an npm script for google apps scripts development including clasp and optionally other utilities such as cSPell, ESLint, prettifier, and transpilers.  Alternatively, these additional features could be applied using VS Code extensions. 
- Dev leads and PM to decide if use of clasp should be optional or mandatory. 

