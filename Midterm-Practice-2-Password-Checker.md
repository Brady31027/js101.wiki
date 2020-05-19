```html
<!DOCTYPE html>
<html>
    <head>
        <title>Password match</title>
	<meta charset="UTF-8">
	<style>		
	    div { width: 20rem; border: solid 2px #acacac; padding: 2rem; }
	    #confirmMsg {font-size: 80%; padding-left: 1em; }
	    .stylePasswordMatch {
	        color: green;
	    }
	    .stylePasswordMismatch {
	        color: red;
	    }
	</style>
	<script>
	    function checkMatch() {
	        var spanConfirmMsg = document.getElementById("confirmMsg");
		if ((document.test1.confirm.value == document.test1.password.value)&&
		   (document.test1.confirm.value != "")) {
		       spanConfirmMsg.innerHTML = "<p class='stylePasswordMatch'>password match</p>";
		} else {
		   spanConfirmMsg.innerHTML = "<p class='stylePasswordMismatch'>password mismatch</p>";
		}
	    }
	</script>
    </head>
    <body>
	<div>
	    <h2>
	        Midterm Practice Part 2 Conditionals and Function Call
	    </h2>

	    <p>
	        Use the keyup event on the password field in the HTML and add the call to the function above. Finish the conditional in the function by adding lines that target the span with id="confirmMsg" to give feedback when the passwords don't match and when they do. This is a pretty common user experience paradigm easily done in JavaScript.
	   </p>
	   <form name="test1" action="#" novalidate method="POST">
	       <label for="firstName">Your Name: </label><br>
	       <input type="text" name="firstName" id="firstName">
	       <br>
	       <label for="email">Your Email: </label><br>
	       <input type="email" name="email" id="email">
	       <br>
	       <label for="password">Password: </label><br>
	       <input type="password" name="password" id="password">
	       <br>
	       <label for="confirm">Confirm: </label><br>
	       <input type="password" name="confirm" id="confirm" onkeyup="checkMatch()">
	       <span id="confirmMsg"></span><br>
      	       <input type="submit" name="Submit" value="Send Form" id="mySubmit">
	   </form>
        </div>
    </body>
</html>

```

* 學習重點
  * 使用 HTML event 觸發 Javascript function
   ```html
    <input type="password" name="confirm" id="confirm" onkeyup="checkMatch()">
   ```
  * 學習使用 if-else 語法
    * 最簡單的 if 用法
     ``` javascript
      var a = 1;
      if (a == 1) {
          console.log("a is 1");
      }
     ```
      * **注意** 判斷是否等於，要用 **==**
    * 加上 else 判斷
     ```javascript
      var a = 1;
      if (a == 0) {
          console.log("a is 0");
      } else {
          console.log("a is not 0");
      }
     ```
    * 加上 else if 判斷
     ```javascript
      var a = 1;
      if (a == 0) {
          console.log("a is 0");
      } else if (a == 1) {
          console.log("a is 1");
      } else {
          console.log("a is something else");
      }
     ```