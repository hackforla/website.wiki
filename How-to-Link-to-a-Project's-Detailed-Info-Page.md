The following instructions are for the project files in `_projects` and use [Liquid template language](https://shopify.github.io/liquid/) and [Jekyll](https://jekyllrb.com/). We will be using code snippets from this [example](https://github.com/hackforla/website/blob/2028efe03a4539f6f493bc47945783d0cbd8baaf/pages/program-areas.html).

1) Create a variable with a relative pathname using `slug` and prepending "../projects/". `Slug` uses the filename of a document and `any character except numbers and letters is replaced as [a] hyphen` in the filename [https://jekyllrb.com/docs/permalinks/#placeholders].
2) 


Example: 


Create a variable 
                {% assign project_relative_path = project.slug | prepend: "../projects/" %}
                <li class="project-card-mini inline-list" id="{{project.identification}}">
                    <img class="project-card-mini-image" src="{{project.image}}" alt="{{project.image_alt}}" />
                    <a class="project-card-mini-title" href="{{ project_relative_path }}">{{project.title}}</a>



  - Created a new variable `project_relative_path` which was set as the filename of the project using Jekyll's [.slug](https://jekyllrb.com/docs/permalinks/#placeholders) attribute, using a filter to prepend it by "../projects/". 
  - Replaced the existing `<a>` element's href property of the `<li class='project-card-mini'>` element with the new variable. 