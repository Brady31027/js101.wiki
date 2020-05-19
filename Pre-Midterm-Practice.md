```javascript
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
            <input type="button" value="Check Grade" onclick="checkGrade(document.grade.rating.value);">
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