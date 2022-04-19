> *Today, has so many bundle asset tools, Typically, the most used such as `Parcel`, and `Webpack`.*

### Parcel
`Parcel` is a web application bundler, differentiated by its developer experience. It offers blazing fast performance utilizing multicore processing, and requires zero configuration.

`Parcel` has special support for certain types of assets like JavaScript, CSS, and HTML files. Parcel automatically analyzes the dependencies referenced in these files and includes them in the output bundle. 

For install parcel into you project
```
$ npm install parcel-bundler --save-dev
```
For getting start `Parcel` [here](https://parceljs.org/docs/).

### Webpack
`Webpack` is a static module bundler for modern JavaScript applications. When webpack processes your application, it internally builds a dependency graph which maps every module your project needs and generates one or more bundles.
```javascript
// File: webpack.config.js

module.exports = {
  entry: './path/to/my/entry/file.js'
};
```
For learning more about `Webpack`, [here](https://webpack.js.org/concepts/).