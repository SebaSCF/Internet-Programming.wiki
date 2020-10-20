![php1](https://icon2.cleanpng.com/20180904/beh/kisspng-logo-image-computer-icons-php-portable-network-gra-william-davies-meng-mongodb-5b8e9698579fb9.4438220615360713203589.jpg)
## Abstract
In the following assignment of the **Class Internet Programming**, a one-page web site will be developed using the HTML and PHP in order to create an input that can be taken to a MySQL database in order to store and display the data in the website. Then, CSS styling and its layout properties will be used in order to give a better look to the page, by adding margin, and alignment to items.
## Introduction
In this assignment for the **Internet Programming**, a single-page website is created. Using common HTML tags such as a, h1, section, div, and header. Also, PHP is used in order to link the page with the MySQL database in order to store the data entered through the inputs. Then, CCS is used in order to style the HTML components and give the page a well-looking appearance, some of the CSS components used were, margin, width, and font-size.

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

![Forms](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot3.jpg?raw=true)
![css1](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot4.jpg?raw=true)

* Forms, Inputs and Names
Firstly, our form tag needs to have attribute of `form action="Registration.php"`in order to be linked with PHP. Also, notice that each `input` tag is defined with a `name` attribute, which we will use to define our variables in **PHP**.

![INPUTS](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot5.jpg?raw=true)

* Linking the website with MySQL. 
The following code helps us to link our website with MySQL, so we can store the data entered by the user, which is placed at the top of the php document. The **$DBSERVER = "localhost";
   $DBUSERNAME = "root";
   $DBPASSWORD = "";
   $DBNAME = "useraccounts";** states for the MySQL server account, and Database name, which can be accessed through [this](localhost/phpmyadmin/). **The default user for MySQL server is "root", without using a password**. Thus, we access it and then we can create our database.


![link1](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot6.jpg?raw=true)
![sql](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot9.jpg?raw=true)

* Passing the data from the forms to the database. 
The following code defines the variables of each input, then inserts it, into the MySQL database, and then finishing leaving a message to the user, stating that everything is completed.
![rsponse](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot7.jpg?raw=true)

* Lastly, all the data recorded is displayed on the website.
The following code creates a table using HTML tags. Then, using PHP, we check the rows of data we have stored in the database, which will later be printed if there is data if there is not, a message will tell **no data** to the user.
![prnti](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot8.jpg?raw=true)
### This would be the Final Result: 
![finalx](https://github.com/SebaSCF/Internet-Programming/blob/master/Assignment%232/Documentation/Screenshots/SharedScreenshot10.jpg?raw=true)


## Conclusion
In conclusion, by using the `<HTML>` tags, accompanied with the **CSS Styling properties**, and the **PHP** language capability with MySQL server, a website app that records user information and be displayed was able to be created.

## Future Work
In the future of this class, It is expected to improve the knowledge of Internet programming languages such as, HTML, CSS, Javascript, PHP and AJAX, and more. So that, interactive and dynamic website can be created. 



## References
###  W3schools https://www.w3schools.com/
