## Core

We use Handlebars for templating, PostgreSQL for data, and Node/Express for our back-end. We are moving away from frameworks, builders, compilers, minifiers, as much as reasonably possible.

* [Handlebars Docs](http://handlebarsjs.com/)
* [PostgreSQL 9.6](https://www.postgresql.org/docs/9.6/index.html)
* Doc search superpower: `mdn.io/[your search terms here` will jump to the (usually) relevant Mozilla Developer Network page. Behind the scenes it does a Google search of MDN and then loads the first result.

## Components

Potentially helpful for developing the editing components. None of this is set in stone, but good to have a shared basis for discussion.

* [Native form elements](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/The_native_form_widgets#Drop-down_content) Where we want to start from, and rely on as closely as we can.
* [Styling file upload inputs](https://tympanus.net/codrops/2015/09/15/styling-customizing-file-inputs-smart-way/)
* [ProseMirror](http://prosemirror.net/) looks like a good tool for the requirements of our rich text edit widget. Specifically, it can be extended to support footnotes/endnotes. Open questions include how it saves documents and how it will interact with our existing documents.
* [Customizing radio buttons without compromising accessibility](https://www.chenhuijing.com/blog/customise-radios-without-compromising-accessibility/)
* [Awesomeplete](http://leaverou.github.io/awesomplete/) Autocomplete widget, may or may not be able to do what we need as far as multi-select, ordering. Worth a look.

## Tools

* [HTML5 Validator](https://html5.validator.nu/)
* [CSS Validator](http://jigsaw.w3.org/css-validator/#validate_by_uri+with_options)
* [Bliss](https://blissfuljs.com/) If you find yourself missing jQuery, have a look at Bliss.
* [Prefix-free](http://leaverou.github.io/prefixfree/) Rather than burdening our stylesheets with every possible CSS prefix, this small JS file dynamically rewrites CSS to only include needed prefixes.
* [Coding Colors Easily Using CSS3 hsl() Notation](http://www.useragentman.com/blog/2010/08/28/coding-colors-easily-using-css3-hsl-notation/)
* [HTML5 Security Cheatsheet](http://heideri.ch/jso/#html5) How to avoid leaking users' personal information
* [HTML5 Peeks, Pokes, and Pointers](http://diveintohtml5.info/peeks-pokes-and-pointers.html)
* [Microformats](http://microformats.org/) Microformats can be great for semantically marking up data that has no specific tag or is more complex than one tag: people, events, etc.
* [HEAD](https://github.com/joshbuchea/HEAD) A list of everything that can go in the `<head>` of a page

## Object Models

For day-to-day work, looking at what is returned by adding `?returns=json` to a URL is probably good enough, but it there are questions about what is actually specified vs. what is implemented, the core data design docs are here:

* [Cases data model](https://docs.google.com/spreadsheets/d/1zAkNVa-mjMsMqtIrjYL-j96fP4LTGOTFjs668WwxxRI/edit#gid=1721919336)


## Philosophy

More detail about our development goals:

* [Progressive Enhancement](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)
* [You Might Not Need JavaScript](http://youmightnotneedjs.com/)
* [HTML APIs: What They Are And How To Design A Good One](https://www.smashingmagazine.com/2017/02/designing-html-apis/)
* [URL Design](https://web.archive.org/web/20180314081550/http://warpspire.com:80/posts/url-design) Ironically this is an archive.org link because the original URL is broken.
* [What Screens Want](https://frankchimero.com/writing/what-screens-want/) Long, but good
* [Everything Easy is Hard Again](https://frankchimero.com/writing/everything-easy-is-hard-again/) Also long, also good, sums up what we're trying to achieve with this refactor.
* [Coding sites with your bare hands](https://medium.com/@mattholt/its-2019-and-i-still-make-websites-with-my-bare-hands-73d4eec6b7)

Fun:

* [Laws of UX](https://lawsofux.com/)
* [Periodic Table of HTML Elements](https://www.madebymike.com.au/demos/html5-periodic-table/)
* [Tufte CSS](https://edwardtufte.github.io/tufte-css/)

Stop all the things:

* [Stop using LocalStorage](https://www.rdegges.com/2018/please-stop-using-local-storage/)
* [Stop using Grunt](http://www.ctomczyk.pl/why-i-switched-to-only-nodejs-npm-and-stopped-using-grunt/767/?utm_source=nodeweekly&utm_medium=email)
* [Stop using device breakpoints](https://medium.com/simple-human/stop-using-device-breakpoints-b11a87e2625c)
* [Stop writing code](https://beyondtellerrand.com/events/berlin-2016/speakers/heydon-pickering) Includes a really good bit about "don't use ARIA" if you scroll down.
* [Don't use ARIA](https://www.w3.org/TR/wai-aria-practices/#read_me_first) It really is the first rule of ARIA, but in the Authoring Guidelines, not specificially the spec.
* [Stop using git](https://www.youtube.com/watch?v=o4PFDKIc2fs) Video
