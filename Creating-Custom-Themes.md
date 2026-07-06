
[![theme-creator](https://github.com/netizenorg/netitor/raw/master/theme-creator.gif)](https://netizenorg.github.io/netitor/theme-editor/)

You can use the [custom theme editor](https://netizenorg.github.io/netitor/theme-editor/) to create new syntax highlighting themes. After creating and downloading a custom theme you've made with the [theme creator](https://netizenorg.github.io/netitor/theme/) add it to the `src/css/themes/` directory, then ([as with all changes](https://github.com/netizenorg/netitor/wiki/Development-Notes#workflow)):
  - run the build script `npm run build` (assuming you aren't already running the `npm run watch` script)
  - test your changes by viewing the example/demo page [`index.html`](https://github.com/netizenorg/netitor/blob/master/index.html) locally
  - open your browser's dev console and switch to your theme by running `ne.theme = 'your-theme-name'`

If everything looks good, submit a [PR](https://github.com/netizenorg/netitor/pulls)!
