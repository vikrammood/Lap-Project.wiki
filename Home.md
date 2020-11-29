Welcome to the Lap-Project wiki!

**Release 1:**
We have completed the below mentioned mile stones in the given project till now:
1) online student registration form
2) online admit card generation

There are three main files which are required for the software to run:
* registration-form.php 
* login.php
* sample.php

All these files are supposed to be saved inside /opt/lampp/htdocs for them to run.

**Registration-form.php:**
*  Initially , we are required to create a database student in mysql
*  Then , we are required to create a table inside database student named studentdetails(the table specifications are given in this github page in "db")
*  This code is written mainly in php,html and mysql.

*  Next,go to a webpage and run the code by typing localhost/registration-form.php
*  The registration form for the student appears , and after registering the data given by the students is stored in studentdetails table

**login.php**
*  After the student registers , when he/she goes to this page and logins his/her admit card appears

**sample.php**
*  This code is for displaying admit card.

**Release 2**:
* Admin controls
* Principal controls

**Admin controls:**
(first create a table named admindetails  in mysql and a folder "uploads" in htdocs) 
1. All the files related to admin are present in the folder admin on the github page
2. register_a.php is for registration of admin
3. login_a.php is the login page for admin
4. admin can upload question papers , so code related to that is present in sample_a.php

**Prinicipal controls:**

(create a table named pdetails in mysql)
1. All the files related to principal are present in the folder princy on the github page
2. register_p.php is for registartion of principal
3. login_p.php is the login page for principal
4. principal can only download question papers uploaded by admin , so code related to that in the sample_p.php


**front-page.php :**

* This is the front_page for the whole project . It redirects to the registration pages of students,admin and principal.
