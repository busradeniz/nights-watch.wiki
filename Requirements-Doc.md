## Introduction : 

## Definitions : 
**Req :** Requirement
Fields that are marked with a * are mandatory

## Requirements : 
Req1.1 : The participant will create a new user on mobile & web applications and will fill out a form containing the following information in order to create a new user.  
```          
 email *   : email shall be unique for each user. 
 username *  : username shall be unique for each user and length limit shall be 20 character . Username can contain lower/upper case letters and numeric characters [0,9].  
 password * : Password should be at least 6 character in length and can contain lower/upper case letters,numeric characters [0,9]  and special characters.      
Password field in mobile and web UI shall display in secure mode. 
  

Req1.2 :  Email verification shall be done by sending a confirmation email to email address which is provided by participant. 
	 - System shall send an email to participant’s email address with a web link and random character string.Unless participant verify email account , create user process shall not be completed and participant shall not login to system. 

   
		Req1.3 : Participant shall login to system on mobile&web applications.  
	Following information shall be filled to login operation.
					- 	  username *   
					- 	  password *  

	Req1.4 : Mobile and web applications’s login interfaces shall provide a “Remember me” button to participant.  
	  -  If participant check “Remember me” button, applications will store participant’s username and password information to use in next login operations automatically.    
				  -  If automatic login operation fails, application shall return to login interface and request participant’s information again. 
	  -  If participant does not check “Remember me” button, system will need username and password information to execute login process and will show login interfaces when participant launch applications (mobile&web) at every turn.
		    

		Req1.5 : The system shall provide “forgot password” service to the participant.   
		Login interface on web and mobile applications shall contain “forgot password” button and when the participant click the button, the system shall send an email which includes a new generated password. 

	Req1.6 : The participant shall change his/her own password by using mobile and web applications.     
		Following fields shall be filled out : 
		  - old password *  
				The password that the participant has already
		  - new password *   
				The password that the participant will have 
							- 	 New Password should be at least 6 character in length and can contain lower/upper case letters,numeric characters [0,9]  and special characters.      
	
  
	Password fields in mobile and web UI shall display in secure mode.  










* **Requirement1 :** As an OMU, I shall be able to enter violation data to system on mobile app. 

* **Requirement2 :** As an OMU, I shall be able to list my previous violation records on mobile app.

* **Requirement3 :** As an OMU, I shall be able to edit and delete my previous violation records on mobile app.
* **Requirement4 :** As an OMU, I shall be able to close my active violation record if it is fixed on mobile app.

* **Requirement5 :** As an OMU, I shall be able to access all violation records which are near my current location on mobile app.

* **Requirement6 :** As an OMU, I shall be able to share any violation record on social platforms on mobile app.

* **Requirement7 :** As an OMU, I shall be able to provide my comment about any violation record on mobile app.

* **Requirement8 :** As an OMU, I shall be able to  confirm other records which are not provided by me on mobile app. 

* **Requirement9 :** As an OMU, I shall be able to see and edit my profile details on mobile app . 


### 3.1 Requirement1 : As an OMU, I shall be able to enter violation data to system on mobile app

OMU shall provide these items while entering violation data on mobile app:
```
1. Violation title
2. Violation type 
3. Violation Description
4. Violation photo
```
Violation types: 
```
* Kaldırım rampaları
* zemin seviye farklılıkları 
* ızgara ve boşluklar
* engeller ve çıkıntılar
* yüzey kaplaması
* park yeri
* otobüs durakları
* kaldırım taşı
* şehir mobilyaları
* binalara erişim
* bina içi elemanlar
* aydınlatma
* iletişim araçları
* anahtarlar ve prizler
* yangın emniyeti
* işaret ve tabelalar
* other 

```



### 3.2 Requirement2 : As an OMU, I shall be able to list my previous violation records on mobile app.

OMU shall be able to access previous violation records according to their status. Mobile app shall provide two type previous record list : 
```
* My Active Violation List : provides my previous violation records which are still open. OMU shall see his/her record's title, description, type, photo, provided comments and confirmations on this list.  
* My Closed Violation List : provides my previous violation records which are currently fixed and closed by me.  OMU shall see his/her record's title, description, type, photo, provided comments and confirmations on this list.  
```

### 3.3 Requirement3 : As an OMU, I shall be able to edit and delete my previous violation records on mobile app.

OMU shall be able to edit his/her previous records which are still open on mobile app. (Violation title, description, photo and type shall be editable.)

OMU shall be able to delete my previous open or closed records on mobile app. 

### 3.4 Requirement4 : As an OMU, I shall be able to close my active violation record if it is fixed on mobile app.

OMU should be able to follow  violation records and close his/her record if it is fixed. 

### 3.5 Requirement5 : As an OMU, I shall be able to access all violation records which are near my current location on mobile app.

Mobile app shall provide to user all violation records which are near user's current location. This list shall show these details : 

```
* Violation title 
* Violation type
* Violation photo 
* Violation confirmation number 
* Ability to confirm violation
* Ability to comment for violation 
* Ability to see violation's all provided comments 
```

### 3.6 Requirement6 : As an OMU, I shall be able to share any violation record on social platforms on mobile app.

OMU shall be able to share any violation on the system on social platforms. 
These platforms shall be used on mobile app : 

```
* Facebook
* Twitter 
* Google Plus
```

### 3.7 Requirement7 : As an OMU, I shall be able to provide my comment about any violation record on mobile app.



### 3.8 Requirement8 : As an OMU, I shall be able to  confirm other records which are not provided by me on mobile app. 

### 3.9 Requirement9 : As an OMU, I shall be able to see and edit my profile details on mobile app .

OMU shall be able to have a profile and profile shall include these items : 
```
* Name / Surname 
* Email 
* Bio 
* User photo
* Social Platform connections (Facebook, Twitter , Google Plus)
* Provided Violation number
* Provided comment number 
* Reputation info
* User activity chart (weekly) 

```


OMU shall be able to edit profile informations and these items shall be editable : 
```
* Name / Surname 
* Bio 
* Social Platforms Connection Status ( Facebook, Twitter , Google Plus)
* Password 
* User photo 

```