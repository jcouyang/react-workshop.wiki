Through workshop this time, you'll gonna walk-through how a React project should manage modular.

> React is just UI kit, so probably you can manage code any way you want:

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

## Problem
create a new component and require it to Hello React!