![php1](https://icon2.cleanpng.com/20180904/beh/kisspng-logo-image-computer-icons-php-portable-network-gra-william-davies-meng-mongodb-5b8e9698579fb9.4438220615360713203589.jpg)
## Abstract
In the following assignment of the **Class Internet Programming**, a website will be developed using the HTML tags and PHP in order to create a registration and login that can be taken to a MySQL database in order to store and display the data in the website. Then, CSS styling and its layout properties will be used in order to give a better look to the page, by adding margin, and alignment to items.
## Introduction
In this assignment for the **Internet Programming**, a website is created. Using common HTML tags such as a, h1, section, div, and header. Also, PHP is used in order to link the page with the MySQL database in order to store the data entered through the inputs and grant access to the user registered through the login page. Then, CCS is used in order to style the HTML components and give the page a well-looking appearance, some of the CSS components used were, margin, width, and font-size.

## Methodology
### Tools used for Development 
* **Visual Studio Code**
* **Google Chrome**
* **W3Schools**
* **WAMP Server**
### Programming Languages
* HTML
* CSS
* PHP
* MYSQL
* Javascript

### System Requirements

### Browsers
* Apple Safari 7 or later
* Google Chrome 50 or later
* Microsoft Edge
* Microsoft Internet Explorer 11
Mozilla Firefox 35 or later
### Operating systems
* Windows 10
* Windows Phone 10
* Windows 8.1
* Windows 8 Pro and Enterprise (32-bit and 64-bit editions)
* Windows 7 Service Pack 1 (32-bit and 64-bit editions)
* Windows Server 2008 R2
* Windows Server 2012 R2
* Windows Server 2016
* Mac OS X 10.8 and later
* iOS (latest version)
* Android (latest version)

### Data Used
Images used from Google Images intended for educational use. 

### Purpose of the development
The purpose of the project is to understand and practice web programming languages, which are HTML, CSS for Front-End and PHP for Back-end. Also, Learn the different methods of programming Back-end with PHP.
## Results

### The Combination of the HTML tags, attributes, and classes, adding also the PHP Back-End capabilities gives this one-page site with forms and inputs for the users.
***
* Setting Up the Environment.
The [PHP](https://windows.php.net/downloads/releases/php-7.4.11-Win32-vc15-x64.zip) has to be downloaded and installed, as well as the [Wamp Server](https://www.wampserver.com/en/). The WAMP Server is going to create a folder in this path **C:\wamp64** where we are going to have a folder called **www** and its where the folder of the project is going to be place. Then, in order to access the website we have to type the following path in the browser **localhost/Assignment/Registration.php **. As shown in the picture**(WAMP SERVER MUST BE RUNNING IN ORDER TO SEE THE WEBSITE IN THE BROWSER)**:
![path](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot.jpg?raw=true)


* Using margin, heading properties, font-size, and alignment properties
Margin and padding properties on the whole page so there is no margin and padding properties on the overall website and can be assigned through different classes. Using the text-alignment, we can see that the forms are all centered. Also, different font sizes were used for the headings and the labels of the forms. 

![login](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%233/Documentation/sc1.jpg?raw=true)
![signup](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%233/Documentation/sc2.jpg?raw=true)

* Forms, Inputs and Names
Firstly, our form tag needs to have attribute of `form action="signup.php"` as well with the login.php file, in order to be linked with PHP. Also, notice that each `input` tag is defined with a `name` attribute, which we will use to define our variables in **PHP**.

![INPUT](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%233/Documentation/sc3.jpg?raw=true)

* Validating the Inputs with Javascript
We created a script tag in the PHP file where each of the text boxes are validated, regarding whether they are empty or do not satisfy the needs of each input.

![INPUT2](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%233/Documentation/sc4.jpg?raw=true)

* Linking the website with MySQL. 
The following code helps us to link our website with MySQL, so we can store the data entered by the user, which is placed at the top of the PHP document. The **$DBSERVER = "localhost";
   $DBUSERNAME = "root";
   $DBPASSWORD = "";
   $DBNAME = "useraccounts";** states for the MySQL server account, and Database name, which can be accessed through **localhost/phpmyadmin/**. **The default user for MySQL server is "root", without using a password**. Thus, we access it and then we can create our database.


![link1](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot6.jpg?raw=true)
![sql](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot9.jpg?raw=true)

* Passing the data from the forms to the database. 
The following code defines the variables of each input, then inserts it, into the MySQL database, and then finishing leaving a message to the user, stating that everything is completed.
![rsponses](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%233/Documentation/sc8.jpg?raw=true)

* Since the data is in our database let's login
The following code checks the database, in order to validate if the name and password are correct to grant access to the index page.

![dsa](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%233/Documentation/sc5.jpg?raw=true)

* Now that we are in we have also the option to log out
We have the welcome message, but then if the user would like to log out, It's going to be possible.
![dasz](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%233/Documentation/sc7.jpg?raw=true)

* Lastly, The following code executes the logout.
![daszxas](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%233/Documentation/sc6.jpg?raw=true)

## Conclusion
In conclusion, by using the `<HTML>` tags, accompanied by the **CSS Styling properties**, the **PHP** language capability with MySQL server, and **Vanilla Javascript**, a login and registration can be created. 

## Future Work
In the future of this class, It is expected to improve the knowledge of Internet programming languages such as HTML, CSS, Javascript, PHP and AJAX, and more. So that, interactive and dynamic websites can be created. 



## References
###  W3schools https://www.w3schools.com/
