# css学习 #
## 盒子模型 ## 
margin box | border box | padding box | content box 
+ 标准盒模型  
元素的总宽度 = 左外边距 + 左边框 + 左内边距 + width + 右内边距 + 右边框 + 右外边距 
+ 替代（IE）盒模型  
元素的总宽度 就是 width，width就包含了整个盒子
+ 修改盒子模型  
box-sizing: content-box(标准盒模型) | border-box（替代盒模型）
## border属性 ##
[csdn中部分属性的详解](https://blog.csdn.net/VickyTsai/article/details/103231911)  
border 是 border-width border-style border-color 三者的简写
+ border-width
  + border-top-width
  + border-right-width
  + border-bootom-width
  + border-left-width
+ border-style
  + border-top-style
  + border-right-style
  + border-bottom-style
  + border-left-style
  属性的具体值： none | hidden | dotted | soild | double | ...
+ border-color
  + border-top-color
  + border-right-color
  + border-bottom-color
  + border-left-color
+ border-top
+ border-right
+ border-bottom
+ border-left
+ border-radius
  设置元素的 边框 半径/圆角  
  可以设置一个值 也可以设置两个值，设置一个值的时候，默认第二个值和第一个值是一样的  
  会以设置的值为半径生成一个圆或者椭圆，来切割边框  
  **会影响到背景属性**
  + border-top-right-radius
  + border-bottom-right-radius
  + border-bottom-left-radius
  + border-top-left-radius





