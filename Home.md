# About

Double-E Foundation is not designed to be a parent theme. It is designed to be a starter theme - a base to add things to, remove things from, improve, mangle, etc to suit your needs. You can use it as a parent theme if you want, but if I make breaking changes and you try to update, well, I warned you! ;) 

# Getting Started

I use [Prepros](https://www.prepros.io) to compile and minify SASS and JavaScript. This could be easily removed and replaced by Gulp or similar if that's how you prefer to work. 

1. Rename the theme folder according to your project
2. Update Prepros config file with the project/theme name (not necessary if you prefer to set up Gulp or similar) and drag into Prepros
3. Do a find-and-replace on the whole theme folder to rename doublee_ functions to something relevant to your project
4. Open scss/style.scss and update the theme details
5. If using ACF Pro, a theme options page will be created; you may want to rename it or move its dashboard menu location in functions/setup/acf.php
6. Update theme screenshot
7. Update favicons (I use [this generator](http://favicon-generator.org))
8. Decide which menu format you want to use as your base
   - More detail to come here
9. Update theme fonts, colour variables etc
10. Compile SASS
11. Update loading icon and preloader background colour in header.php ([loading.io](http://loading.io) is a great place to find and customise loading icons)
11. Install and activate theme
12. Theme away!

(This section is a work in progress)