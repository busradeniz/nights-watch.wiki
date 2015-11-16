## Introduction : 

## Definitions : 
**Req :** Requirement
Fields that are marked with a * are mandatory

## Requirements : 
### Requirement1 : Sign In/Sign Up Requirements

**Req1.1 :** The participant will create a new user on mobile & web applications and will fill out a form containing the following information in order to create a new user.  
```          
-email *   
     - Email shall be unique for each user

-username * 
     - Username shall be unique for each user and length limit shall be 20 character . Username can contain lower/upper case letters and numeric characters [0,9]

-password * 
     - Password should be at least 6 character in length and can contain lower/upper case letters,numeric characters [0,9]  and special characters.
     - Password field in mobile and web UI shall display in secure mode. 
```

**Req1.2 :** Email verification shall be done by sending a confirmation email to email address which is provided by participant. 
     -System shall send an email to participant’s email address with a web link and random character string.Unless participant verify email account , create user process shall not be completed and participant shall not login to system. 

   
**Req1.3 :** Participant shall login to system on mobile&web applications.  
Following information shall be filled to login operation.
``` 
username *   
password *  
```

**Req1.4 :** Mobile and web applications’s login interfaces shall provide a “Remember me” button to participant.  
	  * If participant check “Remember me” button, applications will store participant’s username and password information to use in next login operations automatically.
                 - If automatic login operation fails, application shall return to login interface and request participant’s information again. 
	  * If participant does not check “Remember me” button, system will need username and password information to execute login process and will show login interfaces when participant launch applications (mobile&web) at every turn.
		    
**Req1.5 :** The system shall provide “forgot password” service to the participant.   
	Login interface on web and mobile applications shall contain “forgot password” button and when the participant click the button, the system shall send an email which includes a new generated password. 

**Req1.6 :** The participant shall change his/her own password by using mobile and web applications.     
      Following fields shall be filled out : 
``` 
- old password * 
     - The password that the participant has already
- new password * 
     - The password that the participant will have     
```	
   *  Password fields in mobile and web UI shall display in secure mode.  


### Requirement1 : Create Violation Requirements

