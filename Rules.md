# Simple Template Templating Rules
Simple Template uses a custom templating syntax, which uses a rule-based system. Simple Template can be used to separate the front-end and back-end of your website, or web application pages. Templating rules are defined inside of braces( {} ). Some rules are classified as "special" rules, and are treated differently than normal rules.

## Special Rules
_Special rules can be escaped by being prefixed with an ampersand(&) character._

## Normal Rules
Normal rules are used to reference a value that's passed to Simple Template via its constructor. Normal rule values are passed in an array.

**Example:**
front-end - example.tpl
	<!DOCTYPE html>
	<html lang="en-US">
		<head>
			<meta charset="utf-8">
			<title>Example - Simple Template testing</title>
		</head>
		<body>
			<header>{ this->is->a->test->rule->heading }</header>
		</body>
	</html>

back-end - example.php
	<?php
	include_once("SimpleTemplate.php");

	$rules = array(
		"this" => array(
			"is" => array(
				"a" => array(
					"test" => array(
						"rule" => array(
							"heading" => "Hello World!"
						)
					)
				)
			)
		)
	);

	new SimpleTemplate("example.tpl", $rules, true);
	?>

Result:
The content of example.tpl will be outputted with the rule `{ this->is->a->test->rule->heading }` being replaced with "Hello World!".