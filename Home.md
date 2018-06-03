<p>参考文档：<a href="https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/this">https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/this</a>
</p>
<p>
  <ac:structured-macro ac:macro-id="e1874148-3e8f-4cdf-b6d6-b7fa12e7f30f" ac:name="toc" ac:schema-version="1"/>
</p>
<h3>this的默认值</h3>
<h4>
  <span>浏览器环境</span>
</h4>
<img src="https://github.com/lovelycs/docs/blob/master/images/timg.jpg">
<ol>
  <li>
    <span>在全局执行上下文中（在任何函数体外部），无论任何模式：<code>this</code>都指代window</span>
  </li>
  <li>严格模式下：this默认指向undefined</li>
  <li>非严格模式下：this默认指向window</li>
</ol>

<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="屏幕快照 2018-01-18 上午11.28.54.png"/>
  </ac:image>
</p>
<h4>node环境</h4>
<p>
  <span style="color: rgb(128,128,128);">额外提一句，exports 和 module.exports：两者默认指向同一块内存地址，最后文件的对外输出始终是module.exports的指向。</span>
</p>
<p>
  <span style="color: rgb(128,128,128);">示例1</span>
</p>
<p>
  <span style="color: rgb(128,128,128);">
    <ac:image ac:width="530">
      <ri:attachment ri:filename="屏幕快照 2018-01-18 上午11.00.41.png"/>
    </ac:image>
  </span>
</p>
<p>
  <span style="color: rgb(128,128,128);">
    <ac:image ac:width="506">
      <ri:attachment ri:filename="屏幕快照 2018-01-18 上午11.00.18.png"/>
    </ac:image>
  </span>
</p>
<p>
  <span style="color: rgb(128,128,128);">示例2</span>
</p>
<p>
  <span style="color: rgb(128,128,128);">
    <ac:image ac:width="534">
      <ri:attachment ri:filename="屏幕快照 2018-01-18 上午10.57.41.png"/>
    </ac:image>
  </span>
</p>
<p>
  <span style="color: rgb(128,128,128);">
    <ac:image ac:width="324">
      <ri:attachment ri:filename="屏幕快照 2018-01-18 上午10.56.30.png"/>
    </ac:image>
  </span>
</p>
<p>
  <span style="color: rgb(128,128,128);">进入正题......</span>
</p>
<p>模块外调用（如控制台直接输出）：this默认指向global</p>
<p>模块内调用（node中一个文件就是一个模块）：</p>
<ul>
  <li>在任何函数体外部直接调用：this默认指向当前的module.exports。（<span style="color: rgb(255,0,0);">注意，两者都是指针，指向一个内存地址</span>）</li>
  <li>在函数体内调用：看函数执行时属于谁，则this就属于谁，如果函数没有所属，this默认指向global。</li>
</ul>
<p>
  <ac:image ac:width="490">
    <ri:attachment ri:filename="屏幕快照 2018-01-18 上午11.25.59.png"/>
  </ac:image>
</p>
<p>
  <ac:image ac:width="362">
    <ri:attachment ri:filename="屏幕快照 2018-01-18 上午11.26.13.png"/>
  </ac:image>
</p>
<h3>this的指向</h3>
<h4>定义</h4>
<p>this的指向是在代码执行时确定的，而非定义的时候。</p>
<ul>
  <li>作为对象的方法调用，就指向调用对象。同样的概念，适用于：</li>
</ul>
<ol>
  <li style="list-style-type: none;background-image: none;">
    <ol>
      <li>
        <span style="color: rgb(0,0,0);">原型链中的this，如 Object<span class="token punctuation" style="font-family: monospace;">.</span>
          <span class="token function" style="font-family: monospace;">create</span>
          <span class="token punctuation" style="font-family: monospace;">(</span>
          <span style="font-family: monospace;">o</span>
          <span class="token punctuation" style="font-family: monospace;">)，创造出的对象。</span>
        </span>
      </li>
      <li>
        <span style="color: rgb(0,0,0);">getter 和 setter 中的 this。</span>
      </li>
    </ol>
  </li>
</ol>
<ul>
  <li>没有调用对象，就指向默认值（<span style="color: rgb(128,128,128);">默认值的定义请看</span>
    <span style="color: rgb(0,51,102);">this的默认值</span>）</li>
  <li>用new构造，就指向新对象（<span style="color: rgb(128,128,128);">但是否返回this指向的对象，需要看构造函数的返回值，再行判断，详情请看<span style="color: rgb(0,51,102);">作为构造函数</span>
    </span>）</li>
  <li>通过 apply 或 call 或 bind 函数，可以改变 this 的指向</li>
</ul>
<ol>
  <li style="list-style-type: none;background-image: none;">
    <ol>
      <li>
        <span class="toc-item-body">
          <span style="color: rgb(128,128,128);">bind使用的特殊情况，详情请看</span>
          <span style="color: rgb(0,51,102);">
            <a class="toc-link" href="https://wiki.sankuai.com/pages/viewpage.action?pageId=1309393979#JSthis%E6%8C%87%E9%92%88-%E4%BD%BF%E7%94%A8bind%E7%94%9F%E6%88%90%E7%9A%84%E5%87%BD%E6%95%B0%EF%BC%8Cthis%E5%B0%86%E8%A2%AB%E6%B0%B8%E8%BF%9C%E7%BB%91%E5%AE%9A%E5%9C%A8%E8%BF%99%E4%B8%AA%E5%87%BD%E6%95%B0%E4%B8%8A%EF%BC%8C%E4%B8%8D%E4%BC%9A%E5%86%8D%E5%8F%98%E6%9B%B4%E3%80%82">
              <span style="color: rgb(0,51,102);">使用bind生成的函数，this将被永远绑定在这个函数上，不会再变更</span>
            </a>
          </span>
        </span>
      </li>
      <li>
        <span style="color: rgb(128,128,128);">箭头函数不能使用显式绑定，变更this指向。详情请看</span>
        <span class="toc-item-body" style="color: rgb(0,51,102);">箭头函数</span>
      </li>
    </ol>
  </li>
</ol>
<h4>
  <strong>总结</strong>
</h4>
<p>
  <span style="color: rgb(255,0,0);">作为谁的方法调用，this就指向谁</span>。当找不到是作为谁的方法进行调用的，则this指向默认值。</p>
<p>
  <strong>表现为：</strong>this就是 . 前面最近的对象（如a.b.c()，就是b），没有 . 调用则走默认值逻辑。</p>
<h4>
  <strong>举例</strong>
</h4>
<ac:structured-macro ac:macro-id="b1c195c8-55ce-4fbe-8219-2615abfbf251" ac:name="code" ac:schema-version="1">
  <ac:parameter ac:name="language">js</ac:parameter>
  <ac:plain-text-body><![CDATA[a.b = function c() {
	console.log(this);
};
 
a.b();	// this => a
c();	// this => window / undefined]]></ac:plain-text-body>
</ac:structured-macro>
<ac:structured-macro ac:macro-id="b460eeeb-d613-4f54-a5db-5ffcf79c832c" ac:name="code" ac:schema-version="1">
  <ac:parameter ac:name="language">js</ac:parameter>
  <ac:plain-text-body><![CDATA[function a() {
	console.log(this);
	function b() {
		console.log(this);
	}
	b();
};
 
a();	// 第一个this => window / undefined；第二个this => window / undefined；
 
let c = { a };
c.a();	// 第一个this => c；第二个this => window / undefined；]]></ac:plain-text-body>
</ac:structured-macro>
<ac:structured-macro ac:macro-id="62c9cac3-9393-486a-a614-1f838f985aa8" ac:name="code" ac:schema-version="1">
  <ac:parameter ac:name="language">js</ac:parameter>
  <ac:plain-text-body><![CDATA[let b;
function a() {
	console.log(this);
	b = function () {
		console.log(this);
	}
};
 
a();	// this => window / undefined
b();	// this => window / undefined
 
let c = { a };
c.a();	// this => c
b();	// this => window / undefined]]></ac:plain-text-body>
</ac:structured-macro>
<h3>显式指定this时</h3>
<p>函数.apply / .call / .bind</p>
<p>
  <span style="color: rgb(255,0,0);">
    <span style="color: rgb(0,0,0);">apply 与 call 都是调用 即 执行，执行时绑定this。（<strong>二者区别在于传递参数的形式不一样</strong>）</span>
  </span>
</p>
<p>
  <span style="color: rgb(255,0,0);">
    <span style="color: rgb(0,0,0);">bind是返回一个this指向传入对象的新函数。（不传bind的第一个this，绑定的是默认值）</span>
  </span>
</p>
<p>
  <span style="color: rgb(255,0,0);">
    <span style="color: rgb(0,0,0);">
      <span style="color: rgb(255,0,0);">注意：使用bind进行过一次this绑定得到的函数，那this将被永远绑定在此函数上。</span>
    </span>
  </span>
</p>
<h4>
  <span style="color: rgb(0,0,0);">可以显式指定this</span>
</h4>
<p>
  <span style="color: rgb(255,0,0);">
    <ac:image ac:width="750">
      <ri:attachment ri:filename="屏幕快照 2018-01-17 下午8.52.02.png"/>
    </ac:image>
  </span>
</p>
<p>
  <span style="color: rgb(255,0,0);">
    <ac:image ac:width="655">
      <ri:attachment ri:filename="屏幕快照 2018-01-17 下午8.52.22.png"/>
    </ac:image>
  </span>
</p>
<h4>
  <span style="color: rgb(0,0,0);">使</span>
  <span style="color: rgb(0,0,0);">用bind生成的函数，this将被永远绑定在这个函数上，不会再变更</span>
</h4>
<p>
  <span style="color: rgb(255,0,0);">
    <span style="color: rgb(255,0,0);">注意<span style="color: rgb(0,0,0);">：永远是指，<span style="color: rgb(255,0,0);">使用任何指定this的方式</span>，无论是显式指定this还是作为对象的方法调用等，<span style="color: rgb(255,0,0);">皆不能变更函数的this。</span>
      </span>
    </span>
  </span>
</p>
<ac:structured-macro ac:macro-id="12146cee-bb2c-4314-a453-306da06bd40d" ac:name="code" ac:schema-version="1">
  <ac:parameter ac:name="language">js</ac:parameter>
  <ac:parameter ac:name="title">关于bind的this实现</ac:parameter>
  <ac:plain-text-body><![CDATA[// 闭包原理
function bind(){
    var __method = this, object = arguments[0] || '默认值';
    return function(){
        return __method.apply(object);
    }
}
Function.__proto__.bind = bind;
 
let c = {c: 'cccccccccccccccc'};
a = a.bind(c);
/* 
	相当于a被赋值了一个_a;
	_a = function() {
		a.apply(c);
	}
*/
a() === c;	// true
 
let d = {d: 'dddddddddddddddddd'};
a = a.bind(d);
/*
	相当于a被赋值了一个__a;
	__a = function() {
		_a.apply(d);
		即：最终调用的仍是a.apply(c)
	}
*/
 
// 所以，二次绑定是无法改变this指向的]]></ac:plain-text-body>
</ac:structured-macro>
<p>
  <span style="color: rgb(0,0,0);">
    <strong>
      <br/>参考文档中</strong>
  </span>
</p>
<p>
  <span style="color: rgb(255,0,0);">
    <ac:image ac:width="635">
      <ri:attachment ri:filename="屏幕快照 2018-01-18 上午10.37.10.png"/>
    </ac:image>
  </span>
</p>
<p>
  <span style="color: rgb(0,0,0);">
    <strong>示例</strong>
  </span>
</p>
<p>
  <span style="color: rgb(0,0,0);">
    <ac:image ac:width="655">
      <ri:attachment ri:filename="屏幕快照 2018-01-17 下午9.05.35.png"/>
    </ac:image>
    <br/>
  </span>
</p>
<h3>作为构造函数（使用new关键字生成一个对象）</h3>
<h4>过程</h4>
<ol>
  <li>会创建一个新对象</li>
  <li>新对象.__proto__ = 构造函数.prototype</li>
  <li>构造函数以此新对象为this，被调用</li>
  <li>最终返回对象，取决于构造函数的返回值是否为对象并且不等于null，是则返回构造函数的返回值，否则返回新对象。</li>
</ol>
<ac:structured-macro ac:macro-id="54ab8caa-cd5f-4058-afc0-29b8da577b01" ac:name="code" ac:schema-version="1">
  <ac:parameter ac:name="language">js</ac:parameter>
  <ac:parameter ac:name="title">关于new关键字生成对象的this实现</ac:parameter>
  <ac:plain-text-body><![CDATA[function objectFactory() {
	// 新建一个JS对象，
    var obj = new Object();
	// 使用第一个参数作为构造函数，其余为传参
    var	Constructor = [].shift.call(arguments);
	
	// 原型链的性质
    obj.__proto__ = Constructor.prototype;
	// 使用新建的对象作为this指针，调用构造函数
    var ret = Constructor.apply(obj, arguments);
 
	// 最终，如果（构造函数的返回值为对象并且不为null），则返回此返回值；否则返回新建对象
    return ret instanceof Object ? ret : obj;
};]]></ac:plain-text-body>
</ac:structured-macro>
<h4>举例</h4>
<p>
  <ac:image ac:width="756">
    <ri:attachment ri:filename="屏幕快照 2018-01-16 下午8.04.22.png"/>
  </ac:image>
</p>
<p>
  <ac:image ac:width="545">
    <ri:attachment ri:filename="屏幕快照 2018-01-16 下午8.30.47.png"/>
  </ac:image>
</p>
<h3>箭头函数</h3>
<h4>背景</h4>
<p>在箭头函数出现之前，每个函数都有其this值（如上所述，在此不赘述）。<span style="font-family: monospace;">但很多情况下，我们不想使用函数本身的this值。</span>
</p>
<p>
  <span>在ECMAScript 3/5中，通常使用以下两种方式解决。</span>
</p>
<ol>
  <li>
    <span>将</span>
    <code>this</code>
    <span>值分配给封闭的变量</span>
    <span>（闭包）。</span>
  </li>
  <li>
    <span>创建</span>
    <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind">绑定函数</a>
    <span>，将预先分配的</span>
    <code>this</code>
    <span>值传递到绑定的目标函数（显式绑定）。</span>
  </li>
</ol>
<p>
  <span>于是，箭头函数应运而生。</span>
</p>
<p>
  <span>
    <span>我们规定：箭头函数不会创建自己的</span>
    <code>this</code>
    <span>；它使用封闭执行上下文的</span>
    <code>this</code>
    <span>值。</span>
  </span>
</p>
<h4>定义</h4>
<ol>
  <li>
    <span>箭头函数不会创建自己的<code>this。</code>
    </span>
  </li>
  <li>在<a href="https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Functions/Arrow_functions">箭头函数</a>
    <span>中，</span>
    <code>this</code>
    <span>与封闭词法上下文的</span>
    <code>this</code>
    <span>保持一致。在全局代码中，它将被设置为全局对象。</span>
  </li>
</ol>
<h4>
  <span>理解</span>
</h4>
<p>
  <span style="color: rgb(255,0,0);">
    <span style="color: rgb(0,0,0);">
      <strong>总结</strong>：</span>所有的箭头函数都没有自己的this。<span style="color: rgb(0,0,0);">它的this都指向外层函数的this，没有外层函数就指向默认值。</span>
  </span>
</p>
<p>
  <span style="color: rgb(255,0,0);">注意两点不能影响箭头函数的this的情况：</span>
</p>
<ol>
  <li>
    <span style="color: rgb(0,0,0);">在箭头函数中使用严格模式。</span>
  </li>
  <li>
    <span style="color: rgb(0,0,0);">call / apply / bind，显式指定this的方式。</span>
  </li>
</ol>
<p>以上两点都是由定义1、2决定，再次强调，箭头函数的this是指向外层函数的this。</p>
<p>所以，要想影响箭头函数的this，只有改变其外层函数的this。</p>
<p>比如，在它的外层函数 || 外层函数的外层函数 || 。。。中使用严格模式，或者为外层函数绑定新的this，外层函数作为某个对象的方法调用等等。</p>
<h4>
  <span style="color: rgb(0,0,0);">
    <strong>表现</strong>
  </span>
</h4>
<p>ES2015 引入了支持<code>this</code>词法解析的箭头函数（它在闭合的执行上下文内设置<code>this</code>的值）。</p>
<p>所以将其编译成ES5，就可以理解箭头函数做了什么。</p>
<p>示例都在严格模式下。</p>
<p>
  <strong>示例1：</strong>
</p>
<p>
  <ac:image ac:width="914">
    <ri:attachment ri:filename="屏幕快照 2018-01-22 下午7.16.54.png"/>
  </ac:image>
</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="屏幕快照 2018-01-18 下午8.13.44.png"/>
  </ac:image>
</p>
<p>
  <strong>示例2：</strong>
</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="屏幕快照 2018-01-22 下午7.14.51.png"/>
  </ac:image>
</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="屏幕快照 2018-01-18 下午8.16.06.png"/>
  </ac:image>
</p>
<p>
  <strong>示例3：</strong>
</p>
<p>
  <ac:image ac:width="931">
    <ri:attachment ri:filename="屏幕快照 2018-01-22 下午7.17.46.png"/>
  </ac:image>
</p>
<p>
  <ac:image ac:width="529">
    <ri:attachment ri:filename="屏幕快照 2018-01-18 下午9.21.38.png"/>
  </ac:image>
</p>
<p>
  <strong>示例4：</strong>
</p>
<p>
  <ac:image ac:width="919">
    <ri:attachment ri:filename="屏幕快照 2018-01-22 下午7.18.20.png"/>
  </ac:image>
</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="屏幕快照 2018-01-18 下午9.24.02.png"/>
  </ac:image>
</p>
<p>
  <strong>其他展示</strong>
</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="屏幕快照 2018-01-22 下午7.10.44.png"/>
  </ac:image>
</p>
<p>
  <ac:image ac:width="930">
    <ri:attachment ri:filename="屏幕快照 2018-01-22 下午7.15.41.png"/>
  </ac:image>
</p>
<h3>DOM事件</h3>
<p>自己看文档吧，讲起来没意思。</p>
<p>参照参考文档中的：作为一个dom事件处理函数、作为一个内联事件处理函数。</p>
