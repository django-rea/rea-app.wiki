There's a lot of new tech underpinning this project, and though modularity is great it can also mean there are a daunting array of things to learn. Following is a list of some helpful learning material and background info on some of the more complicated pieces. This may be especially useful for Python developers or those unfamiliar with the React ecosystem.

<!-- MarkdownTOC -->

- [ES6 & ES7](#es6--es7)
- [React](#react)
- [Redux](#redux)
- [Webpack](#webpack)

<!-- /MarkdownTOC -->

### ES6 & ES7

These are the modern updates to JavaScript, if you haven't heard of them then you probably know 'classic' JavaScript (ES5). They add a host of convenience features and powerful new syntax.

**New syntax**

In brief: https://github.com/lukehoban/es6features

**Promises, Generators and Async/Await**

Three different specs added to ES6 & ES7 which create more modern means of handling asynchronous behaviour.

- https://thomashunter.name/blog/the-long-road-to-asyncawait-in-javascript/ (all methods, compared)
- https://medium.com/@wavded/managing-node-js-callback-hell-1fe03ba8baf (callbacks, Promises and generators compared)
- https://spion.github.io/posts/why-i-am-switching-to-promises.html (details about Promises)
- https://pouchdb.com/2015/05/18/we-have-a-problem-with-promises.html (finer points of Promises)

### React

React implements the UI layer of our application. It's rather a departure from the ways you may have developed web applications with pure HTML, CSS and JavaScript before, so getting up to speed on its approach is important.

- The original video on "[rethinking best practises](https://www.youtube.com/watch?v=x7cQ3mrcKaY)" - still the best resource for understanding the benefits of building client-side apps "the React way".
- http://jlongster.com/Removing-User-Interface-Complexity,-or-Why-React-is-Awesome

The recommended pattern for building React applications is via composable views. Since a view is usually just a pure function which transforms data into a DOM structure, composing React views works very much the same as functional composition.

- https://medium.com/@dan_abramov/mixins-are-dead-long-live-higher-order-components-94a0d2f9e750
- https://medium.com/javascript-inside/why-the-hipsters-recompose-everything-23ac08748198
- https://github.com/nikgraf/recompose/blob/master/docs/API.md

### Redux

Redux is the data layer of the application- it has evolved from previous architectures loosely dubbed "Flux", though bears little similarity to them. Essentially it is a convention-enforcing library which implements a one-way dataflow between the UI and application data. It can be summarised by three points:

- There is a **single source of truth** for all data in your UI, or if you prefer the "application state". Redux calls this the `store`.
- Application state (the data in the store) is **read-only**. It can only be changed by emitting `actions` from the UI.
- Changes to the application state are made by `reducers`. Reducers are exactly like a 'reducer' or 'fold' that you may be familiar with from functional programming concepts. Reducers accept the previous state & an emitted action, and return a new application state.

This architecture gives you many benefits such as reduced complexity, easier debugging and the ability to time-travel backwards through your application state in order to reproduce previous events. The best place for understanding Redux is the [official site](http://redux.js.org/).

You may also be interested in [some thoughts on testing React + Redux applications](https://medium.com/javascript-inside/some-thoughts-on-testing-react-redux-applications-8571fbc1b78f).

On top of Redux, many additional features are possible. If you know nodejs already, you can think of Redux as being somewhat similar to 'Express.js for UI data'- it is a very lightweight framework which can have middlewares added to build other features on top of. Some of the core pieces used in our app:

- [Redux saga](https://redux-saga.github.io/redux-saga/) gives us a defined and simple way of managing asynchronous actions.
- [Redux thunk](https://github.com/gaearon/redux-thunk) is some simple middleware to allow returning functions as actions from the UI. The function will be executed until an action object is eventually dispatched. Note that sagas could be implemented directly on thunks- they are a lower-level concept that allows many things to be more readily integrated with Redux.
- *more to come as things evolve...*

### Webpack

Webpack is the build system which compiles our app for distribution. Pity the fool who ever has to deal with it, because configuration is often complex and arduous. Webpack itself is a continually moving target and you'll probably be building with alpha software at some point.

But that said, once development has started in earnest you should never have to deal with it again.

Webpack is just the build tool- roughly equivalent to 'make'. It's the things you add to your build pipeline *([loaders](https://webpack.js.org/concepts/loaders/))* which do the actual work. Here are some of the more important ones:

- [Babel](https://babeljs.io/)- transpiles ES7 JavaScript to ES5 in order to run in older browsers, by a process known as *bundling*. Babel by itself doesn't do anything without its plugins and presets:
    - `babel-preset-react` allows Babel to compile JSX for React.
    - `babel-preset-stage-1` enables most of the modern ES6/7 functionality.
    - `react-hot-loader/babel` allows files handled by babel to be live-reloaded into the DOM as your code changes.
    - *...more to come...*
- [PostCSS](http://postcss.org/), `postcss-loader`, `css-loader` and `style-loader`- these all work together to handle compiling CSS. This means you can simply `import` CSS in your JavaScript modules directly to describe dependencies between UI components and their styles. The use of these loaders is an example of *loader chaining*- first `postcss-loader` is run to compile as standard CSS, then `css-loader` compiles the styles into a [CSS module](https://github.com/css-modules/css-modules), and this is injected into the running webpage as a `style` tag by `style-loader`. PostCSS can support many types of CSS preprocessors so using it means we are free to choose what is appropriate / familiar.
- `extract-text-webpack-plugin` does stuff to pull text out of your main bundle and save it elsewhere. We use it to write css into a `*.css` file separately to the application JS.
- The more basic loaders such as `url-loader`, `file-loader`, `yaml-loader` etc allow us to reference and use other assets easily in our JavaScript modules. Usually there is some appropriate behaviour based on the type of import- for example, `file-loader` copies the file to Webpack's build directory and returns a resolved URL to reference the file; `yaml-loader` returns the contents of the YAML file as JSON, `svg-react-loader` imports SVG files directly as React components, and so on.
- `webpack-isomorphic-tools` provides a layer to prevent resources only relevant on the client side (CSS, images etc) from crashing when encountered on the server. Usually this just means the files are ignored as the server doesn't care about rendering styles & images.
