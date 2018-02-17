**News App**

**Description:** It’s an app to show news using BBC API. It contains 2 pages:

**Index page:** displays registration/login forms.

**News page:** displays news based on user inputs. User has options to choose topics, sources, or both. If none are selected, then top headlines are shown.

Detailed explanation with screenshots:

**Index page: **

Screenshots of this page are shown below:

Login page:

 ![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_1.PNG)


Registration page:

 ![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_2.PNG)


After successful registration:

![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_3.PNG)

 
Login Page:

![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_4.PNG)
 

Upon logging in with invalid credentials:

![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_4_1.PNG)


 
Index logic is explained below:

HTML code for the page:

![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_12.PNG)
 

Upon register button click, data filled by user is saved in local storage. Code is shown below:
 
![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_13.PNG)



Upon Login button click, data filled by user is validated with data in local storage and then is redirected to news page if credentials are correct or alert is shown if incorrect. Code is shown below:
 
![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_14.PNG)



**News page: **

Screenshots of this page are shown below:

Initial page once redirected:
![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_5.PNG)
 


Results upon clicking on view news are below. This displays top headlines:

![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_6.PNG)

![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_7.PNG)
 

Results upon selecting topic and source:

![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_8.PNG)
 


Results upon selecting only source:
 
![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_9.PNG)


Results upon selecting only topic:

![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_10.PNG)
 


Logging out: Following alert is shown and then redirected to login page
 
![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_11.PNG)




HTML code:
 
![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_15.PNG)

![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_16.PNG)
 


URL is provided depending on user’s input:
 
![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_17.PNG)


Then output is displayed using bootstrap 4 cards dynamically:
 
![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_18.PNG)


Log out redirects to index page:
 
![](https://github.com/NikhilaChinthakindhi/News_App/blob/master/images/1_19.PNG)

 
