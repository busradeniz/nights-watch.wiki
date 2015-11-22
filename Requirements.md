#Contents
1. [Introduction](#introduction)
2. [Definitions](#definitions)
3. [Requirements](#assumptions) 
  1. [Requirement1 : Sign In/Sign Up Requirements](#requirement1--sign-insign-up-requirements)
  2. [Requirement2 : Create Violation Requirements](#requirement2--create-violation-requirements)
  3. [Requirement3 : Update Violation Requirements](#requirement3--update-violation-requirements)
  4. [Requirement4 : Change Violation Status](#requirement4--change-violation-status)
  5. [Requirement5 : List/Search Violation Requirements](#requirement5--listsearch-violation-requirements)
  6. [Requirement6 : Display Violation Requirements](#requirement6--display-violation-requirements)
  7. [Requirement7 : Delete Violation Requirements](#requirement7--delete-violation-requirements)
  8. [Requirement8 : Violation Comment and Like Requirements](#requirement8--violation-comment-and-like-requirements)
  9. [Requirement9 : Build Watchlist Requirements](#requirement9--build-watchlist-requirements)
  10. [Requirement10 : User Operations Requirements](#requirement10--user-operations-requirements)
  11. [Requirement11 : Violation Reporting](#requirement11--violation-reporting)
  12. [Requirement12 : Administration Operation Requirements](#requirement12--administration-operation-requirements)

## Introduction : 
Night's Watch is an application which provides a platform where users can report violations in their environment and update/follow/comment/like them. The goal of this documentation is comprehensively explain Night's Watch system requirements. 

## Definitions : 
**Req :** Requirement

**Pri :** Priority

**Prioritization of requirements :**
```
AM: Absolute must
M : Must
NH : Nice to have 
```

**_Fields that are marked with a * are mandatory_**

## Requirements : 
### Requirement1 : Sign In/Sign Up Requirements

**Req1.1 :** The participant will create a new user on mobile & web applications and will fill out a form containing the following information in order to create a new user.  **_Pri : AM_**
```          
-email *   
     - Email shall be unique for each user

-username * 
     - Username shall be unique for each user and length limit shall be 20 character . Username can contain lower/upper case letters and numeric characters [0,9]

-password * 
     - Password should be at least 6 character in length and can contain lower/upper case letters,numeric characters [0,9]  and special characters.
     - Password field in mobile and web UI shall display in secure mode. 
```

**Req1.2 :** Email verification shall be done by sending a confirmation email to email address which is provided by participant.  **_Pri : M_** 

  * System shall send an email to participant’s email address with a web link and random character string.Unless participant verify email account , create user process shall not be completed and participant shall not login to system. 

  * Participant shall be able to request a new confirmation email from the system. 

**Req1.3 :** Password verification shall be done on client sides by force user to enter password twice  **_Pri : M_**

  
**Req1.4 :** Participant shall login to system on mobile&web applications.Following information shall be filled to login operation. **_Pri : AM_**
``` 
username *   
password *  
```

**Req1.5 :** Mobile and web applications’s login interfaces shall provide a “Remember me” button to participant.  **_Pri : M_**

  * If participant check “Remember me” button, applications will store participant’s username and password information to use in next login operations automatically.
      - If automatic login operation fails, application shall return to login interface and request participant’s information again. 

  * If participant does not check “Remember me” button, system will need username and password information to execute login process and will show login interfaces when participant launch applications (mobile&web) at every turn.
		    
**Req1.6 :** The system shall provide “forgot password” service to the participant.   **_Pri : M_** 

  * Login interface on web and mobile applications shall contain “forgot password” button and when the participant click the button, the system shall send an email which includes a new generated password. 

**Req1.7 :** The participant shall change his/her own password by using mobile and web applications. **_Pri : M_**  

Following fields shall be filled out : 
``` 
- old password * 
     - The password that the participant has already
- new password * 
     - The password that the participant will have     
```	
   *  Password fields in mobile and web UI shall display in secure mode.  


### Requirement2 : Create Violation Requirements
**Req2.1 :** The participant shall create a new violation on mobile and web applications and shall fill out a form containing the following information in order to create a new violation :   **_Pri : AM_**
    
These fields are common for all groups of violation.   
``` 
- title* 
     - Descriptive sentence about violation, title shall not be longer than 255 character.

- group * 
     - One of the given groups of violation in Req2.2 .

- description
     - Description shall not be longer than 1000 character.

- violation media (photo, video, audio) *
     - Violation media can be a photo, video and audio. It changes according to group of violation. Detailed information is provided groups of violation description in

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

**Req2.2 :**  The participant shall create following groups of violation :  **_Pri : AM_**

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
**Req3.1 :** The participant shall edit all listed information about any existing violation or add missing fields. **_Pri : AM_**
``` 
- title*   
- group* 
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
- all specific fields of each group of violation which are defined in Req2.2.X sections
```

**Req3.2 :** The system shall provide _"last update"_ and _"last updater"_ information to the participant.   **_Pri : AM_**
     
**Req3.3 :** The system shall store all update details as violation history and shall provide to the participants.   **_Pri : NH_**


### Requirement4 : Change Violation Status 
**Req4.1 :** The participant shall change violation status. There shall not be any constraint in terms of changing status between violation’s statuses. **_Pri : AM_**

**Req4.2 :** The participant shall provide violation media (photo, video or audio , it can be changed according to group of violation) while changing a violation’s status as fixed.  The system shall not allow the participant to set fixed unless he/she upload a media.   **_Pri : AM_**

(Required media according to groups of violation information is provided in Req2.2.X sections)  


### Requirement5 : List/Search Violation Requirements
**Req5.1 :** The participant shall list nearby violations (nearby 10 km.) on mobile and web applications. **_Pri : AM_**

**Req5.2 :** The participant shall search violations according to following criteria : **_Pri : AM_**
``` 
- location
- title
- group
- status
- date
- danger level
- tag
- rank (number of like)
```

**Req5.3 :** The list of violation shall contain these following violation’s attribute : **_Pri : AM_**
``` 
- title
- media thumbnail 
- group
- date
- location
- number of like (rank)
- number of comment
- tags 
```

**Req5.4 :** The participant shall like  or follow the violation in list interface on mobile and web applications. Comment and like requirements are defined in [Requirement8-Violation comment and like requirements](#requirement8--violation-comment-and-like-requirements) **_Pri : NH_** 

**Req5.5 :** The participant shall display selected violation’s details by clicking list on mobile and web applications. **_Pri : AM_** 


### Requirement6 : Display Violation Requirements
**Req6.1 :** The participant shall see all details about any violation. Following information shall be provided to the participant on mobile&web applications :  **_Pri : AM_** 
``` 
- title  
- group 
- description
- violation media (photo, video, audio) 
- dangerLevel  
- frequency of occurrence   
- tags 
- latitude  
- longitude 
- address
- status 
- all specific fields of each group of violation which are defined in Req2.2.X sections.
- ranks (number of like)
- comments 
	- comment owner
	- comments content 
	- comment date
	- comment media
- violation history 
```

**Req6.2 :**  Display violation interface on mobile and web applications shall allow to enter comment or like violation . Comments and like operations requirements are provided in [Requirement8-Violation comment and like requirements](#requirement8--violation-comment-and-like-requirements) **_Pri : M_** 


**Req6.3 :**  Display violation interface on mobile and web applications shall allow to edit violation. Update violation given in [Requirement3 : Update Violation Requirements](#requirement3--update-violation-requirements) **_Pri : AM_** 


**Req6.4 :** Display violation interface on mobile and web applications shall allow to delete violation according to details in [Requirement7 : Delete Violation Requirements](#requirement7--delete-violation-requirements)  **_Pri : NH_** 


**Req6.5 :** Display violation interface on mobile and web applications shall allow to follow violation. **_Pri : NH_** 


**Req6.6 :** Display violation interface on mobile and web applications shall allow to share violation on social media platforms.  **_Pri : NH_** 



### Requirement7 : Delete Violation Requirements
**Req7.1 :** The system shall not allow to delete any violation on mobile and web applications.  **_Pri : NH_**  
  
**Req7.2 :** The participant shall be able to delete her/his own violation in 10 minutes after creating it.  **_Pri : NH_** 

**Req7.3 :** The Admin shall delete any violation which is reported as  explicit content on the system.  **_Pri : AM_** 

### Requirement8 : Violation Comment and Like Requirements 
**Req8.1 :** The participant shall comment to any existing violation on mobile and web applications.  **_Pri : AM_** 
Comment shall contain following fields :  
``` 
- comment owner
- comment content
- comment media (image, video , audio (it can be changed according to group of violation))
- comment date
```

**Req8.2 :** The participant shall display all comments related with any existing violation. **_Pri : AM_**

**Req8.3 :** The participant shall like any violation.  **_Pri : AM_**

**Req8.4 :** The participant shall display number of likes related with any existing violation. **_Pri : M_**


### Requirement9 : Build Watchlist Requirements
**Req9.1 :**  The participant shall follow any specific violation on mobile and web applications.  **_Pri : NH_**

**Req9.2 :**  The system shall notify the participant when the participant’s following violations are changed via push notification.    **_Pri : NH_**

**Req9.3 :**  The participant shall list watchlist and see details of following violations which are defined in [Requirement6 : Display Violation Requirements] (#requirement6--display-violation-requirements)   **_Pri : NH_**

**Req9.4 :**  The participant shall unfollow any violation which is already followed by the participant at any time.   **_Pri : NH_**


### Requirement10 : User Operations Requirements
**Req10.1 :**  The participant shall update or edit her/his profile information on mobile and web applications.  **_Pri : AM_**
``` 
- username 
- profile photo
- full name 
- gender
- birthday 
- short bio 
```
**Req10.2 :**  The participant shall display all profile information about himself/herself.  **_Pri : AM_**

**Req10.3 :**  The participant shall connect social media accounts.  **_Pri : NH_**
``` 
- facebook
- twitter
- google plus 
```

**Req10.4 :**  The participant shall display his/her own history on mobile and web applications.   **_Pri : M_** 

  * Closed violation list provided by participant

  * Open violation list provided by participant

**Req10.5 :**  The participant shall display his/her watchlist.  **_Pri : NH_** 

**Req10.6 :**  The participant shall change existing password on mobile and web applications.  **_Pri : AM_**

**Req10.7 :**  The participant shall logout from the system on mobile and web applications.  **_Pri : AM_**


### Requirement11 : Violation Reporting 
**Req11.1 :**  The participant shall display graphical report on mobile and web applications.  **_Pri : NH_** 
Criterias will be : 

``` 
- group
- status
- date
- danger level
- tag
- rank (number of like)
```

### Requirement12 : Administration Operation Requirements
**Req12.1 :**  The participant shall report abuses via using mobile and web applications.  **_Pri : NH_**

**Req12.2 :**  The admin shall display all abuse report and edit/remove relevant violations.  **_Pri : NH_**

 




