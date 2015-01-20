# Include Rule
_Used to include external template files._

## About
The special "include" rule is used to include external template(.tpl) files from within a template file. Using this rule allows you to separate your template files for better organization, and the ability to reuse template files multiple times instead of rewriting the same HTML multiple times. Some usages could be for tables, forms, and commonly used HTML such as headers and footers.

## Details
_Please note this rule can be escaped by being prefixed with an ampersand(&) character._
### Format
The include rule takes one parameter.
* Parameter 1: The location to the file you wish to include.

_If the location does not include the file extension(.tpl) it will be automatically added to the end of the location string provided._

`{ include->path/to/template/file.tpl }`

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
			{ include->content }
		</body>
	</html>

**content.tpl**

	<p>This is an example include.</p>
Back-End

***

	<?php
	include_once("SimpleTemplate.php");
		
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
			<p>This is an example include.</p>
		</body>
	</html>