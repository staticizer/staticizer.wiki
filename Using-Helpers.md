Helpers as a concept are taken from [Handlebars](http://handlebarsjs.com/#helpers) without changes. That means that a helper is a globally registered function that you can use in any template file, no matter if the template corresponds to a page, a layout, or a component. Helper function is called with arguments that you explicitly pass it in the template, except that also it has an additional argument that contains some Handlebars-specific properties. It is usually referenced as `options` object.

### `set_title` helper example

Here is an example of how a helper is called from Handlebars template:

```handlebars
{{set_title "My Page"}}
```

In this example, we call a helper named `set_title` with a single argument that is a string literal `"My Page"`. The `set_title` helper is one of builtin helpers of staticizer itself. It modifies the variable `meta.title` of page data object, that is usually used by layouts to render webpage title. There are also some other useful helpers that come with staticizer.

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

## Keyword Arguments

## Writing a Helper