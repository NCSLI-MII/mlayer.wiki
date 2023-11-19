The Mlayer wiki has information related to the MLayer website

### Theme
The theme used is called "Documentation". There is a live site, which serves as [documentation](https://idratherbewriting.com/documentation-theme-jekyll/) for using the theme. The theme iself is available on [github](https://github.com/tomjoht/documentation-theme-jekyll.git).

The theme uses Jekyll's Liquid template language ([see](https://jekyllrb.com/docs/liquid/)). 

### Math support
In `_config.yml`, add the following lines ([from](http://webdocs.cs.ualberta.ca/~zichen2/blog/coding/setup/2019/02/17/how-to-add-mathjax-support-to-jekyll.html))
```
# Build settings
markdown: kramdown
```
Add these lines to `_includes/head.html`
```
<!-- for mathjax support -->
{% if page.usemathjax %}
   <script type="text/x-mathjax-config">
     MathJax.Hub.Config({
       TeX: { equationNumbers: { autoNumber: "AMS" } }
     });
   </script>
   <script type="text/javascript" async src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML"></script>
{% endif %}
```
Create a file named `mathjax.html` in the `_include` directory as follows (from part 3 in [tutorial](https://jojozhuang.github.io/tutorial/jekyll-math-symbols-with-mathjax/)). (Note the inclusion of STIX fonts enables the `\\llbracket`) and `\\rrbracket` symbol definitions. The `xr`, `as`, `dm` and `va` macros are used for M-layer notation.)
```
<script type="text/x-mathjax-config">
  MathJax.Hub.Config({
    "HTML-CSS": {
      preferredFont: "STIX"
    },
    TeX: {
      equationNumbers: {
        autoNumber: "AMS"
      },
      Augment: {
          Definitions: {
            delimiter: { 
                '\\llbracket': '27E6', 
                '\\rrbracket': '27E7' 
            }
          }
      },
      Macros: {
        xr : ['{ \\llbracket #1 \\rrbracket }', 1],
        as : ['{ \\langle #1 \\rangle }', 1],
        dm : ['{ [ #1 ] }', 1],
        va : ['{ \\{ #1 \\} }', 1]
      }
    },
    tex2jax: {
      inlineMath: [ ['$','$'], ['\\(', '\\)'] ],
      displayMath: [ ['$$','$$'], ['\\[', '\\]'] ],
      processEscapes: true,
    }
  });
</script>
<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML"></script>
```
Update file `_include/head.html`, include the above template file.
```
{% if page.mathjax %}
  {% include mathjax.html %}
{% endif %}
```
In order to use the math formula in markdown page, it must have a variable `mathjax` which is set to `true`. 
For example, 
```
---
layout: tutorial
title: "Using MathJax in Jekyll"
date: 2018-07-10
tags: [MathJax, Mathematic]
mathjax: true
---
```

On the top of the posts that you’d like to add mathjax support (it’s called the YAML ‘‘front matter’’) , add the following line:
```
usemathjax: true
```

Note the following:
* The inline formula is between `$ ... $`.
* The display formula is between `$$ ... $$` or `\[` and `\]` (however, `$$` is fickle and both forms seem to need a leading escape `\`).
* You can use the math envrionment directly, for example, `\begin{equation}...\end{equation}` or `\begin{align}...\end{align}`.
* Whenever in the inline math or display math, the star character `*` must be escaped.
* In the multi-lines display math, the line break symbol double-backslash `\\` should be escaped, i.e., use four backslash `\\\\`.

### Running on `localhost`
The command to serve the site locally is 
```
bundle exec jekyll serve
```
Open a command window in the root folder of the site and run the `bundle` command. Then point the browser to the localhost indicated.