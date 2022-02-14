Use this to describe the attribution/credit for any images used on the HfLA website.  
Entries are placed in the [_data/internal/credits](https://github.com/hackforla/website/tree/gh-pages/_data/internal/credits) folder. Jekyll pulls them into the cards on the [Credits](https://www.hackforla.org/credits/) page.


```yaml
---
# The title from the source provider
title: 
# The url where you can get direct access to the image on the provider site
title-link: 
# The type of content - image or video
content-type: 
# The page it's used on
used-in: 
# Name of the artist
artist: 
# Name of the image database you found it on
provider: 
# Please give the general site URL, not the link to the image
provider-link: 
# Location in our GitHub repo
image-url:
# Alt text for the image
alt: ''
---
```

[Sample](https://github.com/hackforla/website/blob/gh-pages/_data/internal/credits/trophy.yml) credit.md file - Note: This yml file contains the outdated fields `content` and `type`, which have changed. See this comment for the reason why: https://github.com/hackforla/website/issues/2642#issuecomment-1038545344