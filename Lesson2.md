HTML

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <title>Assignment Week 2</title>
        <script type="text/javascript" src="external.js"></script>
        <style>fieldset {width:30%;margin:20px 0 20px 0;} form {margin:20px;}</style>
    </head>

    <body>
        <form id="survey" method="POST" action="#">
        <fieldset>
            <ul id="extra"> </ul>
            <button type="button" class="add" onclick="buildExtraField()">Add class</button>
        </fieldset>
        <input type="checkbox" name="test" id="agree" value="ok">Ok <br/>
        <input type="button" name="clear" onclick="clearForm()" value="Clear Form">
    </body>
</html>
```

Javascript

```javascript
var count = 0;
function buildExtraField() {
    var newId = "experience"+count;
    var newElem = document.createElement("li");
    newElem.innerHTML = '<label for="' + newId + '">Class:</label>' +
        ' <input type="text" name="experience[]" id="' + 
        newId + '" value=""> <span class="error"></span></br>'; 

    var container = document.getElementById("extra");
    container.appendChild(newElem);
    document.getElementById(newId).focus();
    count++;
}

var experienceCount;
function clearForm() {
    for(experienceCount = 0; experienceCount < count; experienceCount++) {
        var clearId = 'experience'+experienceCount;
        document.getElementById(clearId).value = '';
    }
}
```