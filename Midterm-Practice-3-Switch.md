```javascript
<!DOCTYPE html>
<html>
    <head>
        <title>Switch</title>
        <meta charset="UTF-8">
        <style>
	    div { width: 20rem; border: solid 2px #acacac; padding: 2rem; }
	    input,select { margin-bottom: 20px; }
	    #confirmMsg {font-size: 80%; padding-left: 1em; }
        </style>
        <script>
            function checkSelect(el) {    
                switch(el) {
		    case "blank":
			alert("You didn't select anything.");
			break;
  		    case "winter":
			alert("You selected winter");
			break;
	 	    case "spring":
			alert("You selected spring");
			break;
		    case "summer":
			alert("You selected summer");
			break;
		    case "fall":
			alert("You selected fall");
			break;
		    default:
		        alert("Something unexpected");
                }
            }
        </script>
    </head>
    <body>
        <div>
	    <h2> Midterm Practice Part 3 Switch </h2>
            <p>
                Create the rest of the switch statement to align with the select element in the HTML. The answers can go to an alert or you can target an element in the page if you are feeling confident. 
	    </p>
	    <form name="test1" action="#" novalidate method="POST">
                <label for="firstName">Your Name: </label><br>
		<input type="text" name="firstName" id="firstName">
		<br>
		<label for="email">Your Email: </label><br>
		<input type="email" name="email" id="email">
		<br>
		
		<select id="season" onchange="checkSelect(this.value)">
		    <option value="blank">Please select</option>
		    <option value="winter">Winter</option>
	            <option value="spring">Spring</option>
	            <option value="summer">Summer</option>
 	            <option value="fall">Fall</option>
		</select>
		<input type="submit" name="Submit" value="Send Form" id="mySubmit">
	   </form>
        </div>
    </body>
</html>

```

* 學習重點
  * 複習 switch-case 的用法，[pre-midterm practice](https://github.com/Brady31027/js101/wiki/Pre-Midterm-Practice) 有比較詳細的說明
   ```javascript
     function checkSelect(el) {    
         switch(el) {
	     case "blank":
		 alert("You didn't select anything.");
		 break;
  	     case "winter":
		 alert("You selected winter");
		 break;
	     case "spring":
	 	 alert("You selected spring");
		 break;
	     case "summer":
		 alert("You selected summer");
		 break;
	     case "fall":
		 alert("You selected fall");
		 break;
	     default:
		 alert("Something unexpected");
         }
    }
   ```