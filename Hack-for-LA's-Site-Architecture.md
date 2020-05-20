# Hack for LA's Site Architecture
If you are unfamiliar or new to Jekyll, please see the walk-through below.

Contents: 

1. [Overall Layout](#overall-layout)
2. [Projects](#projects)
3. [Styling](#styling)

## Overall Layout
### Files
* [Index.html](https://github.com/hackforla/website/blob/gh-pages/index.html): is where all the sections (i.e. project cards, about, contact, etc.) of the home page are laid out. The files that are "included" are from the ```_includes``` folder. Note: You'll also notice there is this condition ``` {% assign remote-only = 'true' %} ```:
    
    ![image](https://user-images.githubusercontent.com/49918375/82394556-39e0d400-99fe-11ea-99a2-5cf3525a5f56.png)

    This is here to filter between two views - one displaying Hack Nights (when we do have in-person meetings), and one without (to accomodate for working remotely due to Covid-19). 

* [Getting-Started.html](https://github.com/hackforla/website/blob/gh-pages/getting-started.html): The 'Getting Started' button on the home page leads to this page. Thus, this html file is using the default layout. The page is divided into four sections/cards, including the introduction, Self Onboarding, Guided Onboarding, and the Once you have joined a team section. 
* [Project-Meetings.html](https://github.com/hackforla/website/blob/gh-pages/project-meetings.html): Similar to the Getting-Started page, Project Meetings also has its own page and is using the default layout. **Currently, this page is not displayed.** 
* [_config.yml](https://github.com/hackforla/website/blob/gh-pages/_config.yml): stores configuration data, which may be informtion we can use for web pages or may be information that Jekyll can use to render our site. For example, ```title: Hack for LA``` is setting Hack for LA as the value for the variable ```title```, which we can use in our HTML using Liquid logic. If you are unfamiliar with Liquid, see the following links: [link1](https://jekyllrb.com/docs/liquid/) and [link2](https://shopify.github.io/liquid/tags/control-flow/).

### Redirect Files
Files using the redirect layout to redirect user to external links include: 
* ```conduct.md```: links HFLA's code of conduct page
* ```donate.md```: links to donorbox.org
* ```github.md```: HFLA's github page
* ```meetup.md```: HFLA's Meetup page
* ```nationalday.md```: (outdated) HFLA's 2019 Day of Civic Hacking
* ```slack.md```: HFLA's Slack 
* ```survey.md ```files: redirects to various Google Forms surveys
* ```calendar.md```:  ***Section Under Construction***

### Folders
* [Data](https://github.com/hackforla/website/tree/gh-pages/_data): 
    * [Navigation](https://github.com/hackforla/website/tree/gh-pages/_data/navigation): Contains yml files for the navigation bar for different sections of the home page/individual site pages, as well as social media links. 
    * Github-data.json: Contains contributor information for each project, which is automatically pulled from Github.
* [Includes](https://github.com/hackforla/website/tree/gh-pages/_includes):
    * Forms: Includes html files for the Contact Us section and a generic sign up form (for email subscriptions). The Contact Us form can be edited to change the look of the section on the home page.
    * The remaining html files in the folder correspond to the various sections or page elements of the home page. Any liquid used (i.e. ```{% ... %}```) is pulling information from their corresponding markdown file's front matter. For example, the [sponsors.html](https://github.com/hackforla/website/blob/gh-pages/_includes/sponsors.html) shown at the bottom of the home page is looping through the folder [_sponsors](https://github.com/hackforla/website/tree/gh-pages/_sponsors), which contains individual markdown files for each of the sponsors.
* [Layouts](https://github.com/hackforla/website/tree/gh-pages/_layouts): 
    * The layout folder contains layouts for 3 types of pages.
    1. ```default.html```: layout to be used for most pages (including project pages), and includes page elements such as the head, header, and footer that are pulled from the _includes folder.
        * **head.html** : includes the page title (if available, this primarily applies to project pages). It also includes the tracking code for [Hotjar](https://www.hotjar.com/), a behavior analytics tool we are currently using to analyze how visitors are interacting with the HFLA site.
        * **header.html**: includes the HFLA logo, navigation bar, and social media links/icons (on top of the page). 
        * **footer.html**: includes social media links/icons for the bottom of the page.
    2. ```project.html```: includes the default layout and sets additional layout and styling for individual project pages. (See additional details in the [Projects](#projects) section).
    3. ```redirect.html```: includes the header and footer html files, as well as a message to the user that they are being redirected to an external page. This layout is primarily used for our surveys, which uses Google Forms.
* ```Site```: The _site folder is where Jekyll will generate html versions of our other files to display onto the browser. Therefore, no changes have to be made to the site folder. However, do note that for collections to be displayed as their own page, output has to be set to true in the _config.yml file. 

    ![image](https://user-images.githubusercontent.com/49918375/82394442-e9697680-99fd-11ea-9862-d6835e81ed66.png)


* [Sass](https://github.com/hackforla/website/tree/gh-pages/_sass): Jekyll uses Sass for styling. Individual sass files are imported to the ```main.scss file```, which will then be processed into a single stylesheet, ```main.css```, which defines all the styles used on the site. For more information on styling, see the [Styling](#styling) section).
* [Github\Workflows](https://github.com/hackforla/website/tree/gh-pages/.github/workflows): ***Section Under Construction***
* [Github-actions](https://github.com/hackforla/website/tree/gh-pages/github-actions): ***Section Under Construction***
* [Assets](https://github.com/hackforla/website/tree/gh-pages/assets): Includes 3 folders: 
    * ```css```: This folder includes a ```main.scss``` file, which says to 'import "main"' referring to the ```_main.scss``` in the _sass folder. The double ```---``` in main.scss allows Jekyll to view this file as a regular page and render it as 'css/main.css' in the _site folder. 
    * ```images```: includes static images
    * ```js```: includes two API files. One of the files is for the Action Network API, HFLA is currently using Action Network to collect and maintain emails for users who are interested in receiving updates and HFLA's email subscription. The second file is for the Google Calendar API, which currently redirects to Google Calendars, displaying Hack Night events (which are currently held remotely). 
* [Static\Images\Uploads](https://github.com/hackforla/website/tree/gh-pages/static/images/uploads): includes static images 

### Collections
[Collections](https://jekyllrb.com/docs/collections/) in Jekyll are a way to group related content, and be able to easily and uniformly display this content onto a page. To use a collection, it must be defined in the _config.yml file.

 ![image](https://user-images.githubusercontent.com/49918375/82394297-837cef00-99fd-11ea-9355-3b49235bebaf.png)

Each collection will include markdown files for each of the items. The markdown files will include front matter, which is information displayed as variable-value pairs. The corresponding html files (from the _includes folder) for each collection utilizes Liquid logic to display the values from the front matter.
* [Hack-Nights](https://github.com/hackforla/website/tree/gh-pages/_hack-nights): These markdown files displayed the various locations for Hack for LA's in-person meetings (before Covid-19).
* [Press](https://github.com/hackforla/website/tree/gh-pages/_press): Includes the markdown files for press releases related to HFLA. The markdown files include front matter for the link, title, and source of the article. The press.html in the includes folder uses Liquid to extract the front matter from these markdown files to display this information onto the home page.
* [Projects](https://github.com/hackforla/website/tree/gh-pages/_projects): Each markdown file represents each project listed on the home page's Projects section. (See additional details in the [Projects](#projects) section).
* [Sponsors](https://github.com/hackforla/website/tree/gh-pages/_sponsors): These markdown files are for HFLA's Sponsors, and include each sponsor's name, link, logo, and order/position to be displayed on the webpage. 
* [Testimonials](https://github.com/hackforla/website/tree/gh-pages/_testimonials): Includes Mayor Garcetti's testimonial of HFLA's amazing work! :)


## Projects
### Structure of the Project Cards and Project Pages

1. View the [index.html](https://github.com/hackforla/website/blob/gh-pages/index.html) located in the root directory.
This is where all the sections (i.e. project cards, about, contact, etc.) of the home page are laid out. You'll see the following code:
    
    ![image](https://user-images.githubusercontent.com/49918375/82393021-2469ab00-99fa-11ea-88a9-7b3c4766d073.png)

    All the items listed after '{%- include ' are individual html files for each separate section, located in the '_includes' folder, which is standard in Jekyll. 

2. If you follow the link to [current-projects.html](https://github.com/hackforla/website/blob/gh-pages/_includes/current-projects.html), you'll see that it contains a looping structure for displaying the project cards. The projects are sorted based on the front matter (such as status, title, etc.) determined in each individual project's markdown file located in the '_projects' folder.

    a) The primary level of sorting places the projects that are "Active" first, followed by "Rebooting", "Completed", and "On-Hold", in this order.

    b) The secondary level of sorting is alphabetically by the projects' name, so projects are sorted alphabetically within each status group.
    For example, the ordering of projects would look like this: 

    1. 311-Data (Status: Active)
    2. Civic Tech Index (Status: Active)
    3. Write for All (Status: Active)
    4. Food Oasis (Status: Rebooting)

3. Front matter/information for each project is located in the [_projects](https://github.com/hackforla/website/tree/gh-pages/_projects) folder. This folder contains the markdown files for each project. To update status, location, leadership, links, recruiting, and other information - simply edit the front matter (the information between the  ```---```. This information will flow through to the project cards as well as the project pages. See the [Template of a project.md file](https://github.com/hackforla/website/wiki/Template-of-a-project.md-file) for more detail. 

4. To update logic, styling, and layout of ALL *project cards*, see the [project-card.html](https://github.com/hackforla/website/blob/gh-pages/_includes/project-card.html) in the _includes file. 

5. To update the logic, styling, and layout of ALL *project pages*, see [project.html](https://github.com/hackforla/website/blob/gh-pages/_layouts/project.html) layout in the _layout folder.

## Styling
*Section Under Construction*