## 相关定义指引

sticky定位被称为粘性定位，粘性定位可以算是相对定位和固定定位的结合。

### 相对定位（relative）

* 元素先放置在未添加定位时的位置，再在不改变页面布局的前提下调整元素位置（因此会在此元素未添加定位时所在位置留下空白）。
* position:relative 未定义对 table-*-group, table-row, table-column, table-cell, table-caption 元素应用的效果。

### 固定定位（fixed）

* fixed不为元素预留空间，而是通过指定元素相对于屏幕视口（viewport）的位置来指定元素位置。
* 元素的位置在屏幕滚动时不会改变。
* 打印时，元素会出现在的每页的固定位置。
* fixed 属性会创建新的栈上下文。
* 当元素祖先的 transform  属性非 none 时，容器由视口改为该祖先。

### 绝对定位（absolute）

* 不为元素预留空间，通过指定元素相对于最近的非 static 定位祖先元素的偏移，来确定元素位置。
* 绝对定位的元素可以设置外边距（margins），且不会与其他边距合并。
* 绝对定位后，不仅绝对定位元素会脱离文档流，也会脱离文本流。即后面元素的文本不会再认同它的区域位置，会直接在它后面布局，且文字不会环绕。

### 文档流（普通流）

* 文档流正确的叫法应该为普通流，英文原版中是normal-flow，而不是多数人以为的document-flow。
* 其实普通流，就是指元素按照其在 HTML 中的位置顺序决定排布的过程，是块元素就按块元素的规则排列，是内联元素就按照内联元素的规则排列。
* Boxes in the normal flow belong to a formatting context, which may be block or inline, but not both simultaneously. Block-level boxes participate in a block formatting context.Inline-level boxes participate in an inline formatting context.
* 元素脱离文档流就是指，脱离由 HTML 中的位置顺序决定的常规位置（并且不占有此份空间，已经脱离了怎么会仍然占有空间呢）。

### 文本流

* 相对于文字段落。

### 浮动（float）

* 脱离普通流，不脱离文本流。
* 表现形式：当浮动元素后仍有其他元素时，其他元素会无视浮动占据的区域，直接在它身下布局。但文字会认同浮动元素占据的区域，围绕它布局。

### BFC（Block formatting contexts）
Floats, absolutely positioned elements, block containers (such as inline-blocks, table-cells, and table-captions) that are not block boxes, and block boxes with 'overflow' other than 'visible' (except when that value has been propagated to the viewport) establish new block formatting contexts for their contents.

In a block formatting context, boxes are laid out one after the other, vertically, beginning at the top of a containing block. The vertical distance between two sibling boxes is determined by the 'margin' properties. Vertical margins between adjacent block-level boxes in a block formatting context collapse.

In a block formatting context, each box's left outer edge touches the left edge of the containing block (for right-to-left formatting, right edges touch). This is true even in the presence of floats (although a box's line boxes may shrink due to the floats), unless the box establishes a new block formatting context (in which case the box itself may become narrower due to the floats).

**谷歌翻译：**

浮动元素和绝对定位元素、非块级盒子的块级容器（例如 inline-blocks, table-cells, 和 table-captions）、以及overflow值不为“visiable”的块级盒子，都会为他们的内容创建新的块级格式化上下文。

在一个块级格式化上下文里，盒子从包含块的顶端开始垂直地一个接一个地排列，两个盒子之间的垂直的间隙是由他们的margin 值所决定的。两个相邻的块级盒子的垂直外边距会发生叠加。

在块级格式化上下文中，每一个盒子的左外边缘（margin-left）会触碰到容器的左边缘(border-left)（对于从右到左的格式来说，则触碰到右边缘），即使存在浮动也是如此，除非这个盒子创建一个新的块级格式化上下文。

**formatting contexts（格式化上下文）**

Formatting context是W3C CSS2.1规范中的一个概念。

包含block formatting contexts(BFC)、inline formatting contexts(IFC)。CSS3中还增加了GFC和FFC。

它是页面中的一块渲染区域，并且有一套渲染规则，它决定了其子元素将如何定位，以及和其他元素的关系和相互作用。

**box**

Box是CSS布局的对象和基本单位。

**BFC**

BFC就是页面上的一个隔离的独立容器，容器里面的子元素不会影响到外面的元素，反之亦然。

**创建BFC（创建新的BFC，相当于脱离了原本的BFC）**

* 根元素或其它包含它的元素
* 浮动 (元素的 float 不为 none)
* 绝对定位元素 (元素的 position 为 absolute 或 fixed)
* 行内块 inline-blocks (元素的 display: inline-block)
* 表格单元格 (元素的 display: table-cell，HTML表格单元格默认属性)
* 表格标题 (元素的 display: table-caption, HTML表格标题默认属性)
* overflow 的值不为 visible的元素
* 弹性盒子 flex boxes (元素的 display: flex 或 inline-flex)

块格式化上下文包括了创建该上下文的元素的所有子元素，但不包括创建了新的块格式化上下文的子元素。

块格式化上下文对定位 与清除浮动 很重要。定位和清除浮动的样式规则只适用于处于同一块格式化上下文内的元素。浮动不会影响其它 块格式化上下文中 元素的布局，并且清除浮动只能清除 同一 块格式化上下文中 在它前面的元素的浮动。

### viewport
视口，可视区域。

## 粘性定位

### 粘性定位位置的计算

A stickily positioned box is positioned similarly to a relatively positioned box, but the offset is computed with reference to the nearest ancestor with a scrolling box, or the viewport if no ancestor has a scrolling box.

翻译（包含自我理解）：

被粘性定位的元素的初步定位类似于相对定位，但offset会重新计算，计算参照最近的祖先滚动框，或者viewport（如果没有祖先滚动框的话）。

### 不生效条件

* 始终滚动不到想要目标位置，就提不上固定定位了。（所以也有翻译为，置顶定位，行为是相似的）
* 最近的父元素拥有高度（例如inline元素就无法拥有高度，所以不计入此列）&&

（ 高度上无法包含住sticky元素 || 最近的父元素滚出最近的祖先滚动框）

 这时都不再相对于最近的祖先滚动框固定定位了。

效果请见以下代码。

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<style type="text/css">
* {
  box-sizing: border-box;
}
​
dl {
  margin: 0;
  padding: 24px 0 0 0;
}
dt {
  background: #B8C1C8;
  border-bottom: 1px solid #989EA4;
  border-top: 1px solid #717D85;
  color: #FFF;
  font: bold 18px/21px Helvetica, Arial, sans-serif;
  margin: 0;
  padding: 2px 0 0 12px;
  position: -webkit-sticky;
  position: sticky;
  top: -1px;
}
​
dd {
  font: bold 20px/45px Helvetica, Arial, sans-serif;
  margin: 0;
  padding: 0 0 0 12px;
  white-space: nowrap;
}
​
dd + dd {
  border-top: 1px solid #CCC
}
</style>
</head>
<body>
<div>
  <dl>
    <dt>A</dt>
    <dd>Andrew W.K.</dd>
    <dd>Apparat</dd>
    <dd>Arcade Fire</dd>
    <dd>At The Drive-In</dd>
    <dd>Aziz Ansari</dd>
  </dl>
  <dl>
    <dt>C</dt>
    <dd>Chromeo</dd>
    <dd>Common</dd>
    <dd>Converge</dd>
    <dd>Crystal Castles</dd>
    <dd>Cursive</dd>
  </dl>
  <dl>
    <dt>E</dt>
    <dd>Explosions In The Sky</dd>
  </dl>
  <dl>
    <dt>T</dt>
    <dd>Ted Leo & The Pharmacists</dd>
    <dd>T-Pain</dd>
    <dd>Thrice</dd>
    <dd>TV On The Radio</dd>
    <dd>Two Gallants</dd>
  </dl>
</div>
</body>
</html>
```

### 举例

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
  <style type="text/css">
    .header {
      width: 100%;
      height: 200px;
      background: #f0f0f0;
    }
    .fix {
      width: 100%;
      height: 100px;
      background: #000;
      position: sticky;
      position: -webkit-sticky;
      top: 0px;
    }
    .content {
      width: 100%;
      height: 1000px;
      background: red;
    }
  </style>
</head>
<body>
  <header class="header"></header>
  <div class="fix"></div>
  <div class="content"></div>
</body>
</html>
```

由于没有最近的祖先滚动框，距离最近的滚动框即是body，或者说视口，所以最开始以相对定位的方式，按照普通流定位，而后根据视口重新计算offset，于是跟随移动达到其目标位置（相对于视口的 top:0），最终固定定位到视口的最上方。

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
  <title>实验</title>
  <style type="text/css">
    .header {
      width: 100%;
      height: 200px;
      background: #f0f0f0;
    }
    .fix {
      width: 100%;
      height: 100px;
      background: #000;
      position: sticky;
      position: -webkit-sticky;
      top: 0px;
    }
    .content {
      width: 100%;
      height: 1000px;
      background: red;
    }
  </style>
</head>
<body>
<div class="father">
  <header class="header"></header>
  <div class="fix"></div>
  <div class="content"></div>
  <footer class="footer"></footer>
</div>
</body>
</html>
```

虽然拥有最近的父级元素father，但是由于它不是滚动框，所以仍然没有最近的祖先滚动框，于是和上面一样基于视口计算offset，最开始以相对定位的方式，按照普通流定位，而后根据视口重新计算offset，于是跟随移动达到其目标位置（相对于视口的 top:0），最终固定定位到视口的最上方。

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
  <title>实验</title>
  <style type="text/css">
    .father {
      height: 500px;
      overflow: auto;
    }
    .header {
      width: 100%;
      height: 200px;
      background: #f0f0f0;
    }
    .fix {
      width: 100%;
      height: 100px;
      background: #000;
      position: sticky;
      position: -webkit-sticky;
      top: 0px;
    }
    .content {
      width: 100%;
      height: 1000px;
      background: red;
    }
  </style>
</head>
<body>
<div class="father">
  <header class="header"></header>
  <div class="fix"></div>
  <div class="content"></div>
  <footer class="footer"></footer>
</div>
</body>
</html>
```

虽然拥有最近的父级元素为father，并且father是滚动框，即father为最近的祖先滚动框。于是滚动时基于father计算offset，最开始以相对定位的方式，按照普通流定位，而后跟随移动达到其目标位置（相对于father的 top:0），最终固定定位。

之所以此时表现仍为视口的最上方，但这是由于father的定位是视口的最上方。

如果father的css为以下写法

```
.father {
  margin-top: 100px;
  height: 500px;
  overflow: auto;
}
```

这样的话，fix元素的最终定位就表现为视口的top:100px;

### 兼容性
MDN:

<img src="https://github.com/lovelycs/docs/blob/master/images/positionSticky/1.png">

caniuse:

<img src="https://github.com/lovelycs/docs/blob/master/images/positionSticky/2.png">

## JS实现类似效果

```
<head>
<meta charset="utf-8">
  <title>实验</title>
  <style type="text/css">
    .header {
      width: 100%;
      height: 200px;
      background: #f0f0f0;
    }
    .fix {
      width: 100%;
      height: 100px;
      background: #000;
      position: relative;
      top: 200px;
    }
    .content {
      width: 100%;
      height: 1000px;
      background: red;
    }
    .footer {
      width: 100%;
      height: 200px;
      background: green;
    }
    .sticky { position: fixed; top: 0; }
  </style>
</head>
```

```
<body>
  <header class="header"></header>
  <div class="fix"></div>
  <div class="content"></div>
  <footer class="footer"></footer>
</body>
```

```
<script type="text/javascript">
  var header = document.querySelector('.fix'); 
  var origOffsetY = header.offsetTop; 
  function onScroll (e) { 
    window.scrollY >= origOffsetY ? header.classList.add('sticky') : header.classList.remove('sticky'); 
  }
  document.addEventListener('scroll', onScroll);
</script>
```

## 分析
Q：既然移动端支持不好，为何不使用以上JS直接保证执行呢？

A：从复杂度和实现上来看，解决方案并不是很好。

* iOS 系统中 scroll event 在页面滑动中只会被触发一次，而且是在页面滚动完全结束后才会触发。

原理在于iOS下的浏览器会在页面滚动的时候，暂停所有js的执行，直到滚动停止才会继续去执行js（注意暂停了所有js的执行，所以考虑用setTimeout或setInterval也是没有用的）。

所以页面滚动时，scroll事件在iOS的浏览器下并不会持续被触发，而是在页面滚动停止后，才会去触发一次scroll事件。

在Android 2.3及以下的版本的浏览器scroll事件的响应也是跟iOS一样。

* 在这个情况下，要想实现页面滑动时实时触发 scroll event 通用的解决方案是通过 touchmove event来触发 scroll event 或者执行 scroll event handler, 但是这也不是一种完美的解决方案。

因为在touchend 后，页面由于惯性还是会滚动一段距离，而没有一种事件来监听这种惯性滚动，所以要通过这个方案来实现 iOS 中的吸顶效果并不理想。 

* 当然我也不反对去模拟 iOS 的 scroll event, 但其复杂度可想而知。 

* 而Android 2.3以上的版本中虽然有部分浏览器能持续的触发scroll事件，但由于scroll事件的回调函数执行渲染Dom频率还是赶不上滚动的频率（当然还有其他原因，总结来看就是一些性能问题），所以即使是在高版本的Android下，滚动快了，还是会看到原来fixed的元素闪跳归位。

## 判断是否支持sticky

```
// 判断是否支持sticky属性
function isSupportSticky() {
    var prefixTestList = ['', '-webkit-', '-ms-', '-moz-', '-o-'];
    var stickyText = '';
    for (var i = 0; i < prefixTestList.length; i++ ) {
        stickyText += 'position:' + prefixTestList[i] + 'sticky;';
    }
    // 创建一个dom来检查
    var div = document.createElement('div');
    var body = document.body;
    div.style.cssText = 'display:none;' + stickyText;
    body.appendChild(div);
    var isSupport = /sticky/i.test(window.getComputedStyle(div).position);
    body.removeChild(div);
    div = null;
    return isSupport;
}
```
