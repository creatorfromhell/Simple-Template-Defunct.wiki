# Setting Up Simple Template
_Before you can start using Simple Template you must download the latest release and upload it to your web server._

#  Using Simple Template
_For the purpose of this example, I'll assume that you have put SimpleTemplate.php in the same directory as index.php, and home.tpl._

## Code
### Front-End

***
**home.tpl**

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

### Back-End

***
**index.php**

	<?php
	include_once("SimpleTemplate.php");

	new SimpleTemplate("home.tpl", $rules, true);
	?>

## Output
The output when you visit index.php:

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

# Advancing Usage
Now that you understand the basics of using Simple Template you may further your usage by reading about Simple Template [[Rules]].