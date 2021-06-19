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

```html
1. n {opacity:n; (0<=n<=1)} 
   (透明度)

2. n {background-image:url(" ")}

3. n {background-repeat:repeat-x;}

4. n {background-repeat:no-repeat;}

5. n {background-position:  } (center/right/left)

```