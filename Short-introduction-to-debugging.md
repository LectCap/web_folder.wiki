I am using Firefox with the [Firebug debugger](https://addons.mozilla.org/sv-se/firefox/addon/firebug/) for this exercise.

<img src="http://imgur.com/klKQubF.png" width=70% height=70%>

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
