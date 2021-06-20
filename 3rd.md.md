## CSS

### Selector

```html
1. 
  # Name{};
  <p id="Name"> Paragraph </p>
  (It is Best to be use only ONCE!)

2.
  . Name{};
  <h1 class="Name"> Title </p>
  <p class="Name"> Paragraph </p>

3.
  *{};
  (Apply to all layouts)

4.
  p# Name{};
  <p id="Name"> Paragraph </p>
  (Contain both p & id can run) (It is Best to be use only ONCE!)

5.
  p. Name{};
  <h1 class="Name"> Title </p> (X)
  <p class="Name"> Paragraph </p> (O)

6.
  <p class="Name Name"> Paragraph </p>
  (Apply 2 class)

7.
  /*註解*/ 
```


### Background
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
1. Name {
    opacity: n; (0<=n<=1)
  } 
   (透明度)

2. Name {
    background-image: url(" ")
  }

3. Name {
    background-repeat: repeat-x;
  }

4. Name {
    background-repeat: no-repeat;
  }

5. Name {
    background-position:  
   } (center/right/left)

```


### Border
```md
1. 
  Name {
    border-style: solid;
  }

2. 
  Name {
    border-width:10xp;
  }

3. 
  Name {
    border-width:10xp 10xp;
  } 
  (:上下 前後;)

4. 
  Name {
    border-top-style: ;
    border-right-style: ;
    border-bottom-style: ;
    border-left-style: ;
  }

5. 
  Name {border: 10px style color;} 
  (Apply to all)

6. 
  Name {
    border: 10px style color/#RGB;
  } 
  (Add border for name-object)

7. 
  table {
    border-collapse: collapse;
  } 
  (框線合併)

8. 
  Name :nth-child(even/odd) {
    background-color: color/#RGB;
  } 
  (even/odd change color)

9. 
  Name {
    margin-top: 10px;
    margin-bottom: 10px;
    margin-right: 10px;
    margin-left: 10px;
  }
  (blank-outside)

10. 
  Name {
    padding-top: 10px;
    padding-right: 10px;
    padding-bottom: 10px;
    padding-left: 10px;
  }
  (blank-inside)

11. 
  Name {
    padding/margin: 10px;
  } 

12.
  Name {
    height: 100px;
    width: 100px;
  }
  (Fixed height and width)

13. 
  Name {
    outline-style: solid;
  } 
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

### Text
```md
1. 
  Name {
    color: color/#RGB;
  }
  (Change the color of the marked)

2. 
  Name {
    text-align: Position;
  } 
  (Change the position of the marked)
  (Position: center/left/right)

3.
  Name {
    direction: rtl;
    unicode-bidi: bidi-override;
  }
  (Turn the word upside down)

4.
  img {
    vertical-align: Position;
  } 
  (Change the position of the photo between the words)
  (Position: top/middle/bottom)

5.
  Name {
    text-decoration: none;
  }
  ( X underline )

6.
  Name {
    text-decoration: Position;
  }
  (Put the underline of the word at the specified position)
  (Position: overline/line-through/underline)

7.
  Name {
    text-transform: uppercase/lowercase/capitalize;
  }
  ( a>>A / A>>a / fist word>>A )

8.
  Name {
    text-indent:10px;
  }
  (Leave blank at the beginning)

9.
  Name {
    letter-spacing: 10px;
  }
  (Adjust the size between words)

10.
  Name {
    line-height: n;
  }
  (Word spacing)

11.
  Name {
    font-family: Monaco;
  }
  (Font)
```
#### Font
```md
1. 
  Name {
    font-style: normal/italic/oblique ;
  } 
  ( 預設 / 斜體 / 斜體 )

2. 
  Name {
    font-weight: normal/bold/lighter ;
  }
  ( 預設 / 粗 / 細 )

3. 
  Name {
    font-variant: normal/small-caps;
  } 
  ( 正常 / 小型大寫字體 )

```

### Link
```md
1. 
  Name: link/visited/hover/active { color: black; }
  (URL type color)
  (未點進去/點進去/移動到上面/點擊)

2. Name: link/visited/hover/active { background-color: black; } 
  (URL type background color)
  (link/visited/hover/active 未點進去/點進去/移動到上面/點擊)

```

### List
```md
1. 
  Name { list-style-type: Type; } 
  (Number the list)

2. 
  Name { list-style-image: url('Photo's url'); } 
  (Change the number to a photo)

3. 
  Name { list-style-position: Position; }
  (Put the number in the designated position)
```

#### Position
```md
 div{ position: Type; } 
  (Place the box in the designated position)

```