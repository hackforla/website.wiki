Use this to add guides to Toolkit page.  
Entries are placed in the _guide-pages. Jekyll pulls them into the cards on the [Toolkit](https://www.hackforla.org/#toolkit) section of the main page, and generates individual guide pages.

```yaml
---
title: 
description: 
card-type: guide-page
#types of status: work-in-progress, depreciated, completed
status: 
display: true
#types of practice areas: Development, Design, Project Management, Professional Development
practice-area: 
tools: 
  - 
contributors: 
  - 
#types of sources: Hack for LA, Code for America, Other
source: 
recommended-by: 
#default svg is 'svg/default.svg'
svg: 
resource-url: ''
---
```
### Links
On the project card on Toolkit homepage:

* Title will be linked to resource-url if guide status is 'completed'