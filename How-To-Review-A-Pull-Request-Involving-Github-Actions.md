## Overview
GitHub Actions makes it easy to automate all your software workflows. It provides various built in triggers, event listeners and timers with which you can trigger and control your automations. Due to the fact that GH action is not a part of our front end website the typical workflow that you have been following in reviewing pull requests will not work when it comes to actions.

This guide goes over the steps that needs to be taken to successfully test out a new github action.

### Step 1: Preparing Your Repository
A lot of automations often times revolves around managing issues and pull request. To be able to successfully test these actions you will need to enable the issues in your fork of the website repository _(by default this is turned off)_ .

You can do this by,
1. Navigate to `https://github.com/<your_username>/website/settings`
2. Scroll down to '**Features**' section
3. Toggle the issues  box On

<details>
<summary>Image Of Toggling On Issues</summary>


</details>

![](https://imgur.com/gallery/cpfxgSJ)
