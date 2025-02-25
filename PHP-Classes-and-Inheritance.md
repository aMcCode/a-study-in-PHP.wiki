# PHP Objects: Classes and Inheritance

### CS 330: Programming Language Project<br />by Alicia McNeil

## Table of Contents
- [Important Terminology](#important-terminology)
- [Declaring a Class](#declaring-a-class)
- [Creating an Object](#creating-an-object)
- [Accessing Objects](#accessing-objects)
- [Cloning Objects](#cloning-objects)
- [Property and Method Scope](#property-and-method-scope)
- [Declaring Properties](#declaring-properties)
- [Declaring Methods](#declaring-methods)
- [Static Methods and Properies](#static-methods-and-properties)
- [Inheritance](#inheritance)

## Important Terminology
- **Class**: Blueprint for creating objects, defines the characteristics or state of an object.
![GenericAutoClass](https://github.com/user-attachments/assets/50562736-5d62-42ca-85e2-16a2eec4d78b)
- **Object**: Instance or "copy" of a class. Creating an object is known as instantiation. When an object is created, it (including all of it's )
![CopiedAutoObject](https://github.com/user-attachments/assets/d437386a-1081-418c-8641-16172fc68fe4)
- **Attribute/Property**: Variable within a class. The attributes that describe the class.
- **Method**: Function defined in a class. The behavior the object has.
- **State**: Collectively, the properties and methods that make up a class
- **Inheritance**: The ability of one class to inherit some of its state from another class, referred to as a parent class.
- **Encapsulation**: Restriction of direct access to some of an object's components.

## Declaring a Class
- Classes are declared or defined using the class keyword
- Class names are generally created using PascalCase (e.g., ElectricCar).
- Class definitions include the class name, a constructor, properties and methods.
- A constructor is a special method which initializes properties of the class.
- The constructor takes parameters that are used to initialize the properties.
- The constructor is automatically called when an object is instantiated.
- A destructor is a special function used for deleting the object instance that was created by a constructor. Destructors are optional.

```php
    class Car {
        # properties
        public $color;
        public $model;

        # constructor
        public function __construct($color, $model) {
            $this->color = $color;
            $this->model = $model;
        }

        # destructor
        public function __destruct() {
            echo "\nRemoving the Object...";
        }

        # methods
        public function getColor() {
            return $this->color;
        }

        public function changeColor($color) {
            $this->color = $color;
        }

        # __toString() method
        public function __toString() {
            return "\nCar details: " . $this->color . " " . $this->model;
        }
    }
```

## Creating an Object
- Use the new keyword to create or instantiate a copy or object of a class.

```php
    $car1 = new Car("silver", "Audi");
```

## Accessing Objects
- Use `->` to access properties and methods.
- The __toString() method allows us to represent the object as a string. This makes it easy to print the object as with the echo $car1; statement below.
```php
echo $car1 -> getColor() . " " . $car1 -> model;
$car1->changeColor("blue");
echo $car1;
```

## Cloning Objects
- Once an object has been created, it is passed by reference when it is passed as a paramater to another object or method.
- A PHP statement such as "$car2 = $car1" creates a reference to the same object in memory. So, changes are made to both objects.
- The clone keyword in PHP creates a shallow copy of an object so that changes in the original object do not reflect in the copy.

```php
    # Creating a reference to the same object
    $car2 = $car1;
    $car2->changeColor("black");

    # Both objects output as black
    echo "\ncar1: $car1\n";
    echo "car2: $car2\n";

    # Using clone instead
    $car3 = clone $car1;
    $car3->changeColor("green");

    # car1 is black, car3 is green
    echo "\ncar1: $car1\n";
    echo "car3: $car3\n";
```

## Property and Method Scope
- PHP has three keywords for controling method scope
- **public**: Accessible everywhere. Used when code outside the program needs to access the code.
- **protected**: Accessible within the class and subclasses. Use when outside the program should not be able to access the code, but extended classes should inherit the code.
- **private**: Accessible within the class only. Use when outside code, including extended classes should not be allowed to access the code.

## Declaring Properties
- Properties can be declared as public, private, or protected.
- Property names are generally created using camelCase (e.g., $modelYear)

```php
public $color;
private $model;
```

## Declaring Methods
- Special methods like the constructor, deconstructor and toString methods are declared with names starting with a double underscore (__), see the example above.
- Other methods are declared like we've described in previous lessons.
- Methods can be declared as public, private or protected.
- Method names are generally created using camelCase (e.g., setColor).

```php
    public function getColor() {
        return $this->color;
    }

    protected function changeColor($color) {
        $this->color = $color;
    }
```

## Static Methods and Properties
- Methods and properties can optionally be declared as static.
- static methods and properties are called on a class and not on an object.
- Declared using `static`. Accessed without using the classname.
- The syntax for calling a static method is myclass::myStaticMethod();. 

```php
    class Car_StaticExamples {
        # static property
        private static $model = "";
        private $color;

        # constructor setting static method
        public function __construct($color, $model) {
            $this->color = $color;
            self::$model = $model;
        }

        # destructor
        public function __destruct() {
            echo "\nRemoving the Object...";
        }

        # methods
        public function getColor() {
            return $this->color;
        }

        public function changeColor($color) {
            $this->color = $color;
        }

        # Static methods
        public static function setModel($model) {
            self::$model = $model;
        }

        public static function getModel() {
            return self::$model;
        }


        # __toString() method using static property
        public function __toString() {
            return "\nCar details: " . $this->color . " " . self::$model;
        }

    }

    # Using/Accessing static methods
    $static_car1 = new Car_StaticExamples("silver", "Audi");
    # Notice how the static methods setModel() and getModel() arevcalled using the class name and not the instantiated object name
    Car_StaticExamples::setModel("BMW");
    echo $static_car1 -> getColor() . " " . Car_StaticExamples::getModel();
    echo $static_car1;
```

## Inheritance
- A class can inherit properties and methods from another class using the extends keyword.
- In the example below, ElectricCar is a subclass of Car
- ElectricCar might also be referred to as a subclass, derived or child class
- Car is the parent class
- Using inheritance saves time and reduces redundant code since ElectricCar can access some or all of the properties and methods of its parent.
- Subclasses can inherit any public or protected properties and methods.
- Additional properties and methods can be added to ElectricCar. Its inherited properties can be modified using override.

```php
    # Child class inheriting from Car
    class ElectricCar extends Car {
        private $batteryCapacity;

        // Note the second constructor calling the parent class
        public function __construct($color, $model, $batteryCapacity) {
            parent::__construct($color, $model); 
            $this->batteryCapacity = $batteryCapacity;
        }

        # Overriding the getColor Method
        public function getColorAndCapacity() {
            return parent::getColor() . ", Battery Capacity: " . $this->batteryCapacity;
        }

        # New method
        public function charge() {
            return "Charging the car...";
        }
    }

    $car = new Car("Red", "Ford");
    echo $car;
    $electricCar = new ElectricCar("Blue", "Chevy", 75);
    echo "\n" . $electricCar->getColorAndCapacity();
    echo "\n" . $electricCar->charge();
```
- PHP does not support multiple inheritance or the abilitly to allow a subclass to have more than one parent. Similiar functionality can be achieved using traits.
- In the example below, the Logger trait is bein accessed within the car class to potentially log messages to the user or to output a program log once the program is done running.

```php
    trait Logger {
        public function log($message) {
            echo "Log message: $message";
        }
    }

    class Car {
        use Logger;
    }
```

### 3. Inheritance and Multiple Inheritance

## Resources
- Nixon, R. (2021). *Learning PHP, MySQL & JavaScript*. O'Reilly Media.
- Duckett, J. (2022). *PHP & MySQL: Server-side Web Development*. Wiley.
- [W3Schools: PHP OOP](https://www.w3schools.com/php/php_oop_what_is.asp)
- [PHP.net Manual: Classes and Objects](https://www.php.net/manual/en/language.oop5.php)
- [Tutorials Point: PHP - Cloning Objects](https://www.tutorialspoint.com/php/php_cloning_objects.htm)
- [Tutorials Point: PHP - Static Methods](https://www.tutorialspoint.com/php/php_static_methods.htm)
- I sometimes teach beginner C# and referenced some of the details and images from that training regarding OOP.