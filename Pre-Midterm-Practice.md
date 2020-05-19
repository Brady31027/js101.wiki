```html
<!DOCTYPE html>
<html>
    <head>
        <title> Pre-Midterm </title>
        <meta charset="UTF-8">
        <style>		#three { color: #777; }
        </style>
        <script>
            function checkGrade(rating) {
                switch (rating) {
                    case "A":
                    case "a":
                        window.alert("Highest Quality");
            		break;
                    case "B":
                    case "b":
            	        window.alert("Keep working, you'll get there.");
                        break;					
            	    case "C":
                    case "c":
            		window.alert("Squeaking by");
                        break;					
            	    case "D":
            	    case "d":
            		window.alert("Not so good");
                        break;					
            	    case "F":
            	    case "f":
            		window.alert("Uh Oh");
            		break;
            	    default:
            		window.alert("None of the above. Answers should be A, B, C, D or F");
                }
	    }
            function countAndPrint() {
                //this function counts from startCnt to 10
                //but can you make it print without erasing Part 1?
		//advanced, can you make it only print the numbers once even if you click start again?
                var spanCount = document.getElementById("count");
                for (var counter = 0; counter < 10; counter++) {
                    var existingValue = spanCount.innerText;
                    existingValue += counter;
                    spanCount.innerHTML = "<p>"+ existingValue+ "</p>";	       
		}
            }
            function clearCount() {
                var spanCount = document.getElementById("count");
                spanCount.innerHTML = "";
            }
	    	
            function rolloverPartThree(myLocalVariable) {
                document.getElementById(myLocalVariable).style.color = "#600";
            }
            function rolloutPartThree(myLocalVar) {
		document.getElementById(myLocalVar).style.color = "#777";
            }
        </script>
    </head>
    <body>
        <h2>
            Part One 
        </h2>
        <p>
           Type an expected letter grade and what the rating is for it. Consider upper and lower case input when you fix this. 
        </p>
        <form name="grade">
            <input type="text" name="rating">
            <input type="button" value="Check Grade" onclick="checkGrade(document.grade.rating.value)">
        </form>
        <h2>
           Part Two 
        </h2>
        <button onclick="countAndPrint()"> Start </button>
        <button onclick="clearCount()">Clear</button> 
        <span id="count"></span><br>
        <!--hint, this function is missing. Can you write it?-->
        <p id="result"></p>
        <h2>
	    Part Three 
        </h2>

        <p id="three" onmouseover="rolloverPartThree(this.id)" onmouseout="rolloutPartThree(this.id)">
            I am a hover event on this element that needs help. 
        </p>

    </body>
</html>

```

* 學習要點
  * Javascript function 經常從 HTML event 呼叫，常見的 HTML event 有:
    * onclick
    * onmouseover
    * onmouseout
    * 參考 wk2 slides
  * 如何在 HTML 中使用帶參數的 javascript function
  ```html
   <!-- 帶參數的 javascript caller 範例 -->
   <input type="button" value="Check Grade" onclick="checkGrade(document.grade.rating.value)">
   <!-- 不帶參數的 javascript caller 範例 -->
   <input type="button" name="clear" onclick="clearForm()" value="Clear Form">
  ```
  * Javascript 中的 switch-case 用法和 if-else 類似，都是拿來做條件判斷的語法
    * if-else 範例
    ```javascript
     var a = 2;
     if (a == 0) {
         console.log("a is 0");
     } else if (a == 1) {
         console.log("a is 1");
     } else if (a == 2) {
         console.log("a is 2");
     } else {
         console.log("a is something else");
     }
    ```
    * switch-case 改寫上面範例
    ```javascript
     var a = 2;
     switch(a) {
         case 0:
             console.log("a is 0");
             break;
         case 1:
             console.log("a is 1");
             break;
         case 2:
             console.log("a is 2");
             break;
         default:
             console.log("a is something else");
     }
    ```
    * **提醒** 使用 switch-case 要注意 **break** 的使用時機
    ```javascript
       // 如果不加 break 會發生什麼事?
       var a = 0;
       switch(a) {
           case 0:
               console.log("a is 0");
           case 1:
               console.log("a is 1");
           case 2:
               console.log("a is 2");
           default:
               console.log("a is something else");
       }
        // output would be look as follows, do you know why?
        // a is 0
        // a is 1
        // a is 2
        // a is something else
    ``` 
    * countAndPrint() 的操作邏輯
      * 新增一個 span 來顯示 countAndPrint() 和 clearCount() 的結果
      ```html
        <span id="count"></span><br> 
      ```
      * 先用 document.getElementById() 抓到 span
      * 使用 for-loop 從 0 數到 9
        * 每次循環先讀 span 的內容
         ```javascript
          var existingValue = spanCount.innerText;
         ``` 
        * 把讀到的內容加上最新的數字，比方讀到 0 1 2，則加上 3，變成 0 1 2 3，存回 existingValue 
         ```javascript
          existingValue += counter;
         ```
        * 把existingValue 最新的值顯示到 span 中
         ```javascript
          spanCount.innerHTML = "<p>"+ existingValue+ "</p>";
         ```
      * clearCount 的操作邏輯
        * 用 document.getElementById() 抓 span tag
        * 把 span 的內容清掉，針對不同 HTML tag 該怎麼清內容，參考 wk2 slides
         ```javascript
          spanCount.innerHTML = "";
         ```