# scrollIntoView 页面跳转到指定元素

**语法**  
```js
element.scrollIntoView(); // 等同于 element.scrollIntoView(true)
element.scrollIntoView(alignToTop); // Boolean 型参数
element.scrollIntoView(scrollIntoViewOptions); // Object 型参数
```
**参数**  
**alignToTop**可选  
一个Boolean值：  
&emsp;如果为true，元素的顶端将和其所在滚动区的可视区域的顶端对齐。相应的 scrollIntoViewOptions: {block: "start", inline: "nearest"}。这是这个参数的默认值。  
&emsp;如果为false，元素的底端将和其所在滚动区的可视区域的底端对齐。相应的scrollIntoViewOptions: {block: "end", inline: "nearest"}。  

**scrollIntoViewOptions** 可选   
&emsp;一个包含下列属性的对象：  
&emsp;behavior 可选  
&emsp;&emsp;定义动画过渡效果， "auto"或 "smooth" 之一。默认为 "auto"。  
&emsp;block 可选  
&emsp;&emsp;定义垂直方向的对齐， "start", "center", "end", 或 "nearest"之一。默认为 "start"。  
&emsp;inline 可选  
&emsp;&emsp;定义水平方向的对齐， "start", "center", "end", 或 "nearest"之一。默认为 "nearest"。  

**示例**  
```js
var element = document.getElementById("box");
element.scrollIntoView();
element.scrollIntoView(false);
element.scrollIntoView({block: "end"});
element.scrollIntoView({behavior: "smooth", block: "end", inline: "nearest"});
```
[文档地址](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/scrollIntoView)  