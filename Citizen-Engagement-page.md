# Citizen Engagement

### Purpose of page
* Allow volunteers to find projects based on the program area(s) they are interested in

### Technical details
* URL: https://www.hackforla.org/citizen-engagement
* GitHub locations (includes any relevant html, css, yml, md, js files)
  <!-- Format of links: [directory(s) and page](https://github.com/hackforla/website/blob/gh-pages/[directory(s) and page]) -->
  * [pages/citizen-engagement.html](https://github.com/hackforla/website/blob/gh-pages/pages/citizen-engagement.html): Current HTML file for the Citizen Engagement page 
  * [_includes/citizen-engagement-cards.html](https://github.com/hackforla/website/blob/gh-pages/_includes/citizen-engagement-cards.html): HTML file that provides the layout/format for each card on the Citizen Engagement page
  * [_sass/components/_citizen_engagement.scss](https://github.com/hackforla/website/blob/gh-pages/_sass/components/_citizen_engagement.scss): Current SCSS file for the Citizen Engagement page
  * [assets/js/citizen-engagement.js](https://github.com/hackforla/website/blob/gh-pages/assets/js/citizen-engagement.js)
  * [_projects](https://github.com/hackforla/website/tree/gh-pages/_projects): The directory for each project's Markdown file, which contains 
    * `program-area` field that designates which program area page a project should be on. For the Citizen Engagement page, only projects with
      ```
      program-area:
        - Citizen Engagement 
      ```
      and `visible: true` in their Markdown file are displayed on the Citizen Engagement webpage
    * program area detailed info (`problem`, `solution`, `impact`, `sdg`, `card-image-src`, `card-image-alt`, `sdg-image-src`, `sdg-image-alt`) that is displayed as Problem, Solution, Impact, and Sustainable Development Goal on the Citizen Engagement webpage. (**Note:** Not all of the projects have this information yet.)
* Wiki Architecture references (includes links to details about reusable components)
* Figma pages 
  * [Current Pages](https://www.figma.com/file/0RRPy1Ph7HafI3qOITg0Mr/Hack-for-LA-Website?node-id=3464%3A0)
  * 
* Issue Label:  ```P-Feature: Citizen Engagement```
  * [In Issues Tab](https://github.com/hackforla/website/issues?q=is%3Aopen+is%3Aissue+label%3A%22P-Feature%3A+Citizen+Engagement%22)
  * [On Project Board](https://github.com/hackforla/website/projects/7?card_filter_query=label%3A%22p-feature%3A+citizen+engagement%22)

### Content (sections and features)
* Current Projects

### Page screenshot (current version)
* Date Updated: 2022-12-01

* <details>

    <summary>Expand to see desktop view at 1440px width</summary>
    <img src="https://user-images.githubusercontent.com/31293603/205004409-a5141f1d-949c-43ae-a55a-a8a71886eeb1.png" alt="">

  </details>

* <details>
    <summary>Expand to see mobile view at 375px width with all cards collapsed</summary>
    <img src="https://user-images.githubusercontent.com/31293603/205004450-6bcf21fc-93d3-4820-a5d9-5544f01f9506.png" alt="">

  </details>

* <details>
    <summary>Expand to see mobile view at 375px width with one card expanded</summary>
    <img src="https://user-images.githubusercontent.com/31293603/205004475-9f3ac36e-d6de-40b3-b9b3-0ef6634f306a.png" alt="">

  </details>