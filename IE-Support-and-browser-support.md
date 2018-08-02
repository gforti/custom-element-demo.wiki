So IE currently does not have any support, but with just a few changes IE can support custom elements.

1. Do not use `:host` in the css of the custom element.  IE does not support this at all
2. Install this NPM module to include the pollyfill `@webcomponents/webcomponentsjs`
  -  Vist [https://www.npmjs.com/package/@webcomponents/webcomponentsjs](https://www.npmjs.com/package/@webcomponents/webcomponentsjs)

You will want to load the pollyfill in the header.  I recommend the loader since will will not load anything unless it has too.
```html
<script src="node_modules/@webcomponents/webcomponentsjs/webcomponents-loader.js"></script>
```

I have not tested all the quirks on IE. This pollyfill does not work on `Firefox` but they are close to a full support release.  Custom elements are supported in `chrome` and `safari`.