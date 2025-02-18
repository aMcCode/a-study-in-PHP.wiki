### CS 330: Programming Language Project Part 4<br />by Alicia McNeil

# Flow Control in PHP

**Table of contents:**

- [Loops - Overview](#loops---overview)
- [Types of Loops](#types-of-loops)
	- [while](#while)
	- [do while](#do-while)
	- [for](#for)
	- [foreach](#foreach)
	- [goto](#goto)

- [User Defined Functions - Overview](#user-defined-functions---overview)
- [Defining Functions](#defining-functions)
- [Passing Arguments by Value](#passing-arguments-by-value)
- [Passing Arguments by Reference](#passing-arguments-by-reference)
- [Including and Requiring Functions from Other Files](#including-and-requiring-functions-from-other-files)
- [Special Functions](#special-functions)
	- [Recursive](#recursive)
	- [Anonymous Closures](#anonymous-closures)
	- [Arrow Functions](#arrow-functions)
	- [Callable](#callable)


## Loops - Overview
- A loop is a control structure that repeats a block of code multiple times until a specified condition is met.

## Types of Loops

### while
- Checks the loop condition before executing the loop code.
- Executes continuosly while the loop condition is true.
- Does not run at all when the loop condition is not initially true.
- It is important to update the loop conditioin with every iteration of the loop.

	```php
	$count = 1;

	while ($count <= 5) {
		// do something while the condition is true
		$count++; // Update the loop condition to avoid an infinite loop
	}
	```

### do while
- Executes a block of code at least once, even if the loop condition is false initially, then repeats as long as the loop condition is true
- Useful when it is necessary to execute the loop code at least once
- It is important to update the loop conditioin with every iteration of the loop.

	```php
	$count = 1;

	do {
		// do once
		// continue to do while the condition is true
		$count++; // Update the loop condition to avoid an infinite loop
	} while ($count <= 5);
	```

### for
- Executes a block of code a fixed number of times based on the condition

```php
	''' Syntax '''
	for (initialization; condition; update) {
		// Code to execute
	}

	for ($i = 1; $i <= 5; $i++) {
    	// Code to execute
	}
```

### foreach
- Loops through a block of code for each item in an indexed array.

```php
	''' Syntax foreach used with indexed array '''
	foreach ($array as $value) {
		// Code to execute
	}
	// $array is the name of the array that is being iterated
	// $value is the value of the item in the array

	// example with indexed array
	$fruits = ["Apple", "Banana", "Cherry"];

	foreach ($fruits as $fruit) {
		// Code to execute
	}


	''' Syntax foreach used with associative (key/value) array '''
	foreach  ($array as $key => $value) {
		// Code to execute
	}
	// $array is the array that is being iterated
	// $key is the variable name for the key
	// $value is the value of the item in the array
	// ==> used to map keys to values

	// example with associative array
	$products = ['soda' ==> 2.99, 'ice cream' ==> 1.99, 'cookie' ==> .99]

	foreach ($products as $item ==> $price) {
		// Code to execute
	}

```
### goto
- goto statements allow for jumping to a specific label within the same function or script.
- The use of goto statements is discouraged since they make code difficult to follow and because better control structures are avaialable in PHP.

```php
	goto label;

	echo "This will not print.";

	label:
	echo "This will print.";
```

## User Defined Functions - Overview
- A function is a set of statements that performs a particular programming task and optionally returns a value.
- Advantages of using functions include:
	- less code which can mean easier code maintenance and fewer errors
	- less repitition of code since functions are modular and can be called multiple times. This modularity allows programmers to reuse code within and accross programs.
	- decreased loading time of program files
	- less execution time because functions are compiled once no matter how many times they are called.
## Defining Functions
- The signature of a function is as illustrated below.
	- They always include the keyword 'function' and function name
	- They optionally take in one or more parameters and they return values
	- Parameters can be of different types
	- The parentheses are required even if no parameters are defined for the function.
	- Function names follow the same naming conventions as variables
	- Function names are case insensitive
	- Values returned from functions are often saved in a variable.
	- According to https://www.php.net/manual/en/functions.user-defined.php, functions do not need to be defined before they are referenced unless they are defined within the scope of a conditional structure like an if block.

```php
	''' Syntax '''
	function function_name(parameter1, parameter2, ...)
	{
		// code to execute
	}

	// one paramater, no object returned
	function hello($name)
	{
		echo "Hello " . $name . "!";
	}

	hello("Alicia");

	// no parameters, returns a string
	function hello_world()
	{
		return "Hello World!";
	}

	// returned value saved in $output variable and printed
	$output = hello_world();
	echo $output;

	// one parameter, returns multiple values as an array
	function splitNameStr($str) {
		$strArray = explode(',', $str);
		$firstname = $strArray[1];
		$lastname = $strArray[0];

		return [$firstname, $lastname];
	}

	$name_parts = splitNameStr("McNeil,Alicia");
	echo("FirstName: " . $name_parts[0] . " LastName: " . $name_parts[1]);

```
## Passing Arguments by Value
 - By default, PHP passes arguments to functions by value.
 - This means changes inside the function do not affect the original variable

 ```php
 // Swap Function - Proof PHP Passess Arguments by Value by Default";
function swap($str1, $str2) {
    $temp = $str1;
    $str1 = $str2;
    $str2 = $temp;
    echo "\nIn Swap Function!\n";
    echo "str1 = " . $str1 . ", str2 = " . $str2;
}

$i = "Happy";
$w = "Guilmore";
echo "\nHappy Guilmore = " . $i . " " . $w;
swap($i ,$w);
echo "\nSwap Outcome = " . $i . " " . $w;

// final Swap Output = Happy Guilmore
 ```

## Passing Arguments by Reference
- By prefixing variables with the '&' symbol, we can cause PHP to pass arguments by reference.
- This means changes inside the function also change the original variable.

 ```php
	// Swap Function - Passing Arguments by Reference";
	function swap(&$str1, &$str2) {
		$temp = $str1;
		$str1 = $str2;
		$str2 = $temp;
		echo "\nIn Swap Function!\n";
		echo "str1 = " . $str1 . ", str2 = " . $str2;
	}

	$i = "Happy";
	$w = "Guilmore";
	echo "\nHappy Guilmore = " . $i . " " . $w;
	swap($i ,$w);
	echo "\nSwap Outcome = " . $i . " " . $w;

	// final Swap Output = Guilmore Happy
 ```

## Special Functions
### Recursive
- PHP supports recursion or functions that call themselves.

```php
	echo "\n\n***Recursive Function\n";
	function reverseString($str) {
		if (strlen($str) <= 1)
			return $str;
		else {
			return substr($str, -1) . reverseString(substr($str, 0, -1));
		}
	}

	$revStr = reverseString("Hello World");
	echo "The reverse of 'Hello World' is " . $revStr . ".";
```
### Anonymous Closures
 - Anonymous functions have no specific name.
 - They are useful when the function behavior is only needed once or when a function needs to be passed as an argument to another function.

 ```php
	$greeting = function($name) {
		return "\nHello, $name!";
	};

	echo $greeting("Alicia");
 ```

### Arrow Functions
 - Arrow functions can be thought of as shorthand anonymous functions.
 - No name, brackets or function keyword is used when declaring them.
 ```php
	echo "\n\n***Arrow Function \n";
	$greeting = fn($name) => "Hello $name!";

	echo $greeting("Alicia");
 ```

## Callable
- A callable is any variable that can be invoked as a function.
- Callables can be strings referring to a function name, an anonymous function (closure), an array referring to an object's method or a static class method.
- One good use of callables is controlling the order in which functions execute.
```php
	echo "\n\n***Callback Example\n";
	function orderedRun(callable $callback) {

		echo "\nRun this code before the function Run";
		$callback();
		echo "\nRun this code after the function Run";
	}

	// passing an anonymous function
	orderedRun(function() {
		echo "\nRun me - the callback - in the middle.";
	})
```

## Including and Requiring Functions from Other Files
- These statements are added at the top of a PHP script.
- They are used to "connect" files external to a given script so that the external code is available to the calling script.
- Use of include and requrie statements enforces encapsulation. 

```php
	''' included files are not required for a scripts execution
		if the file is missing, no errors are generated and the script contineus execution
		warnings are thrown when included files are not found 
	'''
	include 'helper_functions.php'; // Could potentially be loaded multiple times each time the file is called within a script.
	include_once 'helper_functions.php'; // This file will only be loaded once.

	'''
		if required files are missing, PHP throws an error and the script does not execuate.
	'''
	require 'helper_functions.php'; // Could potentially be loaded multiple times each time the file is called within a script.
	require_once 'helper_functions.php'; // This file will only be loaded once.
```

# Resources
- Nixon, R. (2021). Learning PHP, MySQL & JavaScript: A Step-by-Step Guide to Creating Dynamic Websites. United States: O'Reilly Media.
- Duckett, J. (2022). PHP & MySQL: Server-side Web Development. United Kingdom: Wiley.
- https://www.w3schools.com/php/php_looping.asp
- https://www.php.net/manual/en/language.types.boolean.php?utm_source=chatgpt.com
- https://www.geeksforgeeks.org/how-to-split-string-by-delimiter-separator-in-php/
- https://www.php.net/manual/en/functions.user-defined.php
- https://www.w3schools.com/php/keyword_callable.asp