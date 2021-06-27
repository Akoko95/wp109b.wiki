# 報告
程式參考自http://www.bootstrapmb.com/item/9984
## 遊戲介紹
```
1. 數字推盤遊戲（n-puzzle）是一種最早的滑塊類遊戲，常見的類型有十五數字推盤遊戲和八數字推盤遊戲等。也有以圖畫代替數字的推盤遊戲。
2. 由一塊有凹槽的板和數個寫有數字的大小相同的方塊所組成。十五數字推盤遊戲的板上會有十五個方塊和一個大小相當於一個方塊的空位（供方塊移動之用）。而八數字推盤遊戲，為九宮格布局，有八個方塊和一個空位。
```
## 功能
```
1. 利用方向鍵控制相對應圖片方向
2. 可調節切割方塊數
3. 點擊遊戲名稱即可還原圖片
4. 可匯入用戶端的圖片檔案
```
## 實現
```js
for (var i = 3; i <= c1; i++) {
		$("<option value='" + i + "'>" + i + "</option>").appendTo($("#n1,#n2"));
	}
	//選擇了正確的圖片之後，將其存入緩存之中，並且反映出效果
	var imgurl = "img/smile.jpg"; //存圖片的base64格式的地址
	$("#img").change(function() {
		//然後假如這條數據有效，那麼久進入替換背景圖和拼圖原圖，並且在此期間禁止操作
//點擊並生成拼圖的大概流程
	//生成亂序表，然後渲染正確的圖塊以幫助正確的方向事件
function drawgame() {
		drawbox(); //將九宮格繪製到對應大小
		var arr = getarr(); //獲得隨機數組順序
		drawgrid(arr); //在九宮格中填充每個圖塊
	}
$(document).keydown(function(e) //方向鍵控制相對應圖形移動
function iswin() //判斷是否完成
	function thechange(i1, i2)
		//將i1位置的拼圖移動到i2位置
function gett2() { //取得空位置的t2
function drawgrid(arr) {
		$("#box").find(".item").remove();
		for (var i = 0; i < arr.length; i++) {
			var t1 = arr[i]; //拼圖正確位置
			var t2 = i + 1; //當前位置
			var $item = $("<div class='item' data-t1='" + t1 + "' data-t2='" + t2 + "'></div>");
			$item.appendTo($("#box"));
			$item.css(getpos(t2)) //根據當前位置將拼圖定位到正確的地方
			$item.css(setpic(t1)) //這個圖塊裡面具體是哪一部分
		}
	}
function setpic(e) {
		var x1 = e % x == 0 ? (x - 1) : e % x - 1; //取餘數得知x座標
		var y1 = parseInt((e - 1) / x) //相除得知在第幾行
function drawbg() { //更改背景
		$("#bg").css("background-image", "url(" + imgurl + ")")
	}
```
