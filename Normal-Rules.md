# Normal Rules
_Used to reference a value from the rules array passed to the Simple Template class._

## About
Normal rules are used to reference a value in the rules variable passed to the Simple Template class. Normal rules can be used to pass a value from the back-end to the front-end without needing to mix the two together. Examples of such usage include page titles, headers, or even content.

## Details
_Please note this rule cannot be escaped._
### Format
Normal rules can take an unlimited amount of parameters, which reference an index from from rules array.

**Notes:**
_If the value you're trying to reference doesn't exist in the rules array Simple Template returns the rule itself._

`{ this->is->a->test->rule }`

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
			{ a->working->rule->example }<br />
			{ a->non->working->rule->example }
		</body>
	</html>
Back-End

***

	<?php
	include_once("SimpleTemplate.php");

	$rules = array(
		"a" => array(
			"working" => array(
				"rule" => array(
					"example" => "Hello World!",
				)
			)
		)
	);

	new SimpleTemplate("test.tpl", $rules, true);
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
			Hello World!<br />
			{ a->non->working->rule->example }
		</body>
	</html>

## Notes
Normal rules that reference an [[Include Rule]] will return the parsed template.