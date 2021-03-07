# Week2

## HTML

### Element

|Start tag | Element content   | End tag
|----------|-------------------|---------
|h1        | First Heading     | /h1
|p         | First paragraph   | /p
|br        | none              | none
|li        | List              | /li

### Formatting

* < b > - Bold text
* < u > - Baselined text
* < strong > - Important text
* < i > - Italic text
* < em > - Emphasized text
* < mark > - Marked text
* < small > - Smaller text
* < del > - Deleted text
* < ins > - Intserted text
* < sub > - Subscript text
* < sup > - Superscript text

### CSS

Three ways to be added to HTML documents:
+ Inline - using the style attribute inside HTML elements
+ Internal - using a <style> in the <head> section
+ External - by using a <link> element to link to an external CSS file

#### Inline CSS

```html
<h1 style="color:blue;">
```

#### Internal CSS

```html
<head>
<style>
body {background-color: powderblue;}
h1   {color: blue;}
p    {color: red;}
</style>
</head>
```

#### External CSS

```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
```

##### styles.css

```html
<style>
body {
  background-color: powderblue;
}
h1 {
  color: blue;
}
p {
  color: red;
}
</style>
```

#### Link to External CSS

```html
<style>
<link rel="stylesheet" href="https://www.w3schools.com/html/styles.css">

<link rel="stylesheet" href="/html/styles.css">

<link rel="stylesheet" href="styles.css">
</style>
```

#### Clours & Fonts & Sizes

```html
<style>
h1 {
  color: blue;
  font-family: verdana;
  font-size: 300%;
}
p {
  color: red;
  font-family: courier;
  font-size: 160%;
}
</style>
```

#### Border & Padding & Margin

+ Padding - inside the border
+ Margin - outside the border

```html
<style>
p {
  border: 2px solid powderblue;
  padding: 30px;
  margin: 50px;
}
<\style>
```

### List

* < li > - List item
* < ol > - Ordered list
* < ul > - Unordered list
* < dl > - Description list
* < dt > - A term in a description list
* < dd > - Details of the term in a description list

### Table

* < table > - Table
* < tr > - Row
* < th > - Header cell in a table
* < td > - Cell

#### ex
```html
<!DOCTYPE html>
<html>
<head>
<style>
table {
  font-family: arial, sans-serif;
  border-collapse: collapse;
  width: 100%;
}

td, th {
  border: 1px solid #dddddd;
  text-align: left;
  padding: 8px;
}

tr:nth-child(even) {
  background-color: #dddddd;
}
</style>
</head>
<body>

<h2>HTML Table</h2>

<table>
  <tr>
    <th>Company</th>
    <th>Contact</th>
    <th>Country</th>
  </tr>
  <tr>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td>
    <td>Germany</td>
  </tr>
  <tr>
    <td>Centro comercial Moctezuma</td>
    <td>Francisco Chang</td>
    <td>Mexico</td>
  </tr>
  <tr>
    <td>Ernst Handel</td>
    <td>Roland Mendel</td>
    <td>Austria</td>
  </tr>
  <tr>
    <td>Island Trading</td>
    <td>Helen Bennett</td>
    <td>UK</td>
  </tr>
  <tr>
    <td>Laughing Bacchus Winecellars</td>
    <td>Yoshi Tannamuri</td>
    <td>Canada</td>
  </tr>
  <tr>
    <td>Magazzini Alimentari Riuniti</td>
    <td>Giovanni Rovelli</td>
    <td>Italy</td>
  </tr>
</table>

</body>
</html>

```

## pratice 
```html
<!DOCTYPE html>
<html>
<head>
<style>
    body {background-color: #716e77;font-style: inherit;}
    h1 {color:#e79686 ;text-align: center;}
</style>
</head>
<body>

<h1><b><del>110810527</del></b></h1>
<center><img src="C:\Users\user\Desktop\picture\smile.jpg"></center>
</body>

</html>
```