# For this week, we have created the authority and user registration pages with backend database connection
**Authority :**

<img align="center" alt="coding" width="380" src="https://user-images.githubusercontent.com/98067220/198189883-93bcef73-1d8d-4b92-bfd4-7cf66d9bebf3.png">
<img align="left" alt="coding" width="380" src="https://user-images.githubusercontent.com/98067220/198190271-f7cb3b7f-28f8-419f-942d-03eceec931b0.png">
<img align="right" alt="coding" width="380" src="https://user-images.githubusercontent.com/98067220/198191175-b4e3a98d-5595-416c-b3df-ec1b4f72af2c.png">


***



**User :**

<img align="center" alt="coding" width="380" src="https://user-images.githubusercontent.com/98067220/198190539-f61d3817-e230-4e10-9363-cf2703989d23.png">
<img align="left" alt="coding" width="380" src="https://user-images.githubusercontent.com/98067220/198190671-2cc027a6-298c-4277-834e-9d4add0def4b.png">
<img align="right" alt="coding" width="380" src="https://user-images.githubusercontent.com/98067220/198191601-ec6f9379-408f-4127-9947-10daaf87fa64.png">

***

**Database Establishment :**

<img align="center" alt="coding" height="200" width="400" src="https://user-images.githubusercontent.com/98067220/198191864-02ad8e70-bc76-4ab1-80e8-0c0a819069de.png">

### Steps followed to do:
### Created the authority.html, authority_reg.html, user.html, user_reg.html, index.html, header.html files under template folder in Pycharm.
### Created the app.py and DBconnection.py file under CIS folder
### In the DBconnection.py file mention password to connect our python code to database.
### To do this we need have the module named mysql-connector-python version 8.0.26
### Command -> pip install mysql-connector-python==8.0.26
### Run the DBconnection.py file. It shows output pointing to an object which means connection is successful. 
### Go to app.py file and run. Open the link in the browser.
### Click on Authority button to register as Authority. 
### In this first we will go to login page if already registered we can give login details if not registered we can click register fill the required details and click submit.
### Code: to register – authority_reg.html
### 		To login – authority.html
### When registration is successful, check in authority table in database whether details are filled. 
### Click on Users. Click on REGISTER HERE to register as a user. 
### It is also same as authority, first we will go to login page if already registered we can give login details if not registered we can click register
### Fill the required details and click submit.
### Code: to register – user_reg.html
### 		To login – user.html
### When registration is successful, check in users table in database whether details are filled. 
### Path: MySQL Workbench -> criminal identification -> authority
-----------------------------------------------------------------------------------------------
When we click on the link, the navigation is going to be in such a way that when we click on Authority, in the web address, /authority will be indicating the redirection of page. this is a url pattern or mapping. With the help of /authority, lets check the code in app.py file.
***All functions which help to redirect to other html pages will be in app.py file.***

If we search for /authority in app.py configuration file, it will directly point here.now as both addresses match, this function is executed.here in again we have called for authority.html file,so lets go into authority.html file.


**Navigation**
----------------
Here if we click on register button,in the web address we see "authority_reg" . if we search for /authority_reg in app.py configuration file,when both the address match authority_reg ,here this function will be exectuted,here we cal authority_reg.html. Once we give all details nd at submitting while clicking on the button ,we have to look at the form action to know how they are related.now authority _reg2 will be invoked.as both addresses match,this function def...will be executed. here we see two methods get and post and we dont use get becoz if we use get all d values passed will be visible in the browser address but for post they won't that's why.
Now if it is a post method, every value written in the form will be retrieved based on the key.here database connection will be established. thedbconnect.get connection will immediately search for dbconnection in this page, here dbconnection class is imported frm dbconnection file.here this function in .py file will be executed.now to execute queries we need to have a object named cursor. If you give the details of existing one u will get this msg if new one u will go into else condition and insert query will all the values given by u into the authority table.commit will save the new row recorded.finally this will go to authority.html, message will be returned.
### @app.route("/authority") has a function named authority in which we return the authority.html file. This file can be found in templates which has code to display that page. 
### 	Code: app.py -> authority.html
### In authority.html file, we have given reference for registration page 'authority_reg' which is invoked in @app.route("/authority_reg"). This calls "authority_reg.html".
### 	Code: app.py -> authority_reg.html
### While filling the form, the form action is on "authority_reg2" and method is "POST". This is invoked in @app.route("/authority_reg2") in app.py file. This is used to retrieve values from form and store in database. 
### 	Code: app.py 
### POST 	method is used to hide the details that we type in form to not display in web address. 
### CURSOR object is used to execute the query. 
### cursor.execute is used insert values to table.
### To save we use commit(). 
### Javascript is used to display messages in HTML pages. We used this to display when user registration is successful, it shows in green color and for invalid it shown in red.
###                 Code: For green ( authority.html page)
### 		     For red 

