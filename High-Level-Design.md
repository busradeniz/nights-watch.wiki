# Overall System Architecture 
System architecture will be client-server architecture. 

![Overall System Architecture](http://www.busradeniz.com/wp-content/uploads/2015/09/overall_architecture.png)


# Server Software Architecture
![Server Software Architecture Diagram](http://www.busradeniz.com/wp-content/uploads/2015/09/server_architecture.png)


## Design Principles for Server Software

### Layered architecture 
Server software has 4 main layers and each of them have a group of modules which are related each other in terms of concerns (tasks) : 
* **Core Layer :** responsible to communication other system component : database, rest protocol implementation, Google API.
* **Service Layer :** responsible to process the services logic.
* **API Layer :** representation layer of server software.
* **Utility Layer :** responsible to execute overall common tasks.
 

### Separation of concerns design principle 
  - Each box in architecture diagram represents a module and addresses a separate concern.  The software will include following modules inside :  
```
- Database Layer
     - Database : responsible to store data

-Core Layer 
     -Data Access Layer : responsible to communication with database , in the system only DAL shall access to database
     -Google API Modul : responsible to communicate with Google API, in the system only this module shall access to Google API.
     -Communication Services : responsible to communication between clients. 

-Notification Engine : responsible to communication between software components. In the system, any module can communicate with the other module directly. 

-Service Layer
     -Registration Service : responsible to registration operations (sign in, sign up, etc.)
     -User Service : responsible to user operations (update profile, getHistory, etc.)
     -Violation Service : responsible to violation operations (create violation, update violation, etc.)
     -Comment Service : responsible to violation interaction operations (comment, like, etc.)
     -Report Service : responsible to reporting operations (daily, weekly, ordered reporting, etc.)
     -Subscribe Service : responsible to violation follow-up operations 

-API Layer : representation layer of software 
-Utility Layer 
     -Log Manager : responsible for logging
     -Fault Manager : responsible for fault management
     -Configuration : responsible for configuration (localization, commons, etc.)

```

### Loose coupling principle 
* There shall not be horizontal dependency between modules and layers in software. 
* Any module shall not know the other modules' state, tasks, etc and behave according to them.
* Vertical dependency can be accepted, layers can communicate with each other.



# Clients Software Architecture
For client side, web and mobile applications, Model View Controller architecure will be applied. This type of architecture is applicable for both web and mobile sides so they have common architecture in order to simplify maintance.


![Clients Software Architecture Diagram](http://www.busradeniz.com/wp-content/uploads/2015/09/client_architecture.png)

## Design Principles for Client Software



# Entity-Relationship Database Diagram 
![](http://www.busradeniz.com/wp-content/uploads/2015/09/nightswatch_db.png)
