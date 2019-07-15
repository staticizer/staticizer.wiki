## Pages

The main goal of staticizer is to build up a static website out of *pages* (or, more precisely, *page templates*). They are `.hbs` template files located under `src/pages/` directory, and they are mapped into corresponding `.html` files in `dist/` directory. Let's cover this in a simple example.

Let's assume that we need to build a simple portfolio website. It should contain a home page, a contacts page and portfolio-related pages: main page at `/portfolio` that has a list of all of your works, and a single page for every portfolio item (#1 and #2 in this example). So, what you need to achieve is the following site structure:

```
/
  index.html
  contact.html
  portfolio/
    index.html
    1.html
    2.html
```

To reproduce this hierarchy, you simply need to copy it under the `pages` directory like this:


```
src/pages/
  index.hbs
  contact.hbs
  portfolio/
    index.hbs
    1.hbs
    2.hbs
```

This structure will be kept and mapped to the `dist/` folder, resulting in the same file tree, but with template files replaced by generated webpages.

But what staticizer does is not only feeding your page template to Handlebars and then saving the result into corresponding file. After the page body is rendered, it is *wrapped* into an appropriate *layout*.

## Layouts

A *layout* is another `.hbs` template file. All layouts are located under the `src/layouts/` directory. You can explicitly specify what layout to use for every page, but if you don't do that, the `default.hbs` layout will be used.

Layouts should be used to place parts of html markup that should be placed before and after every page content. A good example is extracting `html` and `head` tags into layout so you will not need to write them again and again in every single page template.

Indeed, a layout template has pretty much the same features that a page template has: it can use variables, helpers and components. But beside these, a layout has a special variable called `body`. This variable contains the rendered content of a page. An important notice here is that the page template is fully rendered **before** the layout template starts rendering. We will show later why it's important.

For now, let's consider a simple example of what `src/layouts/default.hbs` may contain:

```handlebars
<!DOCTYPE html>
<html>
<head><title>{{meta.title}}</title></head>
<body>
    {{{body}}}
</body>
</html>
```

Please note that we have surrounded the `body` variable with *triple brackets*. This is because the variable contains some html markup. If we used regular `{{body}}` variant, it would result into page body being *html-escaped* by Handlebars engine. You can try it out with the first example we have made in this guide.

You can also notice that we use `meta.title` variable here. It is used to store page title and may be altered when rendering a page body. You can see that it is used *before* we use the page body; however, as we mentioned before, the page body is fully rendered before the layout template starts to render; thus if we change this variable inside page template, it will have its new value when rendering the layout. The same principle affects all variables that are modified during the render.

But how do we modify a variable inside a template? And how can we change a layout for a particular page? The answer is the same: we should use [helpers](https://github.com/staticizer/staticizer/wiki/Using-Helpers).