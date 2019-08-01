## setPublicPath

This method determines output directories for followings.
* `mix-manifest.json`
* Methods using Webpack internally(`webpackConfig`, `imagemin`)

## polyfill
https://laravel-mix.com/extensions/polyfill

## js
https://laravel-mix.com/docs/4.1/mixjs

## eslint
https://laravel-mix.com/extensions/eslint

## sass
https://laravel-mix.com/docs/4.1/css-preprocessors

## stylelint
https://github.com/tyler36/laravel-mix-stylelint

## options
https://laravel-mix.com/docs/4.1/options

## webpackConfig
https://laravel-mix.com/docs/4.1/quick-webpack-configuration

Argument object of this method is merged to default webpack configuration.  
This is used to enable webpack plugin that generates SVG sprite.

### SVGSpritemapPlugin
https://github.com/cascornelissen/svg-spritemap-webpack-plugin

Following setting must not be set.  
`${srcRelativePath}/assets/svg/sprite/** /*.svg`  
Because, file name determines id attribute, so all target file names must be unique.

Keep chunk file without deletion.  
Because error occurs if chunk file has deleted when creating mix-manifest.json.

`svg-sprite` class is required.  
Because it has style to hide sprite.

## copyWatched
https://laravel-mix.com/extensions/copy-watched

Laravel Mix also has copy method, but it can not watch deletion / addition.  
Therefore this method is used instead of it.

## browserSync
https://laravel-mix.com/docs/4.1/browsersync

Although reloading is necessary to see changes of the SVG file, BrowserSync executes ingection instead of reloading when changing SVG.  
Options of BrowserSync can not change this behavior.  
https://github.com/BrowserSync/browser-sync/issues/1287

Following setting must not be set.  
`${distRelativePath}/** /*`  
Because injection of changes such as CSS will be not available.  
https://github.com/JeffreyWay/laravel-mix/issues/1053

## sourceMaps
https://github.com/JeffreyWay/laravel-mix/blob/801fd49d6a2361caa41b411f0a1451f3d6f916ef/setup/webpack.mix.js#L33

Note that several types don't output map for CSS.  
https://webpack.js.org/configuration/devtool/#devtool

## ejs
https://laravel-mix.com/extensions/ejs

### mix
This function mimics `mix()` of Laravel Mix.

### svgSprite
This function creates path for SVG sprite.  
In production, sprite is embed as inline code, and referenced with id without request.  
In development, sprite is not embed, but requested with filepath argument as another file.  
If embed in development, EJS recompilation and browser reloading are caused by SVGSpritemapPlugin, no matter what changes.

## imagemin
https://laravel-mix.com/extensions/imagemin

`test` option is required.  
Because imagemin can not find targets exactly without this function.  
In development, copyWatched method is used instead of imagemin, because it is unnecessary to optimize images.

## then
https://github.com/JeffreyWay/laravel-mix/blob/801fd49d6a2361caa41b411f0a1451f3d6f916ef/setup/webpack.mix.js#L41

This method will be triggered after all other methods are completed.  
With this method, unnecesary files will be removed.