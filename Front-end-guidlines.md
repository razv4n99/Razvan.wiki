**Front end guidelines**
**HTML**

* Lazy loading and image optimization using a plugin such as [https://github.com/aFarkas/lazysizes](https://github.com/aFarkas/lazysizes)
* Use semantic, screen reader and keyboard accessible HTML
* Make sure all content belongs to a landmark element (<header>, <footer>, <nav>, <main>, etc)
* Provide <title>s that name the site and the specific page
* Make sure heading levels describe a logical section/subsection structure
* Ensure keyboard focus order is logical regarding visual layout
* Provide alternative text for images
* Use srcset to tailor images to devices and reduce bandwidth costs
* Provide clear, unambiguous focus styles
* Make sure data tables wider than their container can be scrolled horizontally
* Ensure the same content is available across different devices and platforms
* Languages - add the lang attribute to HTML the tag.
* Add favicon [https://realfavicongenerator.net/](https://realfavicongenerator.net/)
* Open Graph data to <head>
* Ensure HTML is valid [http://validator.w3.org/](http://validator.w3.org/)


# CSS

* Implement Critical CSS if possible on the homepage
* Fonts should be pre-fetched or pre-loaded
* We recommend using SASS, and follow [https://sass-guidelin.es/](https://sass-guidelin.es/)
* We recommend following BEM methodology for naming
* No vendor prefixes in Sass - autoprefixer should handle this
* Try to use classes only, and avoid the use of IDs in your CSS
* Avoid nesting selectors
* Avoid using !important
* Minify and remove unused/redundant code
* Don't forget to provide a print stylesheet
* Ensure CSS is valid [http://jigsaw.w3.org/css-validator/](http://jigsaw.w3.org/css-validator/)


# Javascript

* JS Files should be loaded towrads the bottom of the page rather than the top if possible to avoid render blocking
# * Think progressive enhancement: you should be able to navigate the site and access all content without javascript
# * Try to avoid jQuery and use vanilla javascript instead
# * Use the prefix 'js-' on classes or data- refs for JS hooks
# * Keep it modular
# * Minify and remove unused/redundant code

# Accessibility

* Aim for WCGAG AA where possible
* Support "pinch zoom" (remove user-scalable=no if present)
* Provide a skip links
* Make sure the purpose of a link is clearly described: "read more" vs. "read more about accessibility"
* If content is meant to be hidden, ensure it is properly hidden to all users
* Make sure controls within hidden content are not focusable
* Test accessibility with the axe extentsion [https://www.deque.com/axe/](https://www.deque.com/axe/)


# Other

* Test performance using Google's Lighthouse [https://developers.google.com/web/tools/lighthouse/](https://developers.google.com/web/tools/lighthouse/)
* Gulp over Grunt, and use Webpack for Javascript
* Make sure the following static pages exist and are styled:
* 404 page
* 500 page
* Maintenance page
* Ensure a dynamically generated sitemap exists (eg [https://www.superunion.com/sitemap.xml](https://www.superunion.com/sitemap.xml))
* Make sure there is a robots.txt