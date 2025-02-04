
# Data types
### CS 330: Programming Language Project<br/>by Alicia McNeil

1. **Variable Naming Conventions**
<ul>
<ul>
<li>Begin with a dollar sign ($), followed by any letter or underscore
<ul>$name</ul>
<ul>$1stname</ul>
<ul>$_name</ul>
<ul>$Name</ul>
</li>
<li>Case matters
<ul>$name is not the same as $Name. Note using two variables that only differ by case makes code less-readable.</ul>
</li>
<li>Make names intuitive. When more than one word used to describe the data, use underscores to separate
<ul>$first_name</ul>
<ul>$last_name</ul>
</li>
<li>Cannot begin with a number. Dashes, periods, other special chars not allowed.</li>
</ul>
</ul>

2. **General Rules for Declaring DataTypes**
<ul>
<ul>
<li>Variable type not included in declaration<br />statements end with semi-colon (;)
<ul>$first_name = 'Alicia';</ul>
<ul>$age = 22;</ul>
</li>
</ul>
</ul>

3. **Scalar (Basic) Data Types**
<ul>
<ul>
<li>Strings
<ul>Assigned by enclosing text in single or double quotes
<li>
<ul>$first_name = 'Alicia';</ul>
<ul>$last_name = "McNeil";</ul>
</li>
</ul>
<ul>Concatenate using the Concatenation Operator (.)
<li>
<ul>$first_name.' '.$last_name;</ul>
</li>
</ul>
</li>
<li>Numeric
<ul>Must not be enclosed in quotes or they will be treated as strings
<li>
<ul>Integer example: $age = 5;</ul>
<ul>Float example: $price = 2.75;</ul>
</li>
</ul>
<ul>Division of two integers produces a fractional result as appropriate when the result is displayed using a floating point data type
<li>
<ul>10/25 = 2.5</ul>
</li>
</ul>
<ul>PHP supports widening conversions. An int divided by a float results in a float as appropriate.
<li>
<ul>10/25 = 2.5</ul>
</li>
</ul>
</li>
<li>Boolean
<ul>values are = true or false
<li>
<ul>Boolean example: $is_kind = true;</ul>
</li>
</ul>
</li>
</ul>
</ul>

3. **Compound Data Types**
<ul>
<ul>
<li>Indexed Arrays
<ul>Stores a series of related values. Stored by index. Enclosed in brackets 
<li>
<ul>Indexed array example: $fruit = ['Apple', 'Banana', 'Cherry'];</ul>
</li>
</ul>
</li>
<li>Associative Arrays
<ul>Stores a series of related values. Similar to Dictionaries (key/value pair) in other languages. Enclosed in brackets 
<li>
<ul>Indexed array example: $fruit = ['Apple', 'Banana', 'Cherry'];</ul>
</li>
</ul>
</li>
<li>Multidimensional Arrays
<ul>Stores arrays within arrays 
<li>
<ul>See code for example.</ul>
</li>
</ul>
</li>
</ul>
</ul>

3. **Other Data Types (for later review)**
<ul>
<ul>
<li>Objects</li>
<li>Callables</li>
<li>Resources</li>
</ul>
</ul>

2. **Language Characteristics**
<ul>
<ul>
<li>Type of language
<ul>Per https://www.php.net/manual/en/introduction.php, PHP is an open source general-purpose scripting language. PHP is not compiled. It is primarily used for server-side scripting but can also be used for command-line scripting and it can be used to generate file formats beyond web-pages.</ul>
</li>
<li>Statically or Dynamically Typed
<ul>Per https://www.php.net/manual/en/language.types.intro.php#:~:text=PHP%20is%20a%20dynamically%20typed,the%20use%20of%20type%20declarations.
, PHP is a dynamically typed language. By default, variable type is defined by the type of value stored in it.</ul>
</li>
<li>Limitations
<ul>It was somewhat difficult to find objective evaluation regarding the limiations of PHP, but there seems to be some consensus on the fact that there are limmited debugging tools, the language excells when used for web-development, but lacks some flexibility for other types of projects. Additionally, the open-source nature of PHP makes it less secure than some other programming languages.</ul>

</li>
</ul>
</ul>

<ol>
<li>I created the following code to experiment with PHP datatypes.</li>
</ol>

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>PHP DataTypes</title>
</head>
<body>
<h1>PHP DataTypes</h1>

<h2>Strings</h2>
<?php
// Declaring and initializing string variables
$name = "Alicia";

// Concatenation
$msg = "Hello" . ", " . $name . "!";

// Useful methods
$length = strlen($msg);
$upcase_msg = strtoupper($msg);
$substr = substr($msg, 0, 5);
$x = '5' + 6;

echo "<p>Message: $msg</p>";
echo "<p>Message length: $length characters</p>";
echo "<p>Uppercase message: $upcase_msg</p>";
echo "<p>Substring (first 5 characters): $substr</p>";		
echo "<p>Testing x = '5' + 6: $x</p>";
?>

<h2>Integers</h2>
<?php
// Declaring and initializing integer variables
$int1 = 10;
$int2 = 25;

// Math operations
$sum = $int1 + $int2;
$subtraction = $int2 - $int1;
$multiplication = $int1 * $int2;
$division = $int2 / $int1;
$modulus = $int2 % $int1;

echo "<p>First Number: $int1</p>";
echo "<p>Second Number: $int2</p>";
echo "<p>Sum: $sum</p>";
echo "<p>Subtraction: $subtraction</p>";
echo "<p>Multiplication: $multiplication</p>";
echo "<p>Division: $division</p>";
echo "<p>Modulus: $modulus</p>";
?>

<h2>Floats</h2>
<?php
// Declaring and initializing float variables
$flt1 = 10.75;
$flt2 = 2.5;

// Math operations
$sum = $flt1 + $flt2;
$diff = $flt1 - $flt2;
$product = $flt1 * $flt2;
$quotient = $flt1 / $flt2;

// Displaying the results
echo "<p>First Number: $flt1</p>";
echo "<p>Second Number: $flt2</p>";
echo "<p>Sum: $sum</p>";
echo "<p>Difference: $diff</p>";
echo "<p>Product: $product</p>";
echo "<p>Quotient: $quotient</p>";

$flt3 = 0.1;
$flt4 = 0.2;
$flt5 = $flt3 + $flt4;
echo "<p>0.1 + 0.2 = $flt5</p>";
?>

<h2>Math with Integers and Floats</h2>
<?php

$int = 10;
$flt = 5.5;

$sum = $int + $flt;
$subtraction = $int - $flt;
$multiplication = $int * $flt;
$division = $int / $flt;

// Check the resulting type
echo "<p>Int Value: $int</p>";
echo "<p>Float Value: $flt</p>";
echo "<p>Sum: $sum</p>";
echo "<p>Subtraction: $subtraction</p>";
echo "<p>Multiplication: $multiplication</p>";
echo "<p>Division: $division</p>";
?>

<h2>Booleans</h2>
<?php
// Declaring and initializing boolean variables
$is_kind = true;
$is_wealthy = false;

echo "<p>Alicia is_kind: $is_kind</p>";
echo "<p>Alicia is_wealthy: $is_wealthy</p>";
?>

<h2>Indexed Arrays</h2>
<?php
// Declaring and initializing indexed arrays
$fruit = array("Apple", "Banana", "Cherry");

// Adding elements
$fruit[] = "Date";
array_push($fruit, "Elderberry");

// Removing last element
$delFruit = array_pop($fruit);

// Counting elements in the array
$count = count($fruit);

echo "<p>Removed Fruit: $delFruit</p>";
echo "<p>Total Fruit: $count</p>";
echo "<p>Fruit[0]: $fruit[0]</p>";
echo "<p>Fruit[1]: $fruit[1]</p>";
echo "<p>Fruit[2]: $fruit[2]</p>";
echo "<p>Fruit[3]: $fruit[3]</p>";
?>

<h2>Associate Arrays</h2>
<?php
// Declaring and initializing associative arrays
$students = array(	
"id" => 101,
"name" => "Max",
"major" => "CS"
);

// Adding elements
$students["gpa"] = 3.8;

// Updating elements
$students["name"] = "Maxine";

// Removing element by key
unset($students["major"]);

// Counting elements in the array
$count = count($students);

echo "<p>Total elements: $count</p>";
echo "<p>students[id]: $students[id]</p>";
echo "<p>students[name]: $students[name]</p>";
echo "<p>students[gpa]: $students[gpa]</p>";
?>

<h2>Multidimensional Arrays</h2>
<?php
// Declaring and initializing multidimensional arrays
$students = [
[ "id" => 101, "name" => "Max", "major" => "CS" ],
[ "id" => 102, "name" => "Doc", "major" => "BS" ],
[ "id" => 103, "name" => "Happy", "major" => "Comedy" ]
];

// Adding an array
$students[] = [ "id" => 104, "name" => "Sneezy", "major" => "Napping" ];

// Updating elements
$students[0]["name"] = "Maxine";

// Removing element by key
unset($students[1]);

// Counting elements in the array
$count = count($students);

echo "<p>Total elements: $count</p>";
//https://www.w3schools.com/php/php_datatypes.asp (var_dump)
echo var_dump($students)
?>
</body>
</html>

```

# Resources
<ul>
<li>Nixon, R. (2021). Learning PHP, MySQL & JavaScript: A Step-by-Step Guide to Creating Dynamic Websites. United States: O'Reilly Media.</li>
<li>Duckett, J. (2022). PHP & MySQL: Server-side Web Development. United Kingdom: Wiley.</li>
<li>https://www.w3schools.com/php/default.asp</li>
<li>https://www.php.net/</li>
</ul>