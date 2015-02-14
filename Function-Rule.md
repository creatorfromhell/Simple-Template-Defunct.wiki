# Function Rule
_Used to call functions from within a template file._

## About
The special "function" rule is used to call PHP functions from within a template(.tpl) file. This could be used to add security checks to different pages without needing to constantly check on the back-end.

## Details
_Please note this rule can be escaped by being prefixed with an ampersand(&) character._
### Format
The function rule can take up to two parameters.
* Parameter 1: The name of the function you wish to call.
* Parameter 2(optional): The parameters needed for the function separated by a colon(:) 

**Notes:**
_Simple Template does not check to make sure you have provided all the required parameters, which means if any required parameters are not provided an error will be thrown._

`{ function->function_name->functionparameter1:functionparameter2 }`

## Example
### Code:

Front-End

***

**example.tpl**

	<!DOCTYPE html>
	<html lang="en-US">
		<head>
			<meta charset="utf-8">
			<title>Example - Simple Template testing</title>
		</head>
		<body>
			{ function->test->Hello: World:!}
		</body>
	</html>
Back-End

***

	<?php
	include_once("SimpleTemplate.php");
	
	function test($parameter, $parameter1, $parameter2) {
		return $parameter.$parameter1.$parameter2;
	}
	
	new SimpleTemplate("example.tpl", $rules, true);
	?>
### Output
The resulting HTML from the above code:

	<!DOCTYPE html>
	<html lang="en-US">
		<head>
			<meta charset="utf-8">
			<title>Example - Simple Template testing</title>
		</head>
		<body>
			Hello World!
		</body>
	</html>
## Extra Information
If the called function outputs anything via echo, var_dump, etc it will be outputted before any HTML.

Called functions do not have to return anything at all.