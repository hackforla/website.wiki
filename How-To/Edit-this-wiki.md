## Tips for editing this wiki

For minor edits, you can easily use the github editor. For large scale edits (like reorganizations), try the following tips:

### Clone the wiki to your local machine

Like the HfLA website, this wiki is itself a repo. You can use git and vscode (or your favorite text editor) to edit it much more efficiently than editing with the WYSIWYG editor on github.

The repo URL is on the bottom or bottom right of every wiki page (depending on your screen size). 

<<<<<<< HEAD
You can preview the wiki on your local machine by running [gollum](https://github.com/gollum/gollum) on Docker, just like how you run Jekyll to generate the website locally. 

Use the --ref [BRANCH] option with gollum to serve a branch other than master.
Browse to http://localhost:4567
=======
### Use gollum to serve the wiki on your local machine

You can preview the wiki on your local machine by running [gollum](https://github.com/gollum/gollum) on Docker, just like how you run Jekyll to generate the website locally. 

- Use the option flag `--ref [BRANCH]` to serve a branch other than master
- Note that changes must be committed to be served, and there is no live-update option
  - Use 'git commit --amend --no-edit` if you're making minor edits and want to stuff them into your last commit
- The wiki is served at http://localhost:4567/
>>>>>>> reorg


### Use the subdirectories to categorize new articles

The subdirectories in this wiki provide an additional layer of organization to help people scan and find the articles they need.

Try to use relative URLs to link between wiki pages.

#### Store images in the images directory

They're happier together.

### Use and maintain the Sidebar 

The wiki sidebar reflects the subdirectory organization on the front end. If you write a new article, make sure that it appears in the right category in the sidebar.


**External Resources**
- [Github Docs: Using Wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis)
- [A Github Wiki How-To](https://gist.github.com/subfuzion/0d3f19c4f780a7d75ba2)
- [Gollum](https://github.com/gollum/gollum) (The base for Git wikis)