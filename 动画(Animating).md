# 动画(Animating)[原文](https://svgjs.com/docs/2.7/animating/)
是元素动起来和使用`attr()`方法来操作元素是一模一样的，唯一的区别是需要多使用一个`animate`方法

## 方法链
这里需要注意的是`animate`方法不会返回一个目标元素而是一个SVG.FX的是实例。让我们来看下如下方法：

首先是`attr()`
```
rect.animate().attr({ fill: '#f03'});
```

然后是`x()`，`y()`和`move()`方法
```
react.animate().move(100, 100)
```

然后是`cx()`，`cy()`和`center()`方法：
```
rect.animate().center(200, 200);
```

或者是用于变形的方法
```
rect.animate().rotate(45).skew(25, 0);
```

你也可以在`attr()`方法中使用非数值型单位的值的来写动画
```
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
```
function(pos) {return (-Math.cos(pos * Math.PI)/2) + 0.5;}
```
有关更多关于动画加速类型的问题，请查阅[svg.easing.js](https://github.com/svgdotjs/svg.easing.js)插件的github地址。

## 动画animate
`returns` SVG.FX
```
rect.animate().move(150,150)
```
`animate()`方法会使用到3个参数，第一个是`duration`(耗时)，第二个是`ease`(动画类型)，第三个是`delay`(延时)
```
rect.animate(2000, '>', 1000).attr({fill: '#f03'});
```

另外一个可选项是传一个对象进去：
```
rect.animate({ease: '<', delay; '1.5s'}).attr({fill: '#f03'});
```
默认情况下`duration`将会被设置到`1000`， `ease`类型是`<>`；