```HTML
<!DOCTYPE html>
<html>
    <head>
        <title>Clearform</title>
        <meta charset="UTF-8">
	<style>
            div { width: 20rem; border: solid 2px #acacac; padding: 2rem; }
	    input,select { margin-bottom: 20px; }
	    #confirmMsg {font-size: 80%; padding-left: 1em; }
	</style>
	<script>
	    function clearForm(){
	        //add explicit clears here as needed
	        var inputName = document.getElementById("firstName");
	        var inputEmail = document.getElementById("email");
	        var selectSeason = document.getElementById("season");
	        var textareaComment = document.getElementById("comment");
	        var checkboxAgree = document.getElementById("agree");
		  
	        inputName.value = '';
	        inputEmail.value = '';
	        selectSeason.selectedIndex = 0;
	        textareaComment.value = '';
	        checkboxAgree.checked = false;
	    }
	</script>
    </head>
    <body >
        <div>
	    <h2>
		Midterm Part 1 Form 
    	    </h2>
	    <p>
	    Use the information on slides 37 and 62 to clear each element on this form. Do not use .reset() because it won't work when we add php to a form. Target each input and clear it as discussed in the lecture notes. 	
	    </p>
	    <form name="test1" action="#" novalidate method="POST">
		<label for="firstName">Your Name: </label><br>
		<input type="text" name="firstName" id="firstName">
		<br>
		<label for="email">Your Email: </label><br>
		<input type="email" name="email" id="email">
		<select id="season" onchange="checkSelect(this.value)">
			<option value="blank">Please select</option>
			<option value="winter">Winter</option>
			<option value="spring">Spring</option>
			<option value="summer">Summer</option>
			<option value="fall">Fall</option>
		</select>
		<br>
		<label for="comment">Expectations: </label><textarea name="comment" id="comment" rows="5" cols="40" placeholder="What do you want to get out of this class?"></textarea> <br>
		<input id="agree" type="checkbox" onclick="iAgree()">
		    I agree 
		    <p>
                    <!--Section 4 make the reset button also clear the form like the page load -->
			<input type="button" value="Clear Form" onclick="clearForm()">
			&nbsp; &nbsp; 
			<input type="submit" name="Submit" value="Send Form" id="mySubmit">
		   </p>
	       </form>
           </div>
    </body>
</html>

```

* 修改重點
```javascript
    function clearForm(){
	//add explicit clears here as needed
	var inputName = document.getElementById("firstName");
	var inputEmail = document.getElementById("email");
	var selectSeason = document.getElementById("season");
	var textareaComment = document.getElementById("comment");
	var checkboxAgree = document.getElementById("agree");
		  
	inputName.value = '';
	inputEmail.value = '';
	selectSeason.selectedIndex = 0;
	textareaComment.value = '';
	checkboxAgree.checked = false;
    }
```
* 學習重點
  * 透過 javascript 抓取 html tag
   ```javascript
     document.getElementById(<tag ID>);
   ```
  * 透過 javascript 清除 html tag 的值
    * 參考 wk3 slides