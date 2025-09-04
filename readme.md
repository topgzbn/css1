# 1.css3介绍
概述：给网页增加样式
# 2.css3选择器
## 2.1基础选择器

|       | 语法     | 作用                | 特点         | 场景         |
| ----- | ------ | ----------------- | ---------- | ---------- |
| 类选择器  | .+类名   | 选择class属性的一个或多个元素 | 可以使用多次     | 可修改样式将多次使用 |
| id选择器 | #+id名  | 选择特定id属性的唯一元素     | 统一页面id不能重复 | 主要与js交互    |
| 标签选择器 | p div等 | 给指定的标签添加样式        | 匹配标签       |            |
| 通用选择器 | *      | 给全局的标签添加样式        | 作用于全局      |            |
## 2.2关系选择器

|         | 语法  | 范围         |
| ------- | --- | ---------- |
| 后代选择器   | A B | 所有后代       |
| 子代选择器   | A>B | 直接子元素      |
| 邻接兄弟选择器 | A+B | 紧邻的下一个同级元素 |
| 通用兄弟选择器 | A~B | A之后的所用同级元素 |
### 2.2.1文本样式
字体样式：

| 属性              | 值                                                                                                     |
| --------------- | ----------------------------------------------------------------------------------------------------- |
| color           | 单词(red...)、十六进制(#0DFC00)、rgb(或者rgba,如rgba(255,0,0,0.3))                                               |
| font-family     | 属性值用逗号隔开。浏览器会选择列表中第一个该计算机上有安装的字体,如Helvetica Neue,Helvetica,Arial,Microsoft Yahei                      |
| font-size       | 字体大小，像素px                                                                                             |
| font-style      | 打开或者关闭文本斜体 normal: 将文本设置为普通字体 (将存在的斜体关闭)  italic: 如果当前字体的斜体版本可用，那么文本设置为斜体版本                           |
| font- weight    | 设置文字粗体大小，normal/bold;或者数字值(100-900之间，常用400和700)                                textdecoration oration |
| text-decoration | none: 取消文本装饰  underline: 下划线  overline：上划线  line-through：穿过文本的线                                       |

字体简写：font-style font-weight font-size/line-height font-family;

文本布局：

| 属性             | 值                                                          |
| -------------- | ---------------------------------------------------------- |
| text-align     | 文本对齐方式 p { text-align: center; }                           |
| text-indent    | 首航文本缩进量 p{ text-indent: 2em; }                             |
| letter-spacing | 文本中字符之间的间距h1 { letter-spacing: 2px; }                      |
| line-height    | 文本行与行之间的垂直距离(像素或倍速)，行高等于高，单行文字垂直居中 p { line-height: 1.6; } |
单行文字垂直居中原理：行高=盒子高度(上间距+文字+下间距)
##  2.3分组选择器
场景：多个选择器具备同样样式---eg：div,p{}
## 2.4伪类选择器
### 2.4.1状态伪类选择器
链接伪类：

| 链接伪类      | 作用         |
| --------- | ---------- |
| a:link    | 未访问链接的默认样式 |
| a:visited | 已访问链接的样式   |
| a:hover   | 鼠标悬停链接的样式  |
| a:active  | 链接点击未松手的状态 |
### 2.4.2用户行为伪类选择器

| 动态伪类   | 作用          |
| ------ | ----------- |
| :hover | 鼠标经过元素      |
| :focus | 获取焦点的元素(表单) |

### 2.4.3结构伪类选择器
根据元素位置选择目标元素
- :first-child：一组兄弟元素中的第一个元素
- :last-child：一组兄弟元素中的最后一个元素
- :nth-child(n)：一组兄弟元素列表中第n个元素
  n取值：数字/关键字(odd even)/公式
   公式：3n 3的倍数，第3  6 9 ..个元素
   n+2第2个及后面的元素
   -n+3前面3个元素
      
### 2.4.4表单伪类选择器
场景：
- 表单按钮禁用的时候，调整颜色。
- 复选框选中修改样式

| 表单伪类      | 作用          |
| --------- | ----------- |
| :disabled | 表单禁用        |
| :checked  | 选中状态，单选复选按钮 |
## 2.5伪元素选择器
特点：使用 ::
- 选择特定部分
  ::first-line：选择首行
  ::first-letter：首字母
  ::placeholder：选择input或者textarea占位符
- 插入内容
  ::before元素内插入伪元素，作为第一个元素
  ::after元素内插入伪元素，作为最后一个元素
  before和after是插入的伪元素，必须使用content属性，不能省略，可用''代替
## 2.6属性选择器
属性选择器
作用
[属性]：匹配包含指定属性的元素

[属性=值]：匹配属性值等于指定值的元素

[属性^=值]：匹配属性值以指定字符串开头的元素

[属性$=值]：匹配属性值以指定字符串结尾的元素

[属性*=值]：匹配属性值任意位置包含指定子串的元素

**==大总结==**：
选择器优先级排序：
- !important
- 内联样式
- ID选择器
- 类/属性/伪类
- 类型(标签)/伪元素
- 通配符
# 3.盒子模型
概述：盒子内容、内边距、边框、外边框四部分构成

| 区块盒子block                 | 行内盒子inline        |
| ------------------------- | ----------------- |
| width height有效            | 宽高无效              |
| 换行                        | 不换行               |
| 不设置宽度则默认和是父元素空间的<br>100%。 | 垂直方向的内边距、外边距不起效果。 |
| 内边距、<br>外边距和边框会撑大元素。      | 水平方向的内边距、外边距会有效果  |
| div p h table等            | span a 等          |
## 3.1边框
**普通边框：**

border: border-width  border-style border-color;

border-width：上右下左(top right bottom left可单独设置)

border-style：dotted点状  solid实线  dashed虚线等

border-color：十六进制、rgb等...

**圆角边框：**
border-radius:左上  右上  右下  左下
补充：
- 过渡：transition:  过渡属性 过渡时间;
## 3.2内边距
padding：上右下左(top right bottom left可单独设置)
## 3.3外边距
margin：上右下左(top right bottom left可单独设置)
总结：
-  行内盒子的宽高无效 
- 行内元素设置宽度和高度也无效
- margin： 0  auto可设置水平居中
- 块级盒子必须有宽度，或是来自父级的宽度
- 外边距合并：上下两个盒子距离会取外边距较大的值
**注意：**
高度塌陷：给内部盒子模型添加上下外边距导致外部盒子也跟着移动
解决方案：
- 给外部盒子加上边框
- 给父盒子加内边距
- 给父盒子加overflow：hidden
**补充：**
width和height可以给盒子设置宽高，但是内边距和边框都会导致变大，所以一般会用box-sizing：border-box来计算
## 3.4盒子背景
### 3.4.1属性：
- background-color: red;
- background-image: url(./img/ldh.png);
- background-repeat：repeat;
- background-position: 50px 10px; (x y （ 如 center top， 或者px、 %单位）)
- background-size: 100px 100px; (auto cover  contain  或者跟px、 %)
- background-attachment: fixed;  (scroll （ 默认 滚动的） 、 fixed(固定）)
复合使用：background: 颜色 图片 重复 固定 位置/尺寸 ;
### 3.4.2线性渐变与径向渐变：       
- background: linear-gradient(180deg, pink 0%,  red 100%); 
- background-image: linear-gradient(180deg, pink  0%, red  100%);
- background: radial-gradient(180deg, pink 0%,  red 100%); 

使用案例：
```css
      /* 渐变背景文字 */

      background-image: linear-gradient(97deg, #0096FF, #BB64FF 42%, #F2416B 74%, #EB7500);

      /* -webkit- 前缀  谷歌浏览器老版本的兼容性写法 */

      -webkit-background-clip: text;

      /* 背景裁剪 以文字的形式裁剪 */

      background-clip: text;

      /* 文本填充颜色 为透明 */

      -webkit-text-fill-color: transparent;
```
### 3.4.3盒子阴影
box-shadow: X 轴偏移量 Y 轴偏移量 模糊半径 扩散半径 颜色

例： box-shadow: rgba(0, 0, 0, 0.1) 0px 15px 30px;
### 3.4.4文字溢出
单行文字溢出显示省略号： 
- text-overflow: ellipsis; 文字溢出显示省略号 
- white-space: nowrap; 文字不换行 
- overflow: hidden; 元素溢出时隐藏

多行行文字溢出显示省略号：
```css
    .box{

      width: 200px;

      height: 48px;

      background-color: rgb(136, 136, 156);

      /* 旧版弹性盒子布局 */

      display: -webkit-box;

       /* 弹性盒子垂直方向布局 */

      -webkit-box-orient: vertical;

      /* 限制行数 高度可设置为内容的总高度*/

      -webkit-line-clamp: 2;

      /* 超出部分省略号 */

      text-overflow: ellipsis;

      /* 隐藏超出部分 */

      overflow: hidden;

    }
```

### 3.4.5精灵图
通过改变背景图位置
background-position: -100px -100px;   精灵图的x轴y轴移动的像素

**注意：**
x轴向右为正  y轴向下为正


