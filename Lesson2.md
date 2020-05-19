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
* 學習重點
  * 如何在 HTML 檔案中匯入外部 javascript file
  ```HTML
    <script type="text/javascript" src="external.js"></script>
  ```
  * 如何在 HTML 檔案中呼叫 (Call) javascript function
  ```HTML
    <button type="button" class="add" onclick="buildExtraField()">Add class</button>
  ```
  ```HTML
    <input type="button" name="clear" onclick="clearForm()" value="Clear Form">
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
* 學習重點
  * 變數宣告
  ```javascript
    var count = 0;
  ```
  * 透過 javascript 指定 HTML 物件 (tag)
  ```javascript
    document.createElement(<tag ID>);
  ```
  * 透過 javascript 創建新的 HTML 物件 (tag)
  * javascript for loop (參考課程 wk3 slides)
  ```javascript
    for(what_to_begin; when_to_stop; how_to_continue) {
        // do something
    }
  ```