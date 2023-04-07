This is a record in the [Decision Records on Solutions Adopted](https://github.com/hackforla/website/wiki/Decision-Records-on-Solutions-Adopted).

#### Issue

[Issue #3975 - Fix Hack for LA Website Header and Nav Menu at Fractional Viewport Widths](https://github.com/hackforla/website/issues/3975)

#### Problem Statement

Hack for LA Website’s Device Width Breakpoints in _layout.scss do not currently account for fractional viewport widths (e.g. 767.33px). If a user’s browser is displaying the Hack for LA website at a fractional width, HTML and CSS elements on the website may not behave as intended. 

#### Potential Solution

* Immediate Solution
  * The immediate solution involves implementing fractional breakpoint widths similar to how Bootstrap has theirs. Doing so would require updating the subtraction value from an integer to a decimal number (e.g. “-1” to “-.02”) for all SASS variables containing “$bp-below-” in their name in _layout.scss. This would provide a temporary work-around for the issue until we can use range context queries when the Media Queries Level 4 specifications are standardized by W3C OR when there is sufficient adoption of the range context query specification prior to W3C standardization by most/all major browser vendors and relevant dependencies (e.g. SASS) used on the website. 

* Future Solution
  * The future solution involves replacing the device width media features in _layout.scss with range context queries as described in the Media Queries Level 4 specification. Instead of using the “min-/max- width” media features, to determine device width breakpoints, mathematical comparison operators (e.g. “<” or “>=”) will be used instead to indicate device width ranges. This solution should be implemented once one of the two conditions are met:
    * the Media Queries Level 4 specification is standardized by W3C 
    * there is sufficient adoption of the range context query specification prior to W3C standardization by most/all browsers, relevant dependencies (e.g. SASS) used on the website, and browser versions that support the specification by users (i.e. is the user using the latest version(s) of a browser that implements the specification). 

  * Note 1: Per the link below, most browsers at the time of writing this decision record have implemented the range context queries with Safari being the last major browser to implement it in version 16.4 on 27MAR2023. That being said, adoption of the latest version of the browser is not there yet so implementing it now may cause issues for users who visit the website using Safari.
https://caniuse.com/?search=media-queries

  * Note 2: SASS has added support for the Media Queries Level 4 specification. There shouldn’t be any conflicts with SASS if we decide to implement it ahead of time.
https://sass-lang.com/documentation/breaking-changes/media-logic 
Liquid?


#### Feasibility Determination

The immediate solution is feasible and currently implemented by Bootstrap. Implementing the solution for the website only requires changing the subtraction value from an integer to a decimal number (e.g. “-1” to “-.02”). The challenging part is verifying and testing all pages on the website to ensure the potential solution does not cause any unintended side effects.
