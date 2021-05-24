## 扩展知识点

### JS/JavaScript

* Primitive types：
  * ***undefined*** : typeof instance === "undefined"
  * ***Boolean*** : typeof instance === "boolean"
  * ***Number*** : typeof instance === "number"
  * ***String*** : typeof instance === "string"
  * ***BigInt*** : typeof instance === "bigint"
  * ***Symbol*** : typeof instance === "symbol"
  * ***Object***: typeof instance === "object"
    * ***Function***: typeof instance === "function"
    * ***null*** : typeof instance === "object"
* [BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#bigint_type):  `arbitrary precision`, `2n ** 53n === 9007199254740992n`
* [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#string_type):  `immutable`, use it as 'textual-data-only'
* [Symbol](https://developer.mozilla.org/en-US/docs/Glossary/Symbol):  `unique identifier`, [Well-known Symbols](https://tc39.es/ecma262/#table-well-known-symbols)(`Symbol.hasInstance`, `Symbol.iterator`)
* [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#objects):  `a collection of properties`
  * `key` is String or Symbol, `value` can be any type
  * `data property`, `accessor property`
  * hashmap ~= object
  * `Function`, `Array` are also objects
*  [Value Types and Reference Types](https://codeburst.io/explaining-value-vs-reference-in-javascript-647a975e12a0)，值类型和引用类型
* [Coercion](https://dev.to/promhize/what-you-need-to-know-about-javascripts-implicit-coercion-e23):  type convertion, too complex to avoid it! `3 * "3" = ?`
* `==` or `===`, always use `===`
  * `1 == "1"`, *true*, perform type coercion
  * `1 === "1"`, *false*
  * Falsy Values: *false, 0, "", null, undefined, NaN*
  



### CSS

* CSS is NOT a programming language. CSS is a style sheet language. CSS is what you use to selectively style HTML elements. This CSS selects paragraph text, setting the color to red:

  ```css
  p {
    color: red;
  }
  ```





## 文章&书

* [Closure and Scope Chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)，闭包和作用域链
* [Inheritance and the prototype chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)，JS继承和原型链
* [Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)，内存管理
* [EventLoop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop)，并发模型和事件循环
* [《ES6入门教程》](http://es6.ruanyifeng.com/)，书
* [《JavaScript 语言精粹》](https://book.douban.com/subject/3590768/) ，by Douglas Crockford（“JSON 之父”）
* [《Learning Advanced JavaScript》](http://ejohn.org/apps/learn/) ，by John Resig（JQuery 作者）



## 工具

* API手册
  * [JS Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)
  * [CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
  * [HTML Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference) 
* 协议
  * [JS Standard](https://tc39.es/ecma262/), ECMAScript or ECMA-262
  * [CSS Standard](https://www.w3.org/TR/css-2020/)[HTML Standard](https://html.spec.whatwg.org/)
  * [HTML Standard](https://html.spec.whatwg.org/)