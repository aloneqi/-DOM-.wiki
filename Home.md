Welcome to the -DOM- wiki!
### forever.js 就是一个获取和操作dom的框架，兼容IE6|7|8
用法和jQuery.js差不多，方法有
* `listToArray(classAry)一个类数组作为参数，返回一个新数组`
* `formatJSON(jsonStr)一个JSON字符串作为参数，返回一个JSON对象`
* `offset(selector)一个dom元素作为参数，返回当前元素在window窗口的位置，是一个对象name名分别是left和top`
* `win(attr,value)获取和设置浏览器的滚动条高度，第一个参数是字符串列如'scrollTop'(必须)，第二个参数Number用来设置浏览器高度(可选填)`
* `children(curEle,tagName)一个dom元素作为参数，返回一个DOM对象数组，第二个参数为Srting用来筛选dom元素，只能是标签名的Srting(可选填)`
* `prev(curEle)一个dom元素作为参数，返回当前元素上一个兄弟节点`
* `next(curEle)一个dom元素作为参数，返回当前元素下一个兄弟节点`
* `prevAll(curEle)一个dom元素作为参数，返回当前元素上面所有的兄弟节点`
* `nextAll(curEle)一个dom元素作为参数，返回当前元素下面所有的兄弟节点`
* `sibling(curEle)一个dom元素作为参数，返回当前元素上一个和下一个兄弟节点`
* `siblings(curEle)一个dom元素作为参数，返回当前元素上面和下面所有的兄弟节点`
* `index(curEle)一个dom元素作为参数，返回当前元素的索引`
* `firstChild(curEle)一个dom元素作为参数，返回当前元素下第一个开头的子元素`
* `lastChild(curEle)一个dom元素作为参数，返回当前元素下最后一个子元素`
* `append(newEle,container)第一个参数为新的dom元素，第二个参数为根元素节点，作用把新的元素添加到根元素下面的子元素后面`
* `prepend(newEle,container)第一个参数为新的dom元素，第二个参数为根元素节点，作用把新的元素添加到根元素下面的子元素最前面`
* `insertBefore(newEle,oldEle)第一个参数为新的dom元素，第二个参数为旧的元素节点，作用把新的元素添加到旧的元素上面，成为兄弟元素`
* `insertAfter(newEle,oldEle)第一个参数为新的dom元素，第二个参数为旧的元素节点，作用把新的元素添加到旧的元素下面，成为兄弟元素`
* `hasClass(curEle,className)一个dom元素作为参数，第二个参数string类型的class类名，判断当前元素是否有这个class类名`
* `addClass(curEle,className)一个dom元素作为参数，第二个参数string类型的class类名，当前元素添加class类名`
* `removeClass(curEle,className)一个dom元素作为参数，第二个参数string类型的class类名，当前元素移除class类名`
* `getElementsByClass(strClass,context)第一个参数string类型的class类名，不同class类名要用空格隔开，第二个参数如果不填默认document，也可以是dom元素，但是只会返回当前dom元素的子元素下的包含strClass的dom元素数组`
* `css(curEle,...)一个dom元素作为参数，第二个参数必填，是string类型的css样式的属性name，作用获取css的样式；第三个参数是string类型的css样式的属性值(可选)，作用设置css样式`
> 需要例如forever.children(curEle,tagName)这样来使用

***

### 还有自己写的animation方法
> 需要例如foreverAnimation(curEle, options, duration, effect, callBack)这样来使用
* `curEle为一个dom元素`
* `options是一个对象，name名是符合JS写法的css样式的属性名，值是css样式的属性值`
* `duration 可以是回调函数，如果是回调函数，默认400毫秒的运动时间，运动轨迹是匀速运动`
* `effect 可以是string、Array、function，(如果是回调函数，默认400毫秒的运动时间，运动轨迹是匀速运动);(如果是string,运动轨迹有Linear、Quad、Cubic、Quart、Quint、Sine、Expo、Circ、Elastic、Back、Bounce可选择，但是模式只能是easeIn);(如果是数组例如['Quad','easeOut'],模式一共有easeIn、easeOut、easeInOut可选)`
* `callBack 回调函数`
***
### 还有一个就是用来进行事件绑定的eventBind.js，兼容IE6|7|8
* `aelt.on(ele,type,fn)第一个参数是dom节点，第二个参数填string类型的事件必须要去掉on,第三个参数就是回调函数，作用就是事件绑定`
* `aelt.off(ele,type,fn)第一个参数是dom节点，第二个参数填string类型的事件必须要去掉on,第三个参数就是回调函数，作用就是取消事件绑定`