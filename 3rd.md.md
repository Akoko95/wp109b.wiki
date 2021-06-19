### CSS

#### Selector

```html
1. 
#名稱{};
<p id="名稱">段落</p>
(It is Best to be use only ONCE!)

2.
.名稱{};
<h1 class="名稱">標題</p>
<p class="名稱">段落</p>

3.
*{};
(Apply to all layouts)

4.
p#名稱{};
<p id="名稱">段落</p>
(Contain both p & id can run) (It is Best to be use only ONCE!)

5.
p.名稱{};
<h1 class="名稱">標題</p> (X)
<p class="名稱">段落</p> (O)

6.
<p class="名稱 名稱">段落</p>
(Apply 2 class)

7. /*註解*/ 
```


#### Background
```html
<style>
#example1 {
  background-image: url(img_flwr.gif), url(paper.gif);
  background-position: right bottom, left top;
  background-repeat: no-repeat, repeat;
}

#example1 {
  background: url(img_flwr.gif) right bottom no-repeat, url(paper.gif) left top repeat;
}

#div1 {
  background: url(img_flower.jpg);
  background-size: contain;
  background-repeat: no-repeat;
}

#div2 {
  background: url(img_flower.jpg);
  background-size: cover;
  background-repeat: no-repeat;
}


.hero-image {
  background: url(img_man.jpg) no-repeat center;
  background-size: cover;
  height: 500px;
  position: relative;
}
</style>
```

```md
1. name {opacity:n; (0<=n<=1)} 
   (透明度)

2. name {background-image:url(" ")}

3. name {background-repeat:repeat-x;}

4. name {background-repeat:no-repeat;}

5. name {background-position:  } (center/right/left)

```


#### Border
```md
1. name {border-style: solid;}

2. name {border-width:10xp;}

3. name {border-width:10xp 10xp;} (:上下 前後;)

4. 
name {
  border-top-style: ;
  border-right-style: ;
  border-bottom-style: ;
  border-left-style: ;
}

5. name {border: 10px style color;} (Apply to all)

6. name {border: 10px style color/#RGB;}  (Add border for name-object)

7. table {border-collapse: collapse;}  (框線合併)

8. name :nth-child(even/odd) {background-color: color/#RGB;}  (even/odd change color)

9. 
name {
 margin-top: 10px;
 margin-bottom: 10px;
 margin-right: 10px;
 margin-left: 10px;
}
(blank-outside)

10. 
name {
padding-top: 10px;
padding-right: 10px;
padding-bottom: 10px;
padding-left: 10px;
}
(blank-inside)

11. name {padding/margin: 10px;} 

12.
name {
height: 100px;
width: 100px;
}
(Fixed height and width)

13. name {outline-style:solid;} 

```

#### Border Style
```md
1. dotted (...)
2. dashed (---)
3. solid 
4. double (===)
5. groove (3D)
6. ridge (3D)
7. inset (3D) outset (3D)
8. none (X)
9. hidden (X)
10. mix 
```