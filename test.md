## Problem

`git checkout problem-2`

There's already [test for news list](https://github.com/jcouyang/react-workshop/blob/master/components/__tests__/news-list-test.js), please add test for the news item

## Spoiler
如果你有写过前端（包含操作dom和ajax）的单元测试，你会发现不是一件容易的事情。

不好测试的原因有两个
- global variable （Dom element $(), $.ajax）
- async

纯函数永远是最好测的，而依赖了一些全局变量，就会使得单元测试很难，所以我们要么消除全局变量，要么mock这些变量

1. [Jest](http://facebook.github.io/jest/) 可以轻松解决mock以及async的问题 
```javascript
jest.runAllTimers()
jest.runAllTicks()
```

2. React的所有Component（写得好的话）都是一个纯函数，component是不会改变外部变量的，只会改变自己的状态，或者传递数据给子component。这样就使得React Component天生容易进行单元测试。

3. React提供了[Test Util](http://facebook.github.io/react/docs/test-utils.html)可以很方便的Mock Component以及virtual dom的操作，这样就轻松隔离掉了基本上所有的全局依赖
```javascript
 var News = require('../news');
  TestUtils.mockComponent(News);
```

<https://gist.github.com/jcouyang/34686f695cd28309759e>

[example jest test](https://github.com/jcouyang/jest-sample)

这行可能很重要
```diff
    "unmockedModulePathPatterns": [
      "<rootDir>/node_modules/react",
+      "<rootDir>/node_modules/material-ui"
    ],
```