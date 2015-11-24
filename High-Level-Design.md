# Overall System Architecture 
System architecture will be client-server architecture. 

![Overall System Architecture](http://www.busradeniz.com/wp-content/uploads/2015/09/overall_architecture.png)


# Server Software Architecture
![Server Software Architecture Diagram](http://www.busradeniz.com/wp-content/uploads/2015/09/server_architecture.png)


## Design Principles for Server Software

### Layered architecture 
Server software has 4 main layers and each of them have a group of modules which are related each other in terms of concerns (tasks) : 
* **Persistence Layer:** responsible to communication with database.
* **Data Access Layer:** responsible to provide simplified access to data stored in persistent storage 
* **Service Layer :** responsible to process the services logic.
* **API Layer :** representation layer of server software.
* **Utility Layer :** responsible to execute overall common tasks.
 

### Separation of concerns design principle 
  - Each box in architecture diagram represents a module and addresses a separate concern.  The software will include following modules inside :  
```
- Persistence Layer : responsible to store data

- Data Access Layer : responsible to communication with database , in the system only DAL shall access to database 

- Service Layer
     -User Service : responsible to user operations (sign in, sign up,update profile, getHistory, etc.)
     -Violation Service : responsible to violation operations (create violation, update violation, etc.)
     -Comment Service : responsible to violation interaction operations (comment, getComments, etc)
     -Like Service : responsible to violation interaction operations (likeViolation, getLikes, etc)
     -Report Service : responsible to reporting operations (daily, weekly, ordered reporting, etc.)
     -Subscribe Service : responsible to violation follow-up operations 

- API Layer : representation layer of software 
- Utility Layer 
     -Log Manager : responsible for logging
     -Fault Manager : responsible for fault management
     -Configuration : responsible for configuration (localization, commons, etc.)
     -Push Service : responsible for communication with push server
     -Mail Service : responsible for communication with mail server
```

### Loose coupling principle 
* There shall not be horizontal dependency between modules and layers in software. 
* Any module shall not know the other modules' state, tasks, etc and behave according to them.
* Vertical dependency can be accepted, layers can communicate with each other.



# Clients Software Architecture
For client side, web and mobile applications, Model View Controller architecure will be applied. This type of architecture is applicable for both web and mobile sides so they have common architecture in order to simplify maintance.


![Clients Software Architecture Diagram](http://www.busradeniz.com/wp-content/uploads/2015/09/client_architecture.png)

## Design Principles for Client Software

### Layered architecture 
Client software has 4 main layers and each of them have a group of modules which are related each other in terms of concerns (tasks) : 
* **Core Layer:** responsible to communication with server and Google API.
* **Controllers Layer:** responsible to send commands to the model and controller to update the model's state and view's presentation
* **View Layer :** responsible to generate output presentation to the user based on changes in the model
* **Utility Layer :** responsible to execute overall common tasks.
 

### Separation of concerns design principle 
  - Each box in architecture diagram represents a module and addresses a separate concern.  The software will include following modules inside :  
```
- Core Layer : 
     -Rest Manager : responsible to communicate with server
     -Google API Module : responsible to communicate with Google Places API

- Controller Layers : responsible to communication with database , in the system only DAL shall access to database 
     -User Controllers : responsible to user operations (sign in, sign up,update profile, getHistory, etc.)
     -Violation Controller : responsible to violation operations (create violation, update violation, etc.)
     -Comment Controller : responsible to violation interaction operations (comment, getComments, etc)
     -Like Controller : responsible to violation interaction operations (likeViolation, getLikes, etc)
     -Report Controller : responsible to reporting operations (daily, weekly, ordered reporting, etc.)
     -Subscribe Controller : responsible to violation follow-up operations 

- View : presents UI to the user based on changes in the model

- Utility Layer 
     -Log Manager : responsible for logging
     -Configuration : responsible for configuration (localization, commons, etc.)

```

### Loose coupling principle 
* There shall not be horizontal dependency between modules and layers in software. 
* Any module shall not know the other modules' state, tasks, etc and behave according to them.
* Vertical dependency can be accepted, layers can communicate with each other.


# Entity-Relationship Database Diagram 
![](http://www.busradeniz.com/wp-content/uploads/2015/09/nightswatch_db.png)
