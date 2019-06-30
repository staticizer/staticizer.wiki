> In Progress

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

> index.hbs

```handlebars
{{set_title "Home"}}
<p>Hello, Staticizer!</p>
```

> default.hbs

```handlebars
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>{{meta.title}}</title>
    {{css_bundle}}
</head>
<body>
    {{{body}}}

    {{js_bundle}}
</body>
</html>
```
