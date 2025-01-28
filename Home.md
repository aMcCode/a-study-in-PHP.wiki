
# Language Overview and Setup
### CS 330: Programming Language Project<br/>by Alicia McNeil
## History

1. **What is the name of your language?**
<ul>I have chosen to study PHP: Hypertext Preprocessor. I plan to build the first iteration of my personal consulting buisiness website primarily using PHP as the scripting language.</ul>

2. **When/where was it created, and by whom? Was it written to address a particular problem or need?**
<ul>According to details published at https://www.php.net/manual/en/history.php.php, PHP was created in 1994 by Rasmus Lerdorf for the purpose of tracking visits to his online resume. The original version was known as "Personal Homepage Tools". The first few iterations of the language had limited functionality. Over the years, Rasmus and other developers rewrote and improved the language so that it could have broader use cases. In 1997, Andi Gutmans and Zeev Suraski collaborated with Lerdorf to develop PHP 3.0 which closely resembles today's PHP. </ul>

3. **What types of programming is your language primarily used for (ex: web sites, video games, mobile devices, parsing, etc.). If your language is multi-purpose, provide some examples of different projects it's been used for.**
<ul>PHP is a server-side scripting language primarily used for web development. Notable projects developed using PHP include:
<ul>
<li>Facebook (created a custom version of php - transitioned to another language)</li>
<li>Yahoo</li>
<li>WordPress</li>
<li>Wikipedia</li>
</ul>
NativePHP is a relatively new framework for developing desktop applications.
</ul>

4. **Where will you get information about this language when it's time to start programming in it? At the end of your assignment, provide a list of the names of books, website URLs, or any other resources that relate to your language in particular.**
<ul>
I purchased two PHP books for this class. Those resources and others that I expect to use are listed below.
</ul>

## Getting Started
1. **What did you need to do to install the language?**

### <u>Web-server, Database, PHP</u>
<ul>
I had to install a web-server, a database and the language itself.
WAMP, MAMP and LAMP are abbreviations that describe a setup used for developing dynamic web pages.

<ul li><b>WAMP:</b> Windows, Apache, MySQL and PHP</li></ul>
<ul li><b>MAMP:</b> Mac, Apache, MySQL and PHP</li></ul>
<ul li><b>LAMP:</b> Linux, Apache, MySQL and PHP</li></ul>

Each of the tools above can be installed separately, but I installed AMPPS which is marketed as a complete desktop package for enabling Apache, Mysql, MongoDB, PHP, Perl, Python and an auto-installer called Softaculous. Additionally, it provides users with tools and interfaces for domain and database management. AMPPS and installation instructions are avalable at http://ampps.com/.

For information about Apache, visit https://www.apache.org/foundation/. According to this site, "The Apache HTTP Server Project is an effort to develop and maintain an open-source HTTP server for modern operating systems including UNIX and Windows. The goal of this project is to provide a secure, efficient and extensible server that provides HTTP services in sync with the current HTTP standards." NGINX is another option for PHP development on a web-server. Apache seems to have a larger following based on my google searches for web-servers and it also seems to be the most versitile for development on multiple OS platforms. It is also bundled as part of more packages like AMPPS.

While a Google search for implementing PHP without a webserver will result in links to several resources, there are advantages to doing so. Most notably, testing capabilities will be limited without setting up a controlled environment that closely mimics real-world presentation.

Installing a database is also optional, but I intend to add a database for managing users and other data on my website. Luckily, AMPPS comes bundled with MySQL. MariaDB can also be added to the stack if desired.

Installing AMPPS was generally simple, but I did experience performance issues. The source server seemed to be a bit slow. I restarted the installation interface several times in order to get a better connection. I also restarted my computer a couple of times throughout the process as a way of speeding up some latency that I believe was caused by the installation process. Additionally, I had to allow the AMPPS installer to repair one of the previously installed C development distributable packages on my machine. Also, I figured out that I needed to unistalled some old versions of MySQL.

AMPPS installs most files in a single folder. Allowing the installation program to create a folder under 'Program Files' is likely the best option.

</ul>

2. **Does this language come with a recommended programming environment? What is it? If not, how did you pick the one that you'll be using?**
<ul>
I don't see that there is a officially recommended programming environment, but anectodally, it seems that many PHP developers use PhpStorm by JetBrains or VS Code with applicable extensions. Since PhpStorm is built specifically for PHP development, it is most comprehensive out of the box option. A few more steps are required to configure VS Code for development, but it is completely free. PhpStorm is free for education purposes, but some features are not available in the free addition. There are other options availble, but I decided to go with VS Code because it is free and because I am already familiar with this programming environment.
</ul>

3. **How do you run programs in that language?**
<ul>
Within the Ampps folder where all the tools are installed. In my case, I accepted the default install under my C:\Program Files folder. Within that folder there is a folder called 'www'. This the default document root for AMPPS. I followed the steps below to create my first PHP program:
</ul>
<ul>
<ol>
<li>I created a hello world .php page and saved it at this location. The file name is test.php and it has the following code.</li>

```html
<!DOCTYPE html>
<html lang="en">
	<head>
		<title>A quick test</title>
	</head>
	<body>
	<?php
        echo "Hello World!";
    ?>
	</body>
</html>
```
<li>Start the Apache server using the AMPPS interface. It may be running by default.</li>
<li>Open a browser and type localhost/test.php. The result is displayed below.</li>

![Sample Program](/helloworld.jpg "Sample Hello World Program")
</ul>

4. **How do you write comments in your language?**
<ul>Writing comments in PHP is similar to writing comments in other languages like C#.

```php
// This is a single-line comment

# This is another example of a single-line comment

/* This is a
    multi-line comment */

```
</ul>

# Helpful Resources
<ul>
<li>Nixon, R. (2021). Learning PHP, MySQL & JavaScript: A Step-by-Step Guide to Creating Dynamic Websites. United States: O'Reilly Media.</li>
<li>Duckett, J. (2022). PHP & MySQL: Server-side Web Development. United Kingdom: Wiley.</li>
<li>https://www.w3schools.com/php/default.asp</li>
<li>https://www.php.net/</li>
</ul>
![helloworld](https://github.com/user-attachments/assets/8088324d-526f-4818-a37d-e672e81ead69)
