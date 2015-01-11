Through workshop this time, you'll gonna walk-through how a React project should manage modular.

> React is just UI kit, so probably you can manage code any way you want:


## Problem
1. `git checkout problem-1`
2. create some components so your page can looks like this!
![](https://www.evernote.com/shard/s23/sh/3dfd7b42-55ae-4840-bafe-b4071b395fb6/7f1eda9637e75b1d7273aca3019eae44/deep/0/React-Workshop!.png)

## Spoiler
### CSS you may needed
```less
/* main.less */
.news-item{
    margin-left:auto;
    margin-right:auto;
    max-width: 600px;
    max-height:100%;
    a {
        text-decoration: none;
    }
}
.search{
    display: inline-block;
    
}
```

## Modular
```html
<head>
    <script src="build/react.js"></script>
    <script src="build/JSXTransformer.js"></script>
  </head>
  <body>
    <div id="example"></div>
    <script type="text/jsx">
      React.render(
        <h1>Hello, world!</h1>,
        document.getElementById('example')
      );
    </script> 
```
this will works, and simple if you just have couples of lines of code.

> But what if my code scale?

## Module System
a module system will save everything, so what module system is capability for React?
- node commonjs style `require` + [browserify](http://browserify.org/) (me and react recommend)
- [webpack](http://webpack.github.io/) if you want a very complex module system
- also you can use any module system you want, such as requirejs, but i don't think you need async load in React

### [Browserify](http://browserify.org/)
in this workshop we simply use browerify as modular, so you can move common js module system in front-end
```js
var React = require('react')
var MyComponent = React.creatClass(...)
module.exports = MyComponent
```

## Components
A React component is a class when you
```js
var MyComponent = React.creatClass()
```
component can be use any where just like a `<div/>`
```html
<MyComponent/>
```
component can have attributes as well like what `<div/>` does
```html
<MyComponent title="hi, Im Component, What's you name?"/>
```
and they can have children
```html
<MyComponent>
  <h1>I'm fine, thank you, and you?</h1>
</MyComponent>
```

### [Lifecycle of component](http://facebook.github.io/react/docs/component-specs.html) you will gonna use
#### 1. getInitialState
define your component's init *state*  while render to dom
#### 2. componentDidMount
put anything you wanna do here right after component mount to the dom
#### 3. render
what should render to dom