### 概念

* 新对象 = new(旧对象)；新对象.constructor = 旧对象.prototype.constructor。（由原型链特性决定，新对象.__proto__ 指向 旧对象.prototype）。

* 新对象 = Object.create(旧对象)；新对象.constructor === 旧对象.constructor。（由原型链特性决定，新对象.__proto__ 指向 旧对象）。

* 新建一个函数，会自动为一个函数赋值prototype属性，并指向一个带有constructor属性的对象。而这个constructor则默认指向函数本身。

### 理论上

1. a.\_\_proto\_\_.constructor 是a的构造函数

2. a.prototype.constructor 是（由a实例化出的）实例的构造函数

<img src="https://github.com/lovelycs/docs/blob/master/images/constructor/1.png">

### 表现上

新对象 = new(旧对象)；无论旧对象的constructor指向谁，新对象都是由旧对象构造而来。

<img src="https://github.com/lovelycs/docs/blob/master/images/constructor/2.png">

### 总结

* 新建一个函数，会自动为一个函数赋值prototype属性，并指向一个带有constructor属性的对象。而这个constructor则默认指向函数本身。

* 而一旦你通过new关键字调用这个函数，就是把这个函数本身当作构造函数调用，那么JS就会帮你创建以该函数为构造函数的实例。（与constructor无关了）

**我们需要做的则是，尽可能的使理论和表现保持一致。**

**具体的，可以看this指针这一章，讲述的更加明白。**

### 练习

**一**

```javascript
function A() {}
Object.prototype.a = 'B'
A.prototype.a = 'C'
let a = new A()

console.log(A.a)
console.log(a.a)

// 结果：B，C
``` 

**二**

```javascript
function A() { return { a: 'A’ } }
Object.prototype.a = ‘B'
A.prototype.a = 'C'
let a = new A()
console.log(a.a)

// 结果：A
``` 

**三、使用 protorype 实现 class 继承**
```javascript
function Animal() {
this.a = 'a';
this.play = [1, 2, 3];
}
Animal.__proto__.c = 'c';

function Cat() {
Animal.call(this);
this.b = 'b';
};

Cat.prototype = Animal.__proto__;
// Cat.prototype = Object.create(Animal);
// Cat.prototype.constructor = Cat;

let cat1 = new Cat();
let cat2 = new Cat();

console.log(cat1.a)
console.log(cat1.b)
console.log(cat1.c)
console.log(cat1.play)
cat1.play.push(4)
console.log(cat1.play, cat2.play)
```
