* The following instructions are for the project files in `_projects` and use [Liquid template language](https://shopify.github.io/liquid/) and [Jekyll](https://jekyllrb.com/). 
* We will be using code snippets from this [example](https://github.com/hackforla/website/blob/2028efe03a4539f6f493bc47945783d0cbd8baaf/pages/program-areas.html). It is recommended to view the code snippets in the context of the code in order to understand it better.

1) Create a variable with a relative pathname using Jekyll's `slug` attribute [1] and using Liquid's `prepend` to prepend "../projects/" [2]. `Slug` uses the filename of a document and `any character except numbers and letters is replaced as [a] hyphen` in the filename [1].
  - From the example, see line 45: `{% assign project_relative_path = project.slug | prepend: "../projects/" %}`
2) Use the relative pathname variable for the `href`.
  - From the example, see line 48: `<a class="project-card-mini-title" href="{{ project_relative_path }}">{{project.title}}</a>`

References
[1] https://jekyllrb.com/docs/permalinks/#placeholders
[2] https://shopify.github.io/liquid/filters/prepend/