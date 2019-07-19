Helpers as a concept are taken from [Handlebars](http://handlebarsjs.com/#helpers) without changes. That means that a helper is a globally registered function that you can use in any template file, no matter if the template corresponds to a page, a layout, or a component. Helper function is called with arguments that you explicitly pass it in the template, except that also it has an additional argument that contains some Handlebars-specific properties. It is usually referenced as `options` object.

### `set_title` helper example

Here is an example of how a helper is called from Handlebars template:

```handlebars
{{set_title "My Page"}}
```

In this example, we call a helper named `set_title` with a single argument that is a string literal `"My Page"`. You can pass a helper either a string literal, or a number literal, or a `true`/`false`, or a variable of a page data object. Object and array literals are not available, but you will see later how it can be fixed.

The `set_title` helper is one of builtin helpers of staticizer itself. It modifies the variable `meta.title` of page data object, that is usually used by layouts to render webpage title. There are also some other useful helpers that come with staticizer.

## Builtin Helpers

### `set_layout`

The `set_layout` helper acts very similar to `set_title` except that it updates `context.layout` data property. This property is responsible for storing layout name that will be used to wrap the current page. It can be called like this:

```handlebars
{{set_layout "custom"}}{{!-- will set src/layouts/custom.hbs as a current layout --}}
```

### `join`

Unlike previous helpers that were used to modify page data object, this one is used to calculate a value out of its arguments and does not affect data object. The value it returns is inserted into the place where we have called it. Indeed, almost all builtin helpers act this non-mutating way.

So the `join` helper is an equivalent of `Array.prototype.join` function that can be used inside a template. For example, imagine that you have the following data object for your page:

```js
{
    meta: {
        title: 'Page title',
        keywords: ['staticizer', 'static site generator', 'generator']
    }
}
```

And we need to render that `meta.keywords` array in a way that is used in `<meta name="keywords">`. This is how it can be done in a template:

```handlebars
<head>
<title>{{meta.title}}</title>
<meta name="keywords" content="{{join meta.keywords ", "}}" />
</head>
```

As you can see, this helper accepts two arguments: the first is an array of strings that we need to join, and the second is a separator string. The latter can also be omitted, that will result in usage of default `','` string for joining. Indeed, this helper directly calls `.join` method on its first argument and feeds it with the second one, returning the result.

### `json`

This helper is a way to call `JSON.stringify` inside a template. It accepts the only argument - a value to stringify.

### `array`

This helper allows to create an array literal inside the template (it's not possible otherwise). It accepts an infinite number of arguments that are converted into resulting array.

Obviously there is no sense in returning an array into a template. The result of `array` helper is meant to be passed to another helper. Here is an example of how Handlebars allows to do this:

```handlebars
{{json (array "a" "b" "c")}}
```

The equal record for this in pure JS is `JSON.stringify(['a', 'b', 'c'])`. So this snippet will output `["a","b","c"]`.

## Keyword Arguments

Keyword arguments for helpers is another Handlebars feature. It allows to pass arguments bound with their names, so their order will not matter. Here is an example of how they can be used with `join` helper described above:

```handlebars
{{join arr=meta.keywords sep=","}}
{{join sep="," arr=meta.keywords}} {{!-- this renders into the same --}}
```

The `join` helper can accept its arguments also in this keyword manner, `arr` for the array and `sep` for the separator. But there are some helpers that accept some of their arguments (or all of them) only as keyword arguments.

### `object`

An example of such a helper is the `object` helper that acts similar as the `array` helper but for objects. Take a look at the following example:

```handlebars
{{json (object text="Text" n=5)}}
```

This will render a value `{"text":"Text","n":5}`.

**Hint**: You also can obtain arbitrary deep nested structures with these two helpers using the same trick with parentheses, e.g. `{{json (object a=(array 1 2 (object b=3 c=4)) d=false)}}`.

You can find a full list of builtin helpers in [the corresponding API section](https://github.com/staticizer/staticizer/wiki/Built-In-Helpers).

## Writing a Helper

There are some handy builtin helpers that come with staticizer, but under some circumstances you will find that they are not enough. Staticizer allows you to write your own helpers and automatically registers them for you. All you need to do is to place a JS file under `src/helpers` directory.

Let's consider an example of portfolio website we covered in [previous section](https://github.com/staticizer/staticizer/wiki/Pages-and-Layouts#pages). Imagine that we have an array of objects that describe our portfolio items, like this:

```js
{
    portfolio: [
        { id: 1, title: 'Item #1', description: '...' },
        { id: 2, title: 'Item #2', description: '...' }
    ]
}
```

Also let's assume that this object is a part of our page data object. And at some point we find that we need to retrieve a portfolio item by its `id` value to render specific item at page `/portfolio/1`. This is the place when we need to write our own helper.

To begin with, let's create a file `src/helpers/find_portfolio_item.js`. It's name will become the name for our helper. This file will contain the only function that should be exported as a default. It can be defined as follows:

```js
module.exports = function find_portfolio_item(...args) {
    const options = args.pop();
    const { id } = options.hash; // keyword argument id
    const { portfolio } = options.data.root; // access our page data object
    return portfolio.find(item => item.id === id); // find portfolio item by id and return it
}
```

In the function body, we retrieve an `id` keyword argument and `portfolio` array from our page data object, perform the search and just return the result. Now we can use the helper like this:

```handlebars
{{#with (find_portfolio_item id=1)}}
  <h2>{{title}}</h2>
  <p>{{description}}</p>
{{/with}}
```

The `with` here is another Handlebars feature (actually, it's a Handlebars builtin helper). You can read more about it [in official docs](http://handlebarsjs.com/builtin_helpers.html#with).

---

Next part of the guide covers how to use some builtin helpers to [bundle assets](https://github.com/staticizer/staticizer/wiki/Bundling-Assets) with webpack.