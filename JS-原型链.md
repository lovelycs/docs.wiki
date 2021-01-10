## 基本要素

基本要素这里，没有为什么，js这个语言就是这么设计的。

### 原型链的构成

**总结：由__proto__指针构成的整个链条，被称为原型链（这样好理解）。** （对象.prototype被叫做对象的原型对象，不知道为什么要这么叫，怪怪的）

1. **原型链的尽头是Object。** 所有对象均从Object.prototype继承属性。

2. **只有函数才有prototype属性。** （创建函数被自动添加prototype属性，为一个带有constructor的对象）。

3. **新对象 = new (旧对象)；** 新对象.__proto__ === 旧对象.prototype，新对象.prototype === undefined。

4. **新对象 = Object.create(旧对象)；** 新对象.__proto__ === 旧对象，新对象.prototype === 旧对象.prototype。

### 原型链查找

**总结：在对象本身上查找属性，没有则顺着原型链查找属性，直到找到，或最终没有找到为止。**

1. 首先在对象本身查找是否有此属性，有则返回；

2. 无则向对象的__proto__上面查找，有则返回；

3. 无则向对象的__proto__.__proto__上面查找，依次类推；

4. 直到都没有，则返回undefined。

**举例**

a  instanceof  b；就是采用原型链查找的规则，直到原型链的尽头一直都不匹配则返回false。

a.__proto__ === b.prototype  ? =>  a.__proto__.__proto__ === b.prototype ? =>  .... =>  ...

### 对象赋值

**对象赋值不会覆盖原型链上的属性，只会赋值给对象本身。（表达不准确，看代码说话）**

<img src="https://github.com/lovelycs/docs/blob/master/images/prototype/1.png">

### 图解

<img src="https://github.com/lovelycs/docs/blob/master/images/prototype/2.png">

## 示例（忽略）

**只有函数才有prototype属性**

```javascript
let a = {};
let b = new Object();
let c = function () {}
let d = Object.creat(a);

// a：只有__proto__  => Object.prototype
// b：只有__proto__ => Object.prototype
// c：有__proto__ => Function.prototype 和 prototype => 有constructor属性的对象
// d：只有__protp__ => a
```

**创建函数被自动添加prototype属性**

```javascript
let c = function () {}
let e = new c();

// 当你创建函数（c）时，JS会为这个函数（c）自动添加prototype属性，值是一个有 constructor 属性的对象。
// 而constructor属性默认指向函数（c）本身。
// 而一旦你把这个函数（c）当作构造函数（constructor）调用（即通过new关键字调用），那么JS就会帮你创建该构造函数（c）的实例（e）。
// 构造函数是另一个知识点了，不说。有意愿知道，请参考JS构造函数
```

**实例（e）设置自己的__proto__指向其构造函数（c）的prototype。**

```javascript
// 即，表现为：实例（e）拥有构造函数（c）prototype的所有属性和方法。

let c = function () {}
let e = new Object();
let d = Object.create(c);
let f = Object.create(e);
```

**Object.create创建的对象（d），__proto__指向create的传参（c），prototype 指向传参（c）的prototype。**

从而表现：函数（c）创建而来的对象（d），拥有prototype；从对象（d）创建而来的对象（f），没有prototype。

即，从什么类型创建的对象拥有什么类型的特质。

```javascript
Function.prototype.a = () => { console.log(1); }
Object.prototype.b = () => { console.log(2); }
 function A() {}    
const a = new A(); 
a.a(); 
a.b(); 
A.a(); 
A.b();

// 结果：a.a is not a Function; 2; 1; 2;

// Function.__proto__ === Object.prototype
// A.__proto__ === Function.prototype
// A.prototype === {constructor: f}(新创建的)
// {constructor: f}.__proto__ === Object.prototype
// a.__proto__ === A.prototype
```

```javascript
function A() { } 
A.prototype.n = 0; 
A.prototype.add = function () { this.n += 1; return this.n } 
const a = new A(); 
const b = new A(); 
a.add(); 
console.log(b.add())


// 结果：1

// this.n 取值：最初对象本身上没有值，取到原型链上的值；
// this.n 赋值: 会赋值给对象本身，不会修改原型链上的值；
```