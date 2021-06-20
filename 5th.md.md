## JS
### Declare variables
```js
var a;
```
### Output
```js
console.log("xxx")
```
### for-of
```js
var a=[1,2,3,4,5,6,7];
for (var n of a) {console.log("n=", n);}
```
```js
n= 1
n= 2
n= 3
n= 4
n= 5
n= 6
n= 7
```
### for-in
```js
var a=[ 1, 2, 3, 4, 5, 6, 7 ];
for (var i in a) {console.log("a[%s]=%d", i, a[i]);}
```
* %s=index
### String
```js
1. str. substr(a,b)
   //從b個開始取出長度為a的子字串(Start from 0)
2. str. substring(a,b) 
   // 取從a個開始到b個之前的子字串。(<b)
3. str. length
4. str. toUpperCase()
   // a>>A
5. str. toLowerCase()
   // A>>a
6. str. trim() 
   // Remove the blanks in the front and the back
7. str1. concat(str2)
   // str2+str1
8. str. charAt(n) 
   // 取出str第n個字元
9. str. charCodeAt(n) 
   // 取出str第n個字元的unicode
10. str. slice(n) 
   // 切出第n個之後的str
```
### Array
```js
1. array. push(a) 
   // Push a to the end of the array
2. array. concat([1,2,3]) 
   // Connect two array and return 
   ( Will not change the content of the original string )
3. array2=array1.concat([1,2,3]) 
   // After connecting the two arrays, return, and use the string b to record the new array
   ( Will not change the content of the original string of array1 )
4. array. join(':') 
   // Connect the array with ":" into a string.
5. array. join() 
   // Connect the array to a string ( Default: connection symbol is ",")
6. array. pop() 
   // Pop up the last element of the array
7. array. reverse()
   // Reverse the array (Original array changed)
8. array. shift()
   // Take an element from the front of the array (The first element will be deleted)
9. array. slice(a,b)
   // Call the sub-array between the a-th and the b-th (Not including a )
10. array. sort()
   // Sort the array (Default: from small to large)
```
```js
> b=[ 1, 2, 3, 4, 5, 6, 7, 8 ]
> r=b.splice(1,3, "a", "b", "c", "d")  // After removing the specified (1,3) interval, insert the following elements.
[ 2, 3, 4 ]
> r                                    // (1,3) in the interval (2,3,4) is removed
[ 2, 3, 4 ]
> b                                    // Insert "a", "b", "c", and "d"
[ 1, 'a', 'b', 'c', 'd', 5, 6, 7, 8 ]
```