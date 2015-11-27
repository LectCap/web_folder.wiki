###Browser Output

The register webpage will be used to illustrate how AJAX can be implemented.
<br><img src="http://imgur.com/isE6vPb.png" width="50%" height="50%">

###HTML
The code below shows the beginning of the HTML`<form>` that the document is based on and is taken from `index.php`. The starting `<form>` tag is included as well as the first text box. This is used to enter the first name. Important things to keep track of is this piece of code: `<input type="text" name="firstname" required="required"/>`. The `name` attribute will be used in our JavaScript.
```html
<form id="register-form" class="register">
	<h3>Register</h3>
	<div class="column">
		<div>
			<label>First Name<em class="reqfield"> *</em></label>
			<input type="text" name="firstname" required="required"/>
			<span class="error">This is an error</span>
		</div>
```

###JavaScript
The JavaScript code is a straight copy paste from `register.js` as of this writing. Please note that the code needs to be included in the head of the corresponding HTML document, in our case `index.php`. This is how the JavaScript file is included in HTML:
```html
    <head>
        <title>My first PHP Website</title>
		<script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.0/jquery.min.js"></script>
		<script src="/js/checklogin.js"></script>
		<script src="/js/login_register.js"></script>
		<script src="/js/register.js"></script> <!--THIS ONE-->
		<link rel="stylesheet" type="text/css" href="/css/master.css">
    </head>
```
Next up is the `register.js` file. The whole file is shown below but we will go through it bit by bit:
```javascript
$(document).ready(function(){
  $('#register-form').submit(function(e){
	console.log("JS entered");
    e.preventDefault();
	var username = $('input[name=username_reg]').val();
	var pwd = $('input[name=password_reg]').val();
	var pwd2 = $('input[name=password_confirm]').val();
	var firstname = $('input[name=firstname]').val();
	var lastname = $('input[name=lastname]').val();
	var school = $('input[name=school]').val();
	var programme = $('input[name=programme]').val();
	var email = $('input[name=email]').val();
	console.log(username);
	console.log(pwd);
    $.ajax({
      url: '/php/register.php', //PHP file you want to access
      type: 'POST',
	  contentType: "application/json; charset=utf-8", //Sets data you are sending as JSON
	  dataType: "json", //Tells AJAX to expect JSON data to be returned
      data: JSON.stringify({'username_reg' : username, 'password_reg' : pwd, 'password_confirm' : pwd2, 'firstname' : firstname, 'lastname' : lastname, 'school' : school, 'programme' : programme, 'email' : email}), //The data to send. Needs to turned into JSON compatible data
      success: function(data) { //Data is the returned variable with echo.
		  $('#register_error').html(""); 
		  var recv = data["code"]; //data["code"] is set in the PHP file with array('code' => -1) e.g.
		  if(recv === -2) {
			$('#register_error').append("<p>Database error! Please consult administrator</p>");  
		  }
		  else if(recv === -1) {
			$('#register_error').append("<p>Passwords don't match!</p>");  
		  }
		  else if(recv === 0) {
			$('#register_error').append("<p>Username already exists!</p>");  
		  }
		  else if(recv === -3) {
			$('#register_error').append("<p>Email already exists!</p>");  
		  }
		  else if(recv === 1) {
			window.location.replace("http://localhost:8080/start.php");
		  }
		  else{
			$('#register_error').append("<p>Something went terribly wrong</p>");  
		  }
      },
      error: function(xhr, desc, err) {
        console.log(xhr);
        console.log("Details: " + desc + "\nError:" + err);
      }
    }); // end ajax call
  });
})
```
The first part of `register.js` looks like this:
```javascript
$(document).ready(function(){
  $('#register-form').submit(function(e){
	console.log("JS entered");
    e.preventDefault();
```
`$(document).ready(function(){` should be used at the beginning of all JavaScript functions. It basically prevents the code from running unless the webpage has been fully loaded. Running JavaScript without the webpage having fully loaded can introduce unpredictable and weird errors.

`$('#register-form').submit(function(e){` is used to trigger our function when the user presses the "Register" button on the webpage. The HTML form was written as `<form id="register-form" class="register">` thus the id being `register-form`. The "Register" button submits the form. The generic jQuery function `$('#<insertIDHere>').submit(function(e){` intercepts the submit request and redirects it to our own function. This is necessary in order to use AJAX. The `e`in `function(e)` is the event variable (basically the thing recording the event "the user pressed the Register button".

`console.log("JS entered");` is used for logging purposes in the debugger and can be ignored.

`e.preventDefault();` prevents the default action associated with the event `e`. This is basically what was explained the above paragraph.

The next part of the code concerns the extraction of user inputted values in the text boxes:
```javascript
	var username = $('input[name=username_reg]').val();
	var pwd = $('input[name=password_reg]').val();
	var pwd2 = $('input[name=password_confirm]').val();
	var firstname = $('input[name=firstname]').val();
	var lastname = $('input[name=lastname]').val();
	var school = $('input[name=school]').val();
	var programme = $('input[name=programme]').val();
	var email = $('input[name=email]').val();
```

I will only explain `var firstname = $('input[name=firstname]').val();` since everything else works the same. `var firstname` is the name of the newly created JavaScript variable (obviously). `$('input[name=firstname]').val()` is a jQuery command to extract the value of an HTML `<input>` with `name="firstname"`. This should sound familiar since this corresponds to the HTML textbox for inputting the first name:
```html
<input type="text" name="firstname" required="required"/>
```
This means that we have now extracted the variables which the user has inputted and will be used to register his/her account. This takes us to our next step: The AJAX code

###AJAX
The AJAX code is used in JavaScript and is found in `register.js` which we have been talking about up until now. Let's begin with the initial lines of code:
```javascript
    $.ajax({
      url: '/php/register.php', //PHP file you want to access
      type: 'POST',
	  contentType: "application/json; charset=utf-8", //Sets data you are sending as JSON
	  dataType: "json", //Tells AJAX to expect JSON data to be returned
      data: JSON.stringify({'username_reg' : username, 'password_reg' : pwd, 'password_confirm' : pwd2, 'firstname' : firstname, 'lastname' : lastname, 'school' : school, 'programme' : programme, 'email' : email}), //The data to send. Needs to turned into JSON compatible data
      success: function(data) { //Data is the returned variable with echo.
```
`$.ajax({` is the jQuery function to call AJAX. Everyting to do with AJAX is done within this function.

`url: '/php/register.php'` indicates which PHP file is responsible for handling the AJAX request. In our case, `register.php` has this responsibility. The PHP code will be explained in the next section.

`contentType: "application/json; charset=utf-8"`



