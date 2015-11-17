#Contents
1. [Introduction](#introduction)
2. [Definitions](#definitions)
3. [Requirements](#assumptions)
  1. [Requirement1 : Sign In/Sign Up Requirements](#requirement1--sign-insign-up-requirements)
  2. [Requirement2 : Create Violation Requirements](#requirement2--create-violation-requirements)
  2. [Requirement2 : Create Violation Requirements](#requirement2--create-violation-requirements)
  2. [Requirement2 : Create Violation Requirements](#requirement2--create-violation-requirements)
  2. [Requirement2 : Create Violation Requirements](#requirement2--create-violation-requirements)
  2. [Requirement2 : Create Violation Requirements](#requirement2--create-violation-requirements)



1. Item 1
  1. A corollary to the above item.
  2. Yet another point to consider.

           1. A nested numbered list
           2. Which is numbered
  1. 
  2. 
-[Requirement3 : Update Violation Requirements](#requirement3--update-violation-requirements)
-[Requirement4 : List/Search Violation Requirements](#requirement4--listsearch-violation-requirements)
-[Requirement5 : Display Violation Requirements](#requirement5--display-violation-requirements)
-[Requirement6 : Delete Violation Requirements](#requirement6--delete-violation-requirements)
-[Requirement7 : Violation Comment and Like Requirements](#requirement7--violation-comment-and-like-requirements)
-[Requirement8 : Build Watchlist Requirements](#requirement8--build-watchlist-requirements)
-
***
[Requirement9 : User Requirements](#requirement9--user-requirements)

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


### Requirement2 : Create Violation Requirements
**Req2.1 :** The participant shall create a new violation on mobile and web applications and shall fill out a form containing the following information in order to create a new violation :   
    
These fields are common for all types of violation.   
``` 
- title* 
     - Descriptive sentence about violation, title shall not be longer than 255 character.

- type * 
     - One of the given types of violation in Req2.2 .

- description
     - Description shall not be longer than 1000 character.

- violation media (photo, video, audio) *
     - Violation media can be a photo, video and audio. It changes according to violation type’s. Detailed information is provided types of violation description in

- date *
     - The system shall get current date as violation’s date automatically. The participant shall not identify violation date.

- dangerLevel  
     - This field is about level of danger that violation causes.Values for dangerLevel : 
		- low
		- medium
		- high

- frequency of occurrence  
     - Values for frequency of occurrence : 
		- low
		- medium
		- high

- tags 
     - The participant shall tag the violations. Each violation can have maximum 5 tags.

- latitude *   
     - The participant shall provide location data. It can be participant’s current location or different place’s location.

- longitude *
     - The participant shall provide location data. It can be participant’s current location or different place’s location.

- address 
     - Mobile and web applications shall get the current address from Google Places API, the participant shall be able to change address information.

- status *
     - Each violation shall has a status. While creating a new violation, system will set it’s status as “new” so the participant shall not need to select any status to create violation. Values of status : 
		-new 
		-in progress
		-fixed
		-not fixed
		-not violation
```

**Req2.2 :**  The participant shall create following types of violation :  

``` 
1. Kaldırım ranpaları   
2. Mimari Engeller 
3. Araba Park Yeri 
4. Otobüs Durakları 
5. Şehir Mobilyaları
6. Binalara Erişim
7. Bina ici Eşyalar
8. Aydınlatma
9. Renkler
10. iletişim araçları
11. Anahtar ve prizler
12. Yangın emniyeti
13. İşaret ve tabelalar 
14. Diğer
```	
	
**Req2.2.1 :** The participant shall provide following information in order to create a new "Kaldırım Ranpaları" violation. 
``` 
- slope - _shall be max 1/12._ 
- width - _shall be minimum 915mm_ 
- surface coating problem - _shall be yes or no_
- photo * 
- video 
```
**Req2.2.2 :** The participant shall provide following information in order to create a new _"Mimari Engeller "_ violation. 
``` 

```

**Req2.2.3 :** The participant shall provide following information in order to create a new _"Araba Park Yeri"_ violation. 
``` 

```

**Req2.2.4 :** The participant shall provide following information in order to create a new _"Otobüs Durakları"_ violation. 
``` 

```

**Req2.2.5 :** The participant shall provide following information in order to create a new _"Şehir Mobilyaları"_ violation. 
``` 

```

**Req2.2.6 :** The participant shall provide following information in order to create a new _"Binalara Erişim"_ violation. 
``` 

```

**Req2.2.7 :** The participant shall provide following information in order to create a new _"Bina ici Eşyalar"_ violation. 
``` 

```

**Req2.2.8 :** The participant shall provide following information in order to create a new _"Aydınlatma"_ violation. 
``` 

```

**Req2.2.9 :** The participant shall provide following information in order to create a new _"Renkler"_ violation. 
``` 

```

**Req2.2.10 :** The participant shall provide following information in order to create a new _"iletişim araçları"_ violation. 
``` 

```

**Req2.2.11 :** The participant shall provide following information in order to create a new _"Anahtar ve prizler"_ violation. 
``` 

```

**Req2.2.12 :** The participant shall provide following information in order to create a new _"Yangın emniyeti"_ violation. 
``` 

```

**Req2.2.13 :** The participant shall provide following information in order to create a new _"İşaret ve tabelalar "_ violation. 
``` 

```

**Req2.2.14 :** The participant shall provide following information in order to create a new _"Diğer"_ violation. 
``` 

```


### Requirement3 : Update Violation Requirements
**Req3.1 :** The participant shall edit all information about any existing violation or add missing fields.
``` 
- title*   
- type * 
- description
- violation media (photo, video, audio) *
- dangerLevel  
		- low
		- medium
		- high
- frequency of occurrence   
		- low
		- medium
		- high
- tags 
- latitude *   
- longitude *
- address
- status *
		-new 
		-in progress
		-fixed
		-not fixed
		-not violation
- all specific fields of each type of violation which are defined in Req2.2.X sections
```

**Req3.2 :** The system shall provide _"last update"_ and _"last updater"_ information to the participant.   
     
**Req3.3 :** The participant shall change status. There shall not be any constraint between violation’s status. 

**Req3.4 :** The participant shall provide violation media (photo, video or audio , it can be changed according to type of violation) while changing a violation’s status as fixed.  The system shall not allow the participant to set fixed unless he/she upload a media.   

(Required media according to types of violation information is provided in Req2.2.X sections)  



### Requirement4 : List/Search Violation Requirements
**Req4.1 :** The participant shall list nearby violations (nearby 10 km.) on mobile and web applications. 

**Req4.2 :** The participant shall search violations according to following criteria : 
``` 
- location
- title
- type
- status
- date
- danger level
- tag
- rank (number of like)
```

**Req4.3 :** The list of violation shall contain these following violation’s attribute : 
``` 
- Title
- Media thumbnail 
- Type
- Date
- Location
- Number of like (rank)
- Number of comment
- tags 
```

**Req4.4 :** The participant shall like  or follow the violation in list interface on mobile and web applications.   

**Req4.5 :** The participant shall display selected violation’s details by clicking list on mobile and web applications.


### Requirement5 : Display Violation Requirements
**Req5.1 :** The participant shall see all details about any violation. Following information shall be provided to the participant on mobile&web applications : 
``` 
- title  
- type 
- description
- violation media (photo, video, audio) 
- dangerLevel  
- frequency of occurrence   
- tags 
- latitude  
- longitude 
- address
- status 
- all specific fields of each type of violation which are defined in Req2.2.X sections.
- ranks (number of like)
- comments 
	- comments provider
	- comments content 
	- comment date
	- comment media
```

**Req5.2 :**  Display violation interface on mobile and web applications shall allow to enter comment or like violation . Comments and like operations requirements are given at [TODO]


**Req5.3 :**  Display violation interface on mobile and web applications shall allow to edit violation. Update violation given in [Requirement3 : Update Violation Requirements](#requirement3--update-violation-requirements)

**Req5.4 :** Display violation interface on mobile and web applications shall allow to delete violation according to details in [TODO]

**Req5.5 :** Display violation interface on mobile and web applications shall allow to follow violation.

**Req5.6 :** Display violation interface on mobile and web applications shall allow to share violation on social media platforms. 



### Requirement6 : Delete Violation Requirements
**Req6.1 :** The system shall not allow to delete any violation on mobile and web applications.   
  
**Req6.2 :** The participant shall be able to delete her/his own violation in 10 minutes after creating it. 

**Req6.3 :** The Admin shall delete any violation which is reported as  explicit content on the system.

### Requirement7 : Violation Comment and Like Requirements 
**Req7.1 :** The participant shall comment to any existing violation. Comment shall contain following fields : 
``` 
- the participant’s username 
- comment content
- comment media (image, video , audio (it can be changed according to type of violation))
- comment date
```

**Req7.2 :** The participant shall display all comments related with any existing violation.

**Req7.3 :** The participant shall like any violation. 

**Req7.4 :** The participant shall display number of likes related with any existing violation.


### Requirement8 : Build Watchlist Requirements
**Req8.1 :**  The participant shall follow any specific violation. 

**Req8.2 :**  The system shall notify the participant when the participant’s following violations are changed via push notification.  

**Req8.3 :**  The participant shall list watchlist and see details of following violations which are defined in [Requirement5 : Display Violation Requirements] (#requirement5--display-violation-requirements)


### Requirement9 : User Requirements
**Req9.1 :**  The participant shall update or edit her/his profile information. 
``` 
- username 
- profile photo
- full name 
- gender
- birthday 
```
**Req9.2 :**  The participant shall display all profile information about himself/herself. 

**Req9.3 :**  The participant shall connect social media accounts 
``` 
- facebook
- twitter
- google plus 
```

**Req9.4 :**  The participant shall see his/her own history.   
* Closed violation list provided by participant
* Open violation list provided by participant