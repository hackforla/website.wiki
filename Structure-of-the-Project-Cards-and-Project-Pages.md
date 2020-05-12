# Structure of the Project Cards and Project Pages

If you are unfamiliar or new to Jekyll, please see the walk-through for editing projects and project cards below.

1. View the [index.html](https://github.com/hackforla/website/blob/gh-pages/index.html) located in the root directory.
This is where all the sections (i.e. project cards, about, contact, etc.) of the home page are laid out. 
You'll see the following code: 

    ```{%- include current-projects.html -%}```

    All the items listed after '{%- include ' are individual html files for each separate section, located in the '_includes' folder, which is standard in Jekyll. 

    Note: You'll also notice there is this condition: 

    ``` {% assign remote-only = 'true' %} ```

    This is here to filter between two views - one displaying Hack Nights (when we do have in-person meetings), and one without (to accomodate for working remotely due to Covid-19). 

2. If you follow the link to [current-projects.html](https://github.com/hackforla/website/blob/gh-pages/_includes/current-projects.html), you'll see that it contains a looping structure for displaying the project cards. The projects are sorted based on the front matter (such as status, title, etc.) determined in each individual project's markdown file located in the '_projects' folder.

    a) The primary level of sorting places the projects that are "Active" first, followed by "Rebooting", "Completed", and "On-Hold", in this order.

    b) The secondary level of sorting is alphabetically by the projects' name, so projects are sorted alphabetically within each status group.
    For example, the ordering of projects would look like this: 

    1. 311-Data (Status: Active)
    2. Civic Tech Index (Status: Active)
    3. Write for All (Status: Active)
    4. Food Oasis (Status: Rebooting)

3. Front matter/information for each project is located in the [_projects](https://github.com/hackforla/website/tree/gh-pages/_projects) folder. This folder contains the markdown files for each project. To update status, location, leadership, images, links, recruiting, and other information - simply edit the front matter (the information between the  ```  --- ```). This information will flow through to the project cards as well as the project pages.

4. To update the logic, styling, and layout of ALL *project cards*, see [project-card.html](https://github.com/hackforla/website/blob/gh-pages/_includes/project-card.html) in the _includes file. 

5. To update the logic, styling, and layout of ALL *project pages*, see the [project.html](https://github.com/hackforla/website/blob/gh-pages/_layouts/project.html) layout in the _layout folder.
