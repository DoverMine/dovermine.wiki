Welcome to the dovermine wiki!
#css伪类和伪元素的区别
###伪类
css伪类有:```link,:visited,:focus,:hover,:active```
####link
```:link```代表为访问链接的样式，所以只要你是超链接，且未被访问过，则链接都会按照你设定的样式显示，所以它的位置顺序无所谓
####visited
```:visited```代表链接访问后的样式，则链接一旦被访问，则之后它的样式就会是你所设置的visited样式
####focus 
```:focus ```代表的是获取焦点时的样式，有人说啥是获取焦点时的样式，这个我们可以通过tab键来查看，一旦链接获取了焦点，则它的样式就是你设置的focus样式
####hover
```:hover``` 代表的是你光标经过某一元素时的样式，如果将此样式放在:focus之后，则当链接获取焦点时，显示:focus样式，当光标经过此链接时，会显示hover的样式，因为hover排在后，会覆盖focus样式,如果:hover排在前，:focus排在后，则当光标获得焦点时显示:focus的样式，但当光标经过链接时，样式并未显示:hover的样式，而是继续是:focus的样式，因为应用的focus样式在hover之后，覆盖了前面的样式
####active
```:active```
代表元素被激活时的样式，也就是元素被按下时的样式，如果:active选择器与 :focus , :hover 调换位置，则显示的效果也会不同，因为排在后面的样式，会覆盖前面的样式
###伪元素
css伪元素有:```link,:visited,:focus,:hover,:active```
####