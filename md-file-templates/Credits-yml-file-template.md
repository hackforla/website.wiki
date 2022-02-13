Use this to describe the attribution/credit for any images used on the HfLA website.  
Entries are placed in the [_data/internal/credits](https://github.com/hackforla/website/tree/gh-pages/_data/internal/credits) folder. Jekyll pulls them into the cards on the [Credits](https://www.hackforla.org/credits/) page.

**The file needs to be revised once we figure out why there are two name values for (content and type) which seem the same**

```yaml
---
# The title from the source provider
title: 
# The url where you can get direct access to the image on the provider site
title-link: 
# The type of content - image, video
content-type: 
# The page it's used on
used-in: Guides
# Name of the artist
artist: 
# Name of the image database you found it on
provider: 
# Please give the general site URL, not the link to the image
provider-link: 
# Location in our GitHub repo
image-url:
# Alt text for the image
alt:
---
```

[Sample](https://github.com/hackforla/website/blob/gh-pages/_data/internal/credits/trophy.yml) credit.md file