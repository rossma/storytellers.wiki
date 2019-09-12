# Docs
## API
http://epubjs.org/documentation/0.3/

## README
https://github.com/futurepress/epub.js/blob/master/README.md

## Epubjs API
https://github.com/futurepress/epub.js/blob/master/documentation/md/API.md

## Updating to 0.3 from 0.2
https://github.com/futurepress/epub.js/wiki/Updating-to-v0.3-from-v0.2

## Official examples
https://github.com/futurepress/epub.js/tree/master/examples

# nuxt.config.js
Because in utils/constant referencing windows I need to set this, more here: 
https://github.com/webpack/webpack/issues/6642

config.output.globalObject = 'this'

...ok I use windows.epub but now I want to remove this...do I still need this above? I don't see a utils/constant

# EpubContainer.vue
## ES6 modules
Delete this ref...I don't know what it points to:
// https://github.com/futurepress/epub.js/tree/v0.3/libs

Replace this:
import Epub from 'epubjs/lib/index'
With:
import { Book, Rendition } from "epubjs";

Add the following
let book = new Book("url/to/book/package.opf")
let rendition = new Rendition(book, {
          width: '100%',
          height: 600,
          spread: 'always'
        })
rendition.attachTo('viewer')

## book.ready
Add a log in 
book.ready.then((book) => {

also promise has book above there

## Rendition
For some reason all rendition are inside book.ready...move this out?

rendition.on("rendered", function(section) {
	console.log(section)
});

rendition.on("layout", function(layout) {
	console.log(layout.spread)
});

rendition.on("relocated", function(location) {
	console.log(location.start.cfi)
});

rendition.on("resize", function(width, height) {
	console.log("Resized to:", width, height)
});


# Height+Width

Try setting to 100%
var rendition = book.renderTo("viewer", {
  width: "100%",
  height: "100%"
});

# Display
rendition.display(3); // Display the 3rd Spine item

# view : iframe vs inline
By Default the ebook is rendered inside an iframe, i.e. view: 'iframe'. To render it inline you need to do the following:
import InlineView from 'epubjs/lib/managers/views/inline'
new Rendition(book, {view: InlineView}) 

This worked for me but when I clicked on the left nav then suddenly all the book elements were removed from the dom.

# Themes
## Custom theme
https://github.com/futurepress/epub.js/issues/452
> Added a Themes class to handle setting the styles which you can access at rendition.themes

> You can register themes

> rendition.themes.register({
>    "dark" : "themes.css",
>     "light" : "themes.css",
>     "tan" : "themes_tan.css"
> });
> Then apply the theme you want to use:

> rendition.themes.apply("tan");
> Or set font size or other css directly

> rendition.themes.fontSize("140%");
> rendition.themes.override("color", "purple");
> Example usage is here: https://github.com/futurepress/epub.js/blob/v0.3/examples/themes.html

# Hooks
https://github.com/futurepress/epub.js/blob/master/examples/hooks.html

