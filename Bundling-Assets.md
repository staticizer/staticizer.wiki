A webpage of your future site will probably contain some styles and scripts. It's known that bundling all scripts together and all styles together in single files can help with page performance. If you minimize those files, it will be even better. We all know that webpack can to these things, and so staticizer that is built on top of it can do it too! Let's figure out how it can be done.

## `bundle` helper

Staticizer has a builtin helper named `bundle`. It allows you to specify a filename from `src/assets/` directory to be included into webpack bundle. Indeed it doesn't matter if the file is a `.js`, `.css` or any other one. Staticizer configures webpack to automatically load `.js` and `.css` files and extract all styles into stylesheets using [mini-css-extract-plugin](https://github.com/webpack-contrib/mini-css-extract-plugin). You can also add a loader for any file type you want and use `bundle` with it.

This helper actually does not do any magic stuff but adds an entry into `context.bundleEntries` variable of page data object. This variable is a hash, meaning that if you will call `bundle` with the same filename twice, it will bundle its single copy. After the page is rendered, all entries of the hash are transformed to a list of `require` calls with appropriate filenames. Then webpack picks up this list and processes it with its usual means, that results into all included files to be transformed and then bundled up together to a `.js` file (or may be with some more outcomes like stylesheet files).

## Example

...

---

If you want to use some css preprocessors like stylus, less, scss or others, or babel, typescript and so on for scripts, you can do this using [asset pipelines](https://github.com/staticizer/staticizer/wiki/CSS-Preprocessors-and-JS-Transpilers) that are just a simple staticizer abstraction over the ways they are normally used with webpack.

An ability to bundle a script or stylesheet everywhere from the layout and protection from bundling multiple copies of a script comes very handy when slicing down the page into a set of [components](https://github.com/staticizer/staticizer/wiki/Creating-a-Component).