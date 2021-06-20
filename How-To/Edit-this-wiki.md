## Tips for editing this wiki

### Clone the wiki to your local machine

Like the HfLA website, this wiki is itself a repo. You can use git and vscode (or your favorite text editor) to edit it much more efficiently than editing with the WYSIWYG editor on github.

The repo URL is on the bottom or bottom right of every wiki page (depending on your screen size). 

You can preview the wiki on your local machine by running [gollum](https://github.com/gollum/gollum) on Docker, just like how you run Jekyll to generate the website locally. 

Use the --ref [BRANCH] option with gollum to serve a branch other than master.
Browse to http://localhost:4567


### Use the subdirectories to categorize new articles

The subdirectories in this wiki provide an additional layer of organization to help people scan and find the articles they need.

Subdirectories are only visible if you clone.

#### Store images in the images directory

They're happier together.

### Use and maintain the Sidebar 

The wiki sidebar reflects the subdirectory organization on the front end. If you write a new article, make sure that it appears in the right category in the sidebar.

*(If nobody has programmed a Git Action for this yet)* you can programmatically update/generate a new Sidebar from the directory structure using [github-wiki-sidebar](https://github.com/adriantanasa/github-wiki-sidebar).


**External Resources**
- [Github Docs: Using Wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis)
- [A Github Wiki How-To](https://gist.github.com/subfuzion/0d3f19c4f780a7d75ba2)
- [Gollum](https://github.com/gollum/gollum) (The base for Git wikis)