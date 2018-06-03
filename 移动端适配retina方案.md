## 概念：物理像素、设备独立像素、设备像素比
物理像素：手机屏幕上的最小显示单元

设备独立像素（密度无关像素）：程序使用的虚拟像素，如css给定的px

设备像素比（dpr）：物理像素/设备独立像素。

我对dpr的理解：以px为例，即将1px细化为几分来显示。如dpr=2，即将1px细化为2份来显示。

正常情况下，1px在任何dpr的设备上，都显示为同等大小，只不过细化程度不一样。由此也就解释了为什么不同大小的图片在设备上显示的清晰度不同。

## 举例
### 图片清晰度问题
使图片保持清晰度的方式就是，是的位图像素点和物理像素点一一对应。可以大致理解为，尽可能使1px只细化为1份来显示。

实际应用：希望显示的图片大小为200*200这么大，所以img{ width:200px; height:200px; }。

假设提供一张200*200的图片，分别在dpr为1和为2的设备上展示。

首先因为你设置了图片的显示大小为200*200，所以两个设备上的大小相同，皆为200*200。

不同的是，在dpr为1的设备上，1px在物理像素上只被分为1份，也就是说完成了位图像素点和物理像素点的一一对应。

而在dpr为2的设备上，1px在物理像素上为2份，即会被分为两份来展示，显示效果相当于将它在dpr为1的设备上拉伸为了一张400*400的图片。所以图片会展示模糊。

那如果我提供的是400*400的图片，分别在dpr为1和2的设备上展示呢。

同上因为你设置了图片的显示大小为200*200，所以两个设备上的大小相同，皆为200*200。

此时你完成了dpr为2的一一对应，即显示效果清晰。

而在dpi为1的设备上，由于你希望将一张400*400的图像显示为200*200的效果，此时相当于一个物理像素上要挤上两个px。

设备会根据自己的算法进行色块的显示，所以会造成一些色彩或者锐利度的缺失。

不同图片在不同dpr上的显示效果总结，如下表。

|  dpr  |  小图（适配1）  |  大图（适配2）  |
| ---  | ---  | ---  |
|  1  |  清晰  |  有色差/缺失锐利度  |
|  2  |  模糊  |  清晰  |

完善应用：由此可见，最好的方式依然是在不同dpr设备上提供不同大小的图片。

### border: 1px; 的问题
刚才反复提到过，其实对于不同设备处理px上都是保持显示大小为相同的这种情况的。但为什么总觉得dpr越大而border: 1px; 的显示效果越大呢？

其实dpr越大那么显示的物理像素就越多，视觉效果上而言可能就越大。

仍然以dpr分别为1和2举例。dpr=1，相当于展示1px就是1个物理像素；dpr=2，展示1px就是两个物理像素。而我们视觉效果上可能希望，一直展示的是1个物理像素。

那么也就是说，在dpr为2的情况下，我们是可以设置borer为0.5px的。但是dpr为1的设备不能识别展示，我们就会发现border消失了。

处理结果：<meta name="viewport" content="width=640,initial-scale=0.5,maximum-scale=0.5, minimum-scale=0.5,user-scalable=no">

相当于，我们使显示效果固定在了1px对应一个物理像素。现在就是我们经常在项目中看到的效果了。

 同样大小200*200，在dpr越大的设备上显示的越小。接下来我们会处理这样的问题。

### 多屏适配问题
大部分情况下，我们希望还原视觉稿的效果。希望在不同的屏幕上看到的效果是相同的，不会与太大差别。

尤其是font-size，一般我们希望它在任何一个屏幕上展示的大小是同样大的。于是我们需要继续解决问题。

可以观看CSS3中的rem属性，官方给的定义是：font size of the rootelement

所以我们需要做的就是动态改变html的font-size的值，以它为基准衡量整个设备上应该如何适应。定义的这个font-size就是1rem的大小。

```
var dpr, rem, scale;
var docEl = document.documentElement;
var fontEl = document.createElement('style');
var metaEl = document.querySelector('meta[name="viewport"]');
​
dpr = window.devicePixelRatio || 1;
rem = docEl.clientWidth * dpr / 10;
scale = 1 / dpr;
​
​
// 设置viewport，进行缩放，达到高清效果
metaEl.setAttribute('content', 'width=' + dpr * docEl.clientWidth + ',initial-scale=' + scale + ',maximum-scale=' + scale + ', minimum-scale=' + scale + ',user-scalable=no');
​
// 设置data-dpr属性，留作的css hack之用
docEl.setAttribute('data-dpr', dpr);
​
// 动态写入样式
docEl.firstElementChild.appendChild(fontEl);
fontEl.innerHTML = 'html{font-size:' + rem + 'px!important;}';
​
// 给js调用的，某一dpr下rem和px之间的转换函数
window.rem2px = function(v) {
    v = parseFloat(v);
    return v * rem;
};
window.px2rem = function(v) {
    v = parseFloat(v);
    return v / rem;
};
​
window.dpr = dpr;
window.rem = rem; 
```

### mixin

```
 // 例如: @include px2rem('height',300);
 // 随dpr适配
 @mixin px2rem($name, $px){
    #{$name}: $px / 75 * 1rem;
 }
 // 对于文字我们可能希望不以rem展示，那样就差别比较大
 // 不同dpr下显示相同大小
@mixin px2px($name, $px){
    #{$name}: round($px / 2) * 1px;
    [data-dpr="2"] & {
        #{$name}: $px * 1px;
    }
    // for mx3
    [data-dpr="2.5"] & {
        #{$name}: round($px * 2.5 / 2) * 1px;
    }
    // for 小米note
    [data-dpr="2.75"] & {
        #{$name}: round($px * 2.75 / 2) * 1px;
    }
    [data-dpr="3"] & {
        #{$name}: round($px / 2 * 3) * 1px
    }
    // for 三星note4
    [data-dpr="4"] & {
        #{$name}: $px * 2px;
    }
}
```