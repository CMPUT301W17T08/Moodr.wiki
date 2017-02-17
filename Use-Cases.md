
***
### Sign up, in and out  

* 01.01 Sign up  

* 01.02 Log in  

* 01.03 Log out    
  

###Mood and Location  
  
  
* 02.01 Add Mood  

* 02.02 Delete Mood  

* 02.03 Edit Mood  

 
  
### Follower and Followee    

* 03.01 Follow  
* 03.02 Accept  
* 03.03 Decline  
* 03.04 View Follower list  
* 03.05 View Followee list  
  
### Maps  
* 04.01 View maps         

* 04.02 Add location    

* 04.03 Edit location  
 
* 04.04 Get/Refresh real-time location    
 
  
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

###  01.01    Sign up
| Name  | Sign Up Event|
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal  | Allow user to create an account  |
| Trigger  | Click on the sign up bottom  |
| Pre-condition  | Must have an email  |
| Post-condition  | Account created |
| Basic Flow  | Content Cell  |
| Exceptions  | User name exists, cannot generate duplicates  |
| Related Use Cases  |   |  
<br>
###  01.02    Log In
| Name  | Log In Event|
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal  | Allow user to log in  |
| Trigger  | Click on the Login bottom  |
| Pre-condition  | Must have an account  |
| Post-condition  | Enter the app -> to the Home page |
| Basic Flow  | Content Cell  |
| Exceptions  | Username not exist, cannot validate  |
| Related Use Cases  |   | 

<br>
###  01.03    Log Out
| Name  | Log Out Event|
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal  | Allow user to log out  |
| Trigger  | Click on the log out bottom  |
| Pre-condition  | Must successfully login |
| Post-condition  | Account log out |
| Basic Flow  | Content Cell  |
| Exceptions  | Internet connection error  |
| Related Use Cases  |   |  
<br>
###  02.01    Add Mood
| Name  | Add Mood Event|
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal  | Allow user to start creating a new mood  |
| Trigger  | Click on the Add Mood bottom  |
| Pre-condition  | User successfully login  |
| Post-condition  | New mood event shows up on the top of the moods' list |
| Basic Flow  | Content Cell  |
| Exceptions  | Internet connection error  |
| Related Use Cases  |   | 

<br>

###  02.02    Delete Mood
| Name  | Delete Mood Event|
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal  | Allow user to delete their own mood |
| Trigger  | Click on the delete bottom after clicked on the mood which user want to delete |
| Pre-condition  | Must have a mood  |
| Post-condition  | Selected mood deleted |
| Basic Flow  | Content Cell  |
| Exceptions  | Internet connection error  |
| Related Use Cases  |   |  
<br>
###  02.03    Edit Mood
| Name  | Edit Mood Event|
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal  | Allow user to edit their mood  |
| Trigger  | Click on the edit bottom after clicked on the mood which user want to edit  |
| Pre-condition  | Must have a mood  |
| Post-condition  | Selected mood edited |
| Basic Flow  | Content Cell  |
| Exceptions  | Internet connection error  |
| Related Use Cases  |   | 

  

<br>

###  03.01    Follow
| Name  | Follow Event|
| ------------- | ------------- |
| Primary Actor  | User  |
| Goal  | Allow one user to send follow request to other users |
| Trigger  | Click on the follow bottom on other users' main page |
| Pre-condition  | ??? |
| Post-condition  | Request sent to selected user |
| Basic Flow  | Content Cell  |
| Exceptions  | Internet connection error  |
| Related Use Cases  |   |  
<br>



