## 选择器

以下为常用选择器：

| 选择器名称 | 选择的内容 | 示例 |
| ---- | ---- | ---- |
|元素选择器<br>(也称标签选择器或类型选择器)|所有指定类型的HTML元素|p<br>选择`<p></p>`|
|ID选择器|特定ID的元素|`#myid`<br>选择`<div id="myid"></div>`|
|类选择器|特定类的元素|`.myclass`<br>选择`<div class="myclass"></div>`|
|属性选择器|拥有特定属性的元素|`input[type="checkbox"]`<br>选择type属性为checkbox的input元素|
|伪类选择器|特定状态下的特定元素|`a:hover`表示鼠标悬停在链接上时选择`<a>`|

## 盒子模型
![盒子模型](https://github.com/wavedanger/record/blob/master/wikiImages/box.PNG?raw=true)
* 注意:在给盒子模型宽高时，需注意box-sizing为context-box,还是border-box
* 外边距合并：块级元素的上外边距和下外边距有时会合并（或折叠）为一个外边距，其大小取其中的最大者，这种行为称为外边距折叠（margin collapsing），有时也翻译为外边距合并。注意浮动元素和绝对定位元素的外边距不会折叠。
<br>下面是外边距折叠的三种基本情况：相邻元素之间、父元素与其第一个或最后一个子元素之间、空的块级元素
## 浮动
* float CSS属性指定一个元素应沿其容器的左侧或右侧放置，允许文本和内联元素环绕它。该元素从网页的正常流动(文档流)中移除，尽管仍然保持部分的流动性（与绝对定位相反）。
```
div{
float:left|right|none;浮动
clear;both;清除浮动，或者产生bfc
}
```
## 定位
## 动画
## 文本、字体
1. 字体
* 默认字体，css定义了5个常用的字体名称：serif,sans-serif,monospace,cursive,fantasy
* 字体栈，优先级从左往右
* 字体大小(font-size)，
常用单位为px(绝对单位),em(相对于父元素),rem(相对于根元素)
* 字体样式(font-style)，
normal(普通字体),italic(斜体),oblique(斜体的模拟版本)
* 字体粗细(font-weight)，
normal(普通),bold(加粗),lighter(更细),bolder(更粗),100-900(数值)
* 文本转换(text-transform)，
none,uppercase(大写),lowercase(小写),capitalize(首字母大写),full-width(全角)
* 文本装饰(text-decoration)，
none,underline(下划线),overline(上划线),line-through(删除线)
* 文字阴影(text-shadow)，
4个属性依次表示：水平偏移，垂直偏移，模糊半径，颜色
```
html{
font-size:10px;
}
p{
color:red;//颜色
font-family:arial;//字体种类
font-family:"某类字体",serif,sans-serif,monospace,cursive,fantasy//字体栈
font-size:1.4rem;//字体大小，这里为14px
font-style:italic//斜体
font-weight:bold//粗体
text-transform:uppercase//大写
text-decoration:underline//下划线
text-shadow:4px 4px 4px red//水平垂直各偏移4px，模糊4px的红色阴影
}
```
2. 文本布局
* 文本对齐(text-align)，
left(左对齐),right(右对齐),center(居中),justify(文本展开)
* 行高(line-height)，
一般推荐后接1.5-2，表示几倍的间距
* 字母和单词间距
<br>letter-spacing(字母间间距),word-spacing(单词间间距)
* 其它常用
text-indent(第一行前留水平空间),text-overflow(被隐藏的溢出内容),white-space(如何处理元素内部的空白和换行),<br>
word-break(单词内换行),direction(文本方向),text-align-last(最后一行对齐方式),<br>
text-orientation(行内文本方向),word-wrap(单词内换行),writing-mode(文本行布局为水平或垂直)
```
p{
text-align:center;
line-height:1.5;
letter-spacing:4px;
word-spacing:4px;
}
```
## 边框、圆角
## 背景、渐变