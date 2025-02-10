### CS 330: Programming Language Project Part 3<br />by Alicia McNeil

# Flow Control in PHP

**Table of contents:**

- [Prerequisite Understanding for Conditionals](#prerequisite-understanding-for-conditionals)
	- [Boolean Values in PHP](#boolean-values-in-php)
	- [Operators and Conditional Expressions](#operators-and-conditional-expressions)
	- [Type Juggling](#type-juggling)

- [Types of Conditional Structures](#types-of-conditional-structures)
   -  [if](#if)
   -  [if...else](#ifelse)		
   -  [if...elseif](#ifelseif)
   -  [switch](#switch)
   -  [match](#match)
   -  [ternary operator](#ternary-operator)

-  [Types of Loops](#types-of-loops)
	- [while](#while)
	- [do while](#do-while)
	- [for](#for)
	- [foreach](#foreach)


## Prerequisite Understanding for Conditionals

### Boolean Values in PHP
 - Boolean values represent true or false and are often used in conditional statements.
 - PHP converts values to true or false and the values are case-insensitive
 - When converting to bool, the following values are false:

|DATATYPE|VALUE|
| -------- | :--------: |
| bool     | false      |
| integer  | 0          |
| float    | 0.0, -0.0  |
| string   | "", "0"    |
| array    | when empty |
| NULL     | NULL       |
- Every other value, including resource and NAN, is true.

### Operators and Conditional Expressions

- Arithmetic

| NAME            | OPERATOR | PURPOSE                               | EXAMPLE       | RESULT |
| :-------------- | :-------:| :-----------------------------------: | :-----------: | :----: |
| Addition        | +        | Add one value to another              | 2 + 2         | 4      |
| Subtraction     | -        | Subtrack one value to another         | 2 - 2         | 0      |
| Multiplication  | *        | Multiply two values                   | 2 * 2         | 4      |
| Division        | /        | Divide two values                     | 2 / 2         | 0      |
| Modulus         | %        | Return the remainder of division      | 2 % 2         | 0      |
| Exponentiation  | **       | Raise a value to the power of another | 2 ** 2        | 4      |
| Pre-increment   | ++$<var> | Increment by 1, then returns $<var>   | $i = 10, i++  | 11     |
| Pre-decrement   | --$<var> | Decrement by 1, then returns $<var>   | $i = 10, $i-- | 9      |
| Post-increment  | $<var>++ | Returns $<var>, then increment by 1   | $i = 10, i++  | 10     |
| Post-decrement  | $<var>-- | Returns $<var>, then Decrement by 1   | $i = 10, $i-- | 10     |


- Comparison
	- Used to compare two or more values. They result in a boolean value of true or false.

| NAME                     | OPERATOR | PURPOSE                                                                    | EXAMPLE            | RESULT |
| :----------------------- | :-------:| :------------------------------------------------------------------------- | :----------------- | :----: |
| Is Equal To              | ==       | Checks if two values are the same                                          | 'Hello' == 'Hello' | true   |
| Is Not Equal To          | != or <> | Checks to see if two values are not the same                               | 'Hello' != 'Hello' | false  |
| Is Identical To          | ===      | Checks if value and datatype are the same                                  | 3.0 === 3          | false  |
| Is Not Identical To      | !==      | Checks if value and datatype are not the same                              | 3.0 !== 3          | true   |
| Less Than                | <        | Checks if value on the left is less than value on the right                | 2 < 3              | true   |
| Greater Than             | >        | Checks if value on the left is greater than value on the right             | 2 > 3              | false  |
| Less Than or Equal To    | <=       | Checks if value on the left is less than or equal to value on the right    | 2 <= 3             | true   |
| Greater Than or Equal To | >=       | Checks if value on the left is greater than or equal to value on the right | 2 >= 3             | false  |
| Spaceship                | <=>      | Compares values on each side of the operator. 0 = both equal, 1 = value on the left is >, -1 value on the right is >  | 2 <=> 3 | -1      |


- Logical
	- Used with multiple comparison operators to compare the results of multiple expressions
	- Expressions evaluate to true or false

|NAME|OPERATOR|PURPOSE                         |EXAMPLE                |RESULT|
|----|:------:|:------------------------------:|:---------------------:|:----:|
|And | &&     | Tests w or more expressions    | ((2 < 5) && (3 >= 2)) | true |
|Or  | \|\|   | Tests at least one condition   | ((2 < 5) && (3 >= 2)) | true |
|Not | !      | Negates a single boolean value | !(2 < 1>)             | true |

- PHP uses short-circuit logic. This means that in compound logical expressions like, ((2 < 5) && (3 >= 2)), PHP evaluates each condition from left to right and stops as soon as the overall truth value is known.

	```php
	''' A way to test whether PHP supports short-circuiting '''
	if (true && 5/0) {
		// code will execute because the first value is true
		// the second expression (5/0) will not be evaluated
		// otherwise, 5/0 would result in an error
	} else {
		// the second expression will be evaluated
		// an error will occur when the program is run
	}
	```

- Concatenation
	```php
	$firstname = 'Alicia';
	$lastname = 'McNeil';

	// Concatenating Operator
	$name = $firstname . ' ' . $lastname;

	// Concatenating Assignment Operator
	$firstname .= ' McNeil';
	```

## Type Juggling
- Type juggling occurs when the PHP interpreter can convert values from one data type to another without explicit instruction to do so.
- It is important to read out/view values carefully throught the programming process to avoid using unexpected results.
- Here are some examples of output based on type juggling:

|DATATYPE MIX      |RESULT  |
|:----------------:|:------:|
|1 + '1'           | 2      |
|1 + '1.5'         | 1.6    |
|1 + '4star'       | 5      |
|1 + 'star4'       | 1      |
|1 + true          | 2      |
|1 + false         | 1      |
|'Hello ' . true   | 'Hi 1' |
|'Hello ' . false  | 'Hi '  |


## Types of Conditional Structures

### if

- Runs a set of statements if a conditional expression evaulates to true.

   ```php
   if ($variable === true) {
   	// Code to run if condition is true
   }
   // Program continues after the if statement is executed
   ```

### if...else

-  Evaluates a single condition statement.
-  If the condition is true, one set of statements is run.
-  If the condition is false, a second set of statements is run.

   ```php
   if ($variable === true) {
   	// Code to run if condition is true
   } else {
   	// Code to run if condition is false
   }
   // Program continues after the if statement is executed
   ```
- With if statements that can optionally include in else blocks, it is important to avoid dangling else statements.
	- PHP associates an else statement with the closest if
	- using indention and brackets helps programmers avoid this error

	```php
	''' Dangling Else '''

	if ($condition1)
	if ($condition2)
		// do something
	else
		// This code will execute if condition 2 is false

	/* It is unclear to which if the else should be associated. */
	```
	```php
	''' Corrected Code - Example 1 '''

	if ($condition1) {
		// if true, excecute second if
		if ($condition2) {
			// do something
		}
	}
	else {
		// This code will execute if condition 1 is false
	}
	```
	```php
	''' Corrected Code - Example 2 '''

	if ($condition1) {
		// if true, excecute second if
		if ($condition2) {
			// do something
		}
		else {
			// This code will execute if condition 2 is false
		}
	}
	```

### if...elseif

-  If the first condition is not met, the next condition is evaluated. Optionally, a default set of statements can be specified if none of the if, elseif statements are met.

   ```php
   if ($variable === true) {
   	// Code to run if first condition is true
   } elseif {
   	/* Code to run if first condition is false
   		and second condition is true */
   } else {
   	// Default code to run if all other conditions are false
   	// the else block is optional
   }
   // Program continues after the if statement is executed
   ```

### switch

-  Evaluates the value of an option variable against multiple possible values/cases and executes the block of code corresponding to the value of the option variable.
-  Each case block of code ends with a break statement so that the code exits out of the switch statement.
-  If none of the option values match the value of the option variable, a default block is executed.

   ```php
   switch ($option) {
   	case 'value1':
   		// Code to execute
   		break;
   	case 'value2':
   		// Code to execute
   		break;
   	default:
   		// Code to execute if no match is found
   }
   // Program continues after the swtich statement is executed
   ```

### match

-  A variation of the switch statement introduced in PHP 8.
-  Evalues an expression for an exact match to values in the match block.
-  If a match is found, returns a corresponding value
-  If a match is not found, returns a default value
-  Considered an improvement over a switch statement because there are no break statements and because the code is more readable.
-  Uses strict comparison

   ```php
   $result = match ($value) {
   	1 => 'One',
   	2 => 'Two',
   	3 => 'Three',
   	default => 'Unknown'
   };
   // if $value === 1, 'One' will be returned
   ```

### Ternary Operator (?)
-  A shorthand if...else statement that evaluates a condition and returns a value based on whether the condition is true or false.
   ```php
   $status = ($age >= 18) ? "Adult" : "Minor";
   ```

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

# Resources
- Nixon, R. (2021). Learning PHP, MySQL & JavaScript: A Step-by-Step Guide to Creating Dynamic Websites. United States: O'Reilly Media.
- Duckett, J. (2022). PHP & MySQL: Server-side Web Development. United Kingdom: Wiley.
- https://www.w3schools.com/php/default.asp
- https://www.w3schools.com/php/php_looping.asp
- https://www.php.net/manual/en/language.types.boolean.php?utm_source=chatgpt.com