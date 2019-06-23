# 动画(Animating)[原文](https://svgjs.com/docs/2.7/animating/)
是元素动起来和使用`attr()`方法来操作元素是一模一样的，唯一的区别是需要多使用一个`animate`方法

## Method chain(方法链)
这里需要注意的是`animate`方法不会返回一个目标元素而是一个SVG.FX的是实例。让我们来看下如下方法：

首先是`attr()`
```js
rect.animate().attr({ fill: '#f03'});
```

然后是`x()`，`y()`和`move()`方法
```js
react.animate().move(100, 100)
```

然后是`cx()`，`cy()`和`center()`方法：
```js
rect.animate().center(200, 200);
```

或者是用于变形的方法
```js
rect.animate().rotate(45).skew(25, 0);
```

你也可以在`attr()`方法中使用非数值型单位的值的来写动画
```js
rect.attr('x', '10%').animate().attr('x', '50%');
```

## Easing（动画加速类型）
以下是可以提供的所有动画类型
- `<>`: ease in and out
- `>`: ease out
- `<`: ease in
- `-`: linear
- `=`: external control
- 自定义方法
以下是一个默认函数`<>`ease in and out的实现代码
```js
function(pos) {return (-Math.cos(pos * Math.PI)/2) + 0.5;}
```
有关更多关于动画加速类型的问题，请查阅[svg.easing.js](https://github.com/svgdotjs/svg.easing.js)插件的github地址。

## animate(动画)
`returns` SVG.FX
```js
rect.animate().move(150,150)
```
`animate()`方法会使用到3个参数，第一个是`duration`(耗时)，第二个是`ease`(动画类型)，第三个是`delay`(延时)
```js
rect.animate(2000, '>', 1000).attr({fill: '#f03'});
```

另外一个可选项是传一个对象进去：
```js
rect.animate({ease: '<', delay; '1.5s'}).attr({fill: '#f03'});
```
默认情况下`duration`将会被设置到`1000`， `ease`类型是`<>`；

你可以通过`animate`进行链式操作：
```js
rect.animate({ ease: '<', delay: '1.5s'}).attr({fill: '#f03'}).animate().dmove(50,50);
```

## situation(情景)

`returns` object

当前动画的的situation(环境)是存储在`situation`对象中
```
rect.animate(3000).move(100, 100);
rect.fx.situation;
```js
可以获得以下值
- `start`（毫秒级别的开始时间）；
- `play`（动画是否在运行；true/false）；
- `pause`（最后一个动画停止时的时间）；
- `duration`（设置的动画耗时）；
- `ease`（设置的动画类型的计算）；
- `finish`（开始+耗时）；
- `loop`（当前的一个循环，如果是一个数字的话就是倒计时，一共有true，false，数字三种返回值）；
- `loops`（如果是一个数字，就是总的循环数，一共有true，false，数字三种返回值）；
- `reverse`（一个动画是否重复播放）；
- `reversing`（true的话就是当前正在循环中，否则就是false）；

### taget()（目标）
`returns` SVG.Element
taget方法返回的是被应用动画的元素。
```js
rect.fx.target() // returns rect
```

## Controlling（控制）
### finish() （动画完成）
`returns` itself
这个方法就是结束整个动画链，所有值都被设置为相应的结束值，并且每个情况都被执行。
```js
rect.animate().move(200, 200).animate().dmove(50, 50).size(300, 400);
rect.finsih(); // rect at 250,250 with size 300,400
```

### pause() 【动画暂停】
`returns` itself
直接了当的暂停了动画
```js
rect.animate().move(200, 200);
rect.mouseover(function(){this.pause()});
```

### play() 【动画播放】

`returns` itself;

将会把一个暂停了的动画重新开启

```js
rect.animate().move(200, 200);
rect.mouseover(function(){ this.pause(); });
rect.mouseout(function(){ this.play(); });

### reverse() 【动画反转】
returns items;
切换动画方向，或者指定动哈的方向
```js
// will run from 100, 100 to rects initial position
rect.animate(3000).move(100, 100).reverse();

// sets direction to backwards
rect.animate(3000).move(100, 100).reverse(true);

// sets direction to frowards (same as not calling reverse ever)
```
### stop() 【停止】
return iteself
这个方法有两个参数，如果你只是想要停止一个动画，只需要调用`stop()`方法
接下来我们来看下它的两个参数
- jumpToEnd: 直接跳到动画最末
- clearQueue: 队列中所有的动画
```js
rect.animate().move(200, 200);
rect.stop();
// or e.g
rect.stop(true)
```
