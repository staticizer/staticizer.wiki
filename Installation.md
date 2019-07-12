## Install the Package

Add a `staticizer` module to your project using npm:

```bash
npm install --save staticizer
```

## Add NPM Scripts

Add the following entries to the `scripts` section of your `package.json`:

```json
{
    "scripts": {
        "build": "sz",
        "dev": "sz dev"
    }
}
```

For now you can use `npm run build` to pack up all your site into `dist/` directory under your project root. The second option is to run `npm run dev` to start the webpack-dev-server (at localhost:8080 by default) that will serve your site. Live reload will be available if configured via `staticizer.config.js`.

Try to run `npm run dev` for now. Navigate to localhost:8080 and you will see the "Hello, Staticizer!" message that comes from your `src/pages/index.hbs` file. You can inspect page source code to find out exactly how it was rendered.

So now, after launching a simple demo, let's start with [main concepts](https://github.com/staticizer/staticizer/wiki/Concepts) of staticizer.