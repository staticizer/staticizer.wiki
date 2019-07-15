There are 5 main concepts that staticizer operates. They are:

- Pages - literally webpages that are generated for your website;
- Layouts - wrappers for pages that contain common content, like html doctype definition, etc.;
- Helpers - functions that can be used inside templates (the concept is taken from Handlebars);
- Components - reusable layout fragments that may be parameterized;
- Assets - client-side styles and scripts that are bundled with webpack and inserted into the webpages.

Also staticizer introduces some ideas that help implement more specific features for your site, like dynamics.

Let's start with the very basics of [pages and layouts](https://github.com/staticizer/staticizer/wiki/Pages-and-Layouts).