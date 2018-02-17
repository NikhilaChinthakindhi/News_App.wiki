**News App**

**Description:** It’s an app to show news using BBC API. It contains 2 pages:

**Index page:** displays registration/login forms.

**News page:** displays news based on user inputs. User has options to choose topics, sources, or both. If none are selected, then top headlines are shown.

Detailed explanation with screenshots:

**Index page: **

Screenshots of this page are shown below:

Login page:
 

Registration page:
 

After successful registration:
 
Login Page:
 

Upon logging in with invalid credentials:
 
Index logic is explained below:
HTML code for the page:
 

Upon register button click, data filled by user is saved in local storage. Code is shown below:
 



Upon Login button click, data filled by user is validated with data in local storage and then is redirected to news page if credentials are correct or alert is shown if incorrect. Code is shown below:
 

**News page: **

Screenshots of this page are shown below:

Initial page once redirected:
 

Results upon clicking on view news are below. This displays top headlines:
 
Results upon selecting topic and source:
 

Results upon selecting only source:
 


Results upon selecting only topic:
 

Logging out: Following alert is shown and then redirected to login page
 





HTML code:
 

 


URL is provided depending on user’s input:
 

Then output is displayed using bootstrap 4 cards dynamically:
 


Log out redirects to index page:
 


 
