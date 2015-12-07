I am using Firefox with the [Firebug debugger](https://addons.mozilla.org/sv-se/firefox/addon/firebug/) for this exercise.

</br><img src="http://imgur.com/klKQubF.png" width=70% height=70%>

Firebug displays an error in the JavaScript file. This is easily handled. Once this was done however another error appeared. This caused the POST request to not go through but didn't return any errors. Here are some common steps to go through if this occurs:
- Is the JavaScript file properly included in the HTML? If not, such errors may occur
- Is the JavaScript accessing the correct form?
- Are there any errors in the syntax in HTML or JavaScript which are not shown in Firebug?

In our case the error is found here:
```javascript
$('#createCourse-form').submit(function(e){
```
The HTML form is `<form id="addVid-form" class="vid active">` thus the javascript needs to look like this:
```javascript
$('#addVid-form').submit(function(e){
```

Next up is this error:

</br><img src="http://imgur.com/PLW8Ov4.png" width=70% height=70%>

This indicates that the AJAX `success` wasn't achieved, instead the `error` was called. Some things to think about here:
- Did you set header to JSON in PHP properly? This needs to be in the PHP file, preferably immediately in after the function begins:
```php
header('Content-Type: application/json; charset=UTF-8');
```
- Did you return any data? Not returning data will cause this error.
- Did you properly return the data? Data should be returned in this format:
```php
$return = array('code' => -5);
echo json_encode($return);
```
Finally I will show how to find a PHP error:
</br><img src="http://imgur.com/GASh5lm.png" width=70% height=70%>
The PHP error is not as clear to find as a JavaScript error. You need to open the POST in Firebug by pressing the small `+` to the left of POST in the console. Make sure the `Response` tab is open. You should see HTML code if the PHP code has failed. This is an xDebug error. In order to view it properly follow these steps:
- Create a file named `error.html` or something similar.
- Copy paste the output from the Firebug `Response` tab to the newly created HTML file.
- Save the file and just open it in your browser.

This should result in a properly shown xDebug error like this:
<img src="http://imgur.com/KYdshsB.png" width=70% height=70%>
This makes it easy to find the PHP error (in my case I just entered some gibberish in the PHP file).
