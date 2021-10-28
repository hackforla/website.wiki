<!-- Reference Links ToC -->

[#intro]: https://github.com/hackforla/website/wiki/How-to-create-issues#introduction
  [#toc]: https://github.com/hackforla/website/wiki/How-to-create-issues#table-of-contents
[#steps]: https://github.com/hackforla/website/wiki/How-to-create-issues#steps-to-making-your-first-issue
  [#s1]: https://github.com/hackforla/website/wiki/How-to-create-issues#step-1-find-the-issue-creation-button
  [#s2]: https://github.com/hackforla/website/wiki/How-to-create-issues#step-2-choose-the-right-template
  [#s3]: https://github.com/hackforla/website/wiki/How-to-create-issues#step-3-give-a-good-overview
  [#s4]: https://github.com/hackforla/website/wiki/How-to-create-issues#step-4-write-good-action-items
  [#s5]: https://github.com/hackforla/website/wiki/How-to-create-issues#step-5-give-further-instructions-and-resources
  [#s6]: https://github.com/hackforla/website/wiki/How-to-create-issues#step-6-add-the-right-labels-to-the-issue
  [#s7]: https://github.com/hackforla/website/wiki/How-to-create-issues#step-7-add-a-dependency-optional
  [#s8-1]: https://github.com/hackforla/website/wiki/How-to-create-issues#step-8-move-the-issue-into-the-project-board-no-dependency
  [#s8-2]: https://github.com/hackforla/website/wiki/How-to-create-issues#step-8-move-the-issue-into-the-project-board-dependency
  [#s9]: https://github.com/hackforla/website/wiki/How-to-create-issues#step-9-add-the-ready-for-milestone-label-team-leads-only
  [#sample]: https://github.com/hackforla/website/wiki/How-to-create-issues#sample-issues
[#faq]: https://github.com/hackforla/website/wiki/How-to-create-issues#frequently-asked-questions
  [#q1]: https://github.com/hackforla/website/wiki/How-to-create-issues#when-do-issues-with-dependencies-get-approved
  [#q2]: https://github.com/hackforla/website/wiki/How-to-create-issues#should-i-still-make-an-issue-even-if-it-is-not-ready-to-be-worked-on
  [#q3]: https://github.com/hackforla/website/wiki/How-to-create-issues#what-does-it-mean-to-release-a-dependency
  [#q4]: https://github.com/hackforla/website/wiki/How-to-create-issues#i-noticed-an-issue-for-x-role-but-i-do-not-belong-to-x-team-should-i-make-the-issue-anyways

<!-- Reference Links ToC Other -->
[#howtocreateissues]: https://github.com/hackforla/website/wiki/How-to-create-issues
[#dotgithubWorkflows]: https://github.com/hackforla/website/tree/gh-pages/.github/workflows
[#githubactions]: https://github.com/hackforla/website/tree/gh-pages/github-actions
[#pages]: https://github.com/hackforla/website/tree/gh-pages/pages
[#includes]: https://github.com/hackforla/website/tree/gh-pages/_includes
[#cronjob]: https://en.wikipedia.org/wiki/Cron

Is this guide outdated? Feel free to [open a new issue][#howtocreateissues] so that a developer can work on updating it!

# Introduction

GitHub Actions (GHAs) are a piece of code that runs based on a trigger. These triggers can be nearly anything that can happen on GitHub, such as when a pull request is created, or a comment is made on an issue. Traditionally, GitHub Actions is used to perform unit tests whenever a pull request is created, and ensure that new code does not break the website. However, with a bit of creativity, GitHub Actions can do so much more! This wiki outlines the way we organize our GitHub actions, and all the GitHub actions already used at our repository. At the end is a mini-guide and extra resources on getting started on creating your own GitHub Actions.

## Table of Contents

# GitHub Actions Architecture

GitHub Actions at HackForLA lives in two main directories, the [.github/workflows directory][#dotgithubWorkflows] and the [github-actions directory][#githubactions]. Much like how our project has a folder for [overall pages][#pages], and a folder for pieces that we [include][#includes] into those layouts, the two github actions folder follow a frame-details relationship. That is, the .github/workflows directory *frames the conditioned in which the action would activate* and the github-actions directory details how those actions are performed.

## .github/workflows Directory

This directory contains 3 overarching framing files: issue-trigger.yml, lint-scss.yml, and pull-request-trigger.yml. These files are named after their triggers. For example, this snippet below defines this file as activating when a pull request is open, closed, or edited when it involves merging into the 'gh-pages' branch.

```yml
name: Pull Request Trigger
on:
  pull_request:
    types: [open, closed, edited]
    branches:
      - 'gh-pages'
```

Further more, these triggers are further subdivided through if-else clauses into different jobs, or actions that are taken when the trigger condition is fulfilled. In the below snippet, there are two overarching jobs: Add-Issue-Labels-To-PR and Add-Reviewers-To-New-PR. These jobs only activate when a pull request is opened. Once activated, they perform a series of instructions, called steps (which is not written out here to conserve space). 
These steps are usually written in `ubuntu` commandline code, which is a powerful language for file maintenance and manipulation (astute individuals might notice that GitHub Actions are a lot like [cron jobs][#cronjob]).

```yml
jobs:
  Add-Issue-Labels-To-PR:
    runs-on: ubuntu-latest
    # Only trigger when a new PR is created
    if: ${{ github.event_name == 'pull-request' && github.event.action == 'opened'}}
    steps:
      - run: echo "Hello World! 🎉"
      ...
  Add-Reviewers-To-New-PR:
    runs-on: ubuntu-latest
    # Only trigger when a new PR is created
    if: ${{ github.event_name == 'pull-request' && github.event.action == 'opened'}}
    steps:
      - run: echo "Hello World! 🎉"
      ...
```

For most developers, however the `ubuntu shell` is either too arcane or too lacking to perform very tailored actions. Therefore, we often abstract away the `ubuntu` code by running an external JS file instead. This external file, and all files that support it, lives in the second GHA directory: the github-actions directory.

## gitHub-actions Directory


```
steps:
  - uses: actions/checkout@v2      
  # Check if the issue has required labels
  - name: Check Labels
    uses: actions/github-script@v4
    id: check-labels
    with:
      script: |
        const script = require('./github-actions/trigger-issue/add-missing-labels-to-issues/check-labels.js')
        const checkLabels = script({g: github, c: context})
        return checkLabels
```




This page is not yet done. If you would like to write it, please check out [#2179](https://github.com/hackforla/website/issues/2179).