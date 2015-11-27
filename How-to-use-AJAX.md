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
The JavaScript code is a straight copy paste from `/js/register.js` as of this writing. Please note that the code needs to be included in the head of the corresponding HTML document, in our case `index.php`. This is how the JavaScript file is included in HTML:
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
Next up is the `/js/register.js` file. The whole file is shown below but we will go through it bit by bit:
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
The first part of `/js/register.js` looks like this:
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
The AJAX code is used in JavaScript and is found in `/js/register.js` which we have been talking about up until now. Let's begin with the initial lines of code:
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

`url: '/php/register.php'` indicates which PHP file is responsible for handling the AJAX request. In our case, `/php/register.php` has this responsibility. The PHP code will be explained in the next section.

`type: 'POST'` indicates that the client is sending an HTTP POST request to the server. POST is used when we want some degree of confidentiality in the data. A POST can be compared to a GET. When a GET is performed, this is shown in the URL bar, making the webpage able to be bookmarked e.g. However this is not something we really want when entering name, email, and especially passwords. Thus, the POST is used. If you are unsure on using GET or POST, choose POST.

`contentType: "application/json; charset=utf-8"` indicates that the data which will be sent to `/php/register.php` is encoded in the [JSON](https://github.com/LectCap/web_folder/wiki/JSON) format as well as using the UTF-8 charset. The [JSON](https://github.com/LectCap/web_folder/wiki/JSON) format is the important part here.

`dataType: "json"` indicates that we expect `/php/register.php` to return data in the JSON format. Similar to the above paragraph but in the other direction.

```javascript
data: JSON.stringify({'username_reg' : username, 'password_reg' : pwd, 'password_confirm' : pwd2, 'firstname' : firstname, 'lastname' : lastname, 'school' : school, 'programme' : programme, 'email' : email})
```
This piece of code signifies the data to send to `/php/register.php`. `JSON.stringify` is used to properly encode the data in the JSON format. The values after this part are the variables to transmit, denoted in the JSON `key : value` notation. Please consult the [JSON](https://github.com/LectCap/web_folder/wiki/JSON) part of this wiki for a quick rundown. The interesting part for us is `'firstname' : firstname`. The left value is the key, denoting what name `/php/register.php` will access this JSON pair by. The right part is the value i.e. the name itself. This corresponds to the `var firstname` we assigned in the beginning of the JavaScript file. In this example, the `key : value` pair have the same names but this doesn't have to be case, as seen in the `'username_reg' : username` example.

`success: function(data) {` is a function which is triggered if the AJAX request was successful, i.e. if it didn't trigger any errors. `function(data)` is using the `data` parameter which holds the JSON data returned by `register.php`.

We will now temporarily leave the JavaScript code and venture into the PHP code since the rest of the AJAX code is dependent on the results of the PHP code.

###PHP
The PHP code is found in `/php/register.php` and is shown in full below. However, as always I will walk through it bit by bit:
```php
<?php
session_start();
include($_SERVER['DOCUMENT_ROOT']."/php/db.php");
register();
function register() {
	header('Content-Type: application/json; charset=UTF-8');
	$json = file_get_contents('php://input');
	$values = json_decode($json, true);
	$username = db_quote($values['username_reg']);
	$password = db_quote($values['password_reg']);
	$password2 = db_quote($values['password_confirm']);
	$firstname = db_quote($values['firstname']);
	$lastname = db_quote($values['lastname']);
	$email = db_quote($values['email']);
	$school = db_quote($values['school']);
	$programme = db_quote($values['programme']);
	/* Password check */
	if($password != $password2) {
		$return = array('code' => -1);
		echo json_encode($return);
	}
	else {
		/* Check if name is taken */
		$result = db_query("SELECT username FROM users WHERE username = $username");
		if(mysqli_num_rows($result) > 0) {
			$return = array('code' => 0);
			echo json_encode($return);
		}
		else {
			/* Check if email is taken */
			$result = db_query("SELECT email FROM users WHERE email = $email");
			if (mysqli_num_rows($result) > 0){
				$return = array('code' => -3);
				echo json_encode($return);
			} else {
				$password = password_hash($password, PASSWORD_DEFAULT);
				/* An insertion query. $result will be `true` if successful */
				$result = db_query("INSERT INTO `users` (`username`,`password`,`firstname`,`lastname`,`school`,`programme`,`email`) VALUES ($username,'$password', $firstname, $lastname, $school, $programme, $email)");
				if($result === false) {
					$return = array('code' => -2);
					echo json_encode($return);
				} else {
					$username = str_replace("'", "", $username);
					$_SESSION['username'] = $username;
					$return = array('code' => 1);
					echo json_encode($return);
				}
			}
		}
	}
}
?>
```
Let's start with the first piece of code:
```php
session_start();
include($_SERVER['DOCUMENT_ROOT']."/php/db.php");
register();
function register() {
```
`session_start();` is used to start a session and is necessary to be able to identify the user that is logged in by setting session variables. This prevents unauthorized users from accessing data they shouldn't have access to. All HTML and PHP files should begin with `session_start();`

`include($_SERVER['DOCUMENT_ROOT']."/php/db.php");` is just a complicated way of including `/php/db.php` which contains our own functions for accessing the database. This makes the code a lot cleaner and saves time by not having to write the same piece of code over and over again.

`register();
function register() {` is the function we will use.

Now let's look at the variables:
```php
	header('Content-Type: application/json; charset=UTF-8');
	$json = file_get_contents('php://input');
	$values = json_decode($json, true);
	$username = db_quote($values['username_reg']);
	$password = db_quote($values['password_reg']);
	$password2 = db_quote($values['password_confirm']);
	$firstname = db_quote($values['firstname']);
	$lastname = db_quote($values['lastname']);
	$email = db_quote($values['email']);
	$school = db_quote($values['school']);
	$programme = db_quote($values['programme']);
```
`header('Content-Type: application/json; charset=UTF-8');` denotes that we are handling JSON data with the UTF-8 charset. This should be familiar by now.

`$json = file_get_contents('php://input');` is used to access the variables which we POSTed in the `/js/register.js` AJAX call. Usually POST variables are accessed with `$_POST` but for some reason this doesn't work with my implementation so this solution is used instead. All variables POSTed are put as raw data in the `$json` variable.

`$values = json_decode($json, true);` is used to decode the raw data into JSON readable data. All the data POSTed by `/js/register.js` is now accessed by the generic `$values['key']` where `'key'` corresponds to the JSON key entered in `/js/register.js`.

`$firstname = db_quote($values['firstname']);` will be used to explain all variable assignments. `$firstname` is the name of the newly created variable in PHP (obviously). `$values['firstname']` is used to access the JSON data with the `'firstname'` key. In this example, it is the `firstname` variable in `/js/register.js`. The `db_quote` function is found in `/php/db.php` and is used to prevent SQL injections. The end result is that the variable is quoted so that if the original value in JavaScript was `firstname === sven` the value in PHP will be `$firstname === 'sven'`. Read up on SQL injections if you want to know why.

The next piece of code concerns error controls:
```php
if($password != $password2) {
		$return = array('code' => -1);
		echo json_encode($return);
	}
	else {
		/* Check if name is taken */
		$result = db_query("SELECT username FROM users WHERE username = $username");
		if(mysqli_num_rows($result) > 0) {
			$return = array('code' => 0);
			echo json_encode($return);
		}
		else {
			/* Check if email is taken */
			$result = db_query("SELECT email FROM users WHERE email = $email");
			if (mysqli_num_rows($result) > 0){
				$return = array('code' => -3);
				echo json_encode($return);
```
I will not explain these. If you really want to know, I may do it but this is not essential so I won't prioritize it.

Finally, we have the end of the code:
```php
			} else {
				$password = password_hash($password, PASSWORD_DEFAULT);
				/* An insertion query. $result will be `true` if successful */
				$result = db_query("INSERT INTO `users` (`username`,`password`,`firstname`,`lastname`,`school`,`programme`,`email`) VALUES ($username,'$password', $firstname, $lastname, $school, $programme, $email)");
				if($result === false) {
					$return = array('code' => -2);
					echo json_encode($return);
				} else {
					$username = str_replace("'", "", $username);
					$_SESSION['username'] = $username;
					$return = array('code' => 1);
					echo json_encode($return);
				}
			}
```

`$password = password_hash($password, PASSWORD_DEFAULT);` is used to hash and salt the password. Please observe that this removes the quotation marks set by the `db_quote` function. This is important in the next step.

```php
$result = db_query("INSERT INTO 'users' ('username','password','firstname','lastname','school','programme','email') VALUES ($username,'$password', $firstname, $lastname, $school, $programme, $email)");
```
I will shorten it down to `$result = db_query("INSERT INTO 'users' ('password','firstname') VALUES ('$password', $firstname)");` for explanation purposes. `db_query` is a function in `/php/db.php` which queries the database. The parameter is SQL code but I will note some things here. Variable names like `'users'` don't need to be quoted. There might as well have been written `INSERT INTO users [..]`. Our PHP variables are not quoted since the `db_quote` function already did this for us. The one exception is `'$password'` which I explained in the previous paragraph. The `$password` is hashed and salted, which removed the quotes, thus it needs to be quoted (since variable values need to be quoted in SQL).

I will skip ahead to the last `else` now:
```php
                                else {
					$username = str_replace("'", "", $username);
					$_SESSION['username'] = $username;
					$return = array('code' => 1);
					echo json_encode($return);
				}
```
`$username = str_replace("'", "", $username);` removes the quotation marks from the `$username` variable which were put there by `db_quote`. In our example `$username === 'sven'` turns into `$username === sven`. 

`$_SESSION['username'] = $username;` stores the `$username` variable as a session variable. This can be accessed by any file as long as `session_start()` was called in the beginning of the file. This is useful for authentication purposes (as explained previously).

`$return = array('code' => 1);` is used to set the JSON return data. When setting JSON data in PHP, we need to use arrays. The generic format is thus `array(key => value)`. In this case, I only need one JSON pair, a `'code'` key with the value `1`. This is used in the JavaScript code to perform the correct action.

`echo json_encode($return);` is used to return the data to JavaScript. `json_encode` makes sure that the data is in the proper JSON format. Please observe that `echo` does not stop the PHP script from running like a usual `return` call does. Therefore, make sure that you have properly used `if`and `else` commands, otherwise you might accidentally `echo` more data later on to the JavaScript file and cause errors.

Finally, we return to the AJAX call to finish what we started.

###AJAX II - Die Hard with a Reveangance
I am really tired now so I will breeze through this part. This is once again `/js/register.js`:
```javascript
		  $('#login_error').html(""); 
		  var recv = data["code"]; //data["code"] is set in the PHP file with array('code' => -1) e.g.
		  if(recv === -1) {
			$('#login_error').append("<p>Database error! Please consult administrator</p>");  
		  }
		  else if(recv === 0) {
			$('#login_error').append("<p>Wrong username or password!</p>");  
		  }
		  else if(recv === 1) {
			window.location.replace("http://localhost:8080/start.php");
		  }
		  else{
			$('#login_error').append("<p>Something went terribly wrong</p>");  
		  }
		  console.log(recv);
      },
      error: function(xhr, desc, err) {
        console.log(xhr);
        console.log("Details: " + desc + "\nError:" + err);
      }
```
`$('#login_error').html(""); ` is just jQuery to empty a div where I want to write a message.

`var recv = data["code"];` is the variable where I put the JSON data I received from `/php/register.php` with the corresponding key `'code'`.

The rest is a bunch of if/else statements to display errors or to successfully redirect to the start page. Doesn't need explanation. Ask me if you want.

`error: function(xhr, desc, err) {` is used for debugging purposes. If the AJAX call failed, you will want to check your favorite debugger (Firebug in my case) to look at the failure in more detail.

###Closing words
This took 1½ hour to write so I hope someone reads this :dancer: 

