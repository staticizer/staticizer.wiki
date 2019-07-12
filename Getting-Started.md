> In Progress

## Introduction

Staticizer is a tool for building purely static websites. It can be useful when you just need a bunch of static pages, but they contain some repeating elements and you don't want to be copy-pasting the stuff all around, from one place to another whenever some little changes occur. Staticizer can help you with separating the *data* of your website from it's *layout*, and extracting the repeating *layout* parts into reusable *components*.

Staticizer is build on top of [webpack](https://webpack.js.org/). This means that you will get js bundling out-of-the-box, if you will need it. Moreover, the [webpack-dev-server](https://github.com/webpack/webpack-dev-server) is available for you to use! It will live-reload your webpage after you make changes to your layout or data.

For templating, staticizer utilizes [Handlebars](http://handlebarsjs.com/). If you are familiar with its syntax, next examples will be easier to catch, but if not - don't worry, every Handlebars-specific feature that is used in example code, will be explained.

This guide will lead you through the process of creating and configuring your project. It will start from a simple initial configuration that allows to build a static website. After this, it will cover main features of staticizer in more detailed way.

## Initializing the Project

To start with, we need to initialize a `package.json` in our project directory with `npm init`. After answering its questions, we should create an `src` directory with some content and a `staticizer.config.js` file in the project root. After this, your working tree should look something like this:

```
your-project/
    src/
        pages/
            index.hbs
        layouts/
            default.hbs
    package.json
    staticizer.config.js
```

Next, add a simple configuration into `staticizer.config.js`:

```js
module.exports = {
    mode: 'development' // mode option for webpack
};
```

And fill Handlebars templates with the following:

- `src/pages/index.hbs`:

```handlebars
{{set_title "Home"}}
<p>Hello, Staticizer!</p>
```

> Here we define a simple HTML part that will become a body of a webpage. It's first line is a Handlebars-specific directive. In simple, it sets page title to value `"Home"`.
>
> More detailed explanation: staticizer comes with a bunch of built-in Handlebars `helpers` (functions that can be run inside a Handlebars template). This helper is named `set_title`, and it modifies page **data object** setting its title to be the first argument we pass it, namely `"Home"` in this case.

- `/src/layouts/default.hbs`:

```handlebars
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>{{meta.title}}{{!-- This is the place affected by set_title --}}</title>
    {{css_bundle}}
</head>
<body>
    {{{body}}}{{!-- page body will be inserted here --}}

    {{js_bundle}}
</body>
</html>
```

> This is the default page layout: it will wrap the content of all pages (until it is explicitly overriden). Here you can see usage of the page **data object** (that `{{meta.title}}` part). Remember the `set_title` call from `index.hbs`? It changes exactly this property, so "Home" will be rendered at the place. The `{{{body}}}` part is the place where content rendered from `index.hbs` will be inserted. Other two Handlebars entries will be covered later in the guide.

The next step to your first website with staticizer is to [install it](https://github.com/staticizer/staticizer/wiki/Installation).
