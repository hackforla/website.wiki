Template of a project.md file

```yaml
---
# 'identification' is the 9 digit ID for your repo in the GitHub API.
identification: ''
title:
description:
# card image should be 600px wide x 400px high
image: /assets/images/projects/[project repo name + .jpg or .png]
alt: 'description of the card image'
# hero image should be 1500px wide x 700px high
image-hero: /assets/images/projects/[project repo name + -hero + .jpg or .png]
alt-hero: 'description of the hero image'
leadership:
  - name: First Last
    role: Product Manager
    links:
      slack: 'https://app.slack.com/team/xxxxxx'
      github: 'https://github.com/githubusername'
    picture: https://avatars.githubusercontent.com/githubusername
  - name: Given Surname
    role: Lead
    links:
      slack: 'https://app.slack.com/team/xxxxxx'
      github: 'https://github.com/githubusername'
    picture: https://avatars.githubusercontent.com/githubusername
links: 
  - name: Github
    url: 'https://www.example.com'
  - name: Slack
    url: 'https://www.example.com'
  - name: Testing Site
    url: 'https://www.example.com'
  - name: Site
    url: 'https://www.example.com'
  # unused links can be commented out
  # - name: Showcase deck
  #   url: ''
  #   alt: ''
looking:
  - One skill
  - another skill
  - a compound skill (part 1, part 2)
location:
partner:
status:
tools: figma, photoshop, sketch, phone calls.
# If the card should not be included on the site, add the following line (uncommented):
# hide: true
---
```
Data for the 'languages' and 'contributors' sections is pulled from the project's GitHub main repository using the GitHub API.

[Sample](https://raw.githubusercontent.com/hackforla/website/gh-pages/_projects/hellogov.md) project .md file for reference 

[image naming decision record](https://github.com/hackforla/website/issues/233)