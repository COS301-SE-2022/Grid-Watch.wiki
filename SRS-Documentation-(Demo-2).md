# SRS Documentation for the Gridwatch System

### Created by the Denied Access Team of the University of Pretoria COS 301 Module
* Anru Nel (u20646284)
* Joshua Young (u20442018)
* Leonardo Wessels (u17229457)
* Tshegofatsho Motlatle (u17066736)
* Thebe Kgaphola (u18371435)

## Introduction
The vision of this project is to provide a customer relationship manager for a citizen who would like to report and receive feedback on a municipal issue that they are experiencing in their area. The goal is to provide an easy to follow, consistently updated, system that will serve as a way for a customer to keep track of their issues and a management system for city officials and technician teams trying to resolve the issue. 

The need for this application is seen daily. With multiple reports of hundreds of "check-up" calls happening daily on our municipal grid ([2000 Calls Linked to Power Outages](https://ewn.co.za/2022/04/11/over-2-000-phone-calls-logged-with-jhb-city-power-due-outages-linked-to-rain), [Electrical Outage Results in 800 calls](https://tdpelmedia.com/13-suburbs-without-electricity-as-disrespectful-city-power-deals-with-more-than-800-calls), [Power Outage Results in 3000 Calls](https://947.co.za/articles/2022/04/16/city-power-hopes-to-restore-power-to-several-areas-after-receiving-3-000-calls)) the need for a system which can streamline this process is almost essential. We intend to provide a ticketing system which allows for this check-up system with some automated features.
## User Characteristics

1. Normal User  
This would define a typical everyday user of the GridWatch System. This user would use the system to create an issue, edit an issue, check information about their issue and view issues in their area.

2. City Official  
This would be a member of a city municipality who would use the system to dispatch issues, sort through all issues based on their features and view all issues that are open

3. Technician Team
This would be the group of people that receive dispatched issues from the City Officials. The tech teams would use this system to update progress issues, accept or deny new requests and provide other basic information about issues.

## Functional Requirements  
### Requirements

1.	GS shall allow a user to register an account with the GS  
    1.1.	GS shall provide a user the same issue registration functionality as a guest  
    1.2.	GS shall register tickets that are created by a user to that user  
    1.3.	GS shall allow a user to view updates on a user’s issue  
    1.4.	GS shall keep a hidden rating of a user to measure the validity of their issue reports  
2.	GS shall allow a guest to register an issue  
    2.1.	GS shall allow a power failure to be registered  
    2.2.	GS shall allow a water supply failure to be registered  
    2.3.	GS shall allow a pothole to be registered  
    2.4.	GS shall allow a sinkhole to be registered  
    2.5.    GS shall allow a user to upload a picture with the issue they are registering  
    2.6.	GS shall provide a guest facility to provide more information about the issue being registered  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.6.1.	GS shall require a user to pin the location of the issue being registered  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.6.2.	GS shall require a user to take a picture of the issue being registered  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.6.3.	GS shall require a user provide a description of the issue being registered
3.	GS shall provide a web-based portal (referred to as GSWP) for authorized officials  
    3.1.	GS shall display user created tickets to an authorized official  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.	GS shall allow a user to sort displayed tickets  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.1.	GS shall allow an official to sort tickets by upvotes  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.2.	GS shall allow an official to sort tickets by ticket progress  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.3.	GS shall allow an official to sort tickets by pending acceptance status  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.4.	GS shall allow an official to sort tickets by ticket opened status  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.5.	GS shall allow an official to sort tickets by ticket location  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.6.	GS shall allow an official to sort tickets by the date the ticket was created  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.2.	GS shall display average time to complete similar issues  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3.	GS shall allow a ticket to be explored  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3.1.	GS shall allow an official the option to dispatch a ticket to tech teams  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3.1.1.	GS shall ensure that tickets are automatically sent to relevant tech teams  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3.2.	GS shall allow an official to view details about a user created issue  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3.3.	GS shall allow an official to update the status of a ticket
4.	GS shall communicate newly registered issues to authorized officials  
    4.1.	GS shall create an entry for the registered issue on the GSWP  
    4.2  GS shall send a notification to authorized officials currently using the GS
5.	GS shall provide a cell phone application for technicians  
    5.1.	GS shall display tickets relevant to the technicians
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
        5.1.1.	GS shall allow a pending ticket to be explored  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.1.1	GS shall allow a pending ticket to be accepted or denied  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.1.1.1	GS shall, upon a ticket being accepted, assign the ticket to the accepting tech team  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.1.1.2	GS shall, upon a ticket being denied, mark the ticket as not suitable for the denying tech team.  
        &nbsp;&nbsp;5.1.2.	GS shall allow an accepted ticket to be explored  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.2.1	GS shall allow a technician to communicate ticket details with the public    
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.2.1.	GS shall communicate to the public a ticket work start date  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.2.2.	GS shall communicate to the public a ticket estimated repair cost  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.2.3.	GS shall communicate to the public a ticket estimated repair time  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.2.2	GS shall allow a technician to update the status of a ticket
6.	GS shall provide a cell phone application for the public  
    6.1.	GS shall facilitate a user viewing all reported outages in their area  
        6.1.1.	GS shall provide information about specific outages in a user’s area  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1.1.1.	GS shall provide the estimated progress of a ticket to the user  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1.1.2.	GS shall provide the estimated cost of a ticket to the user  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1.1.3.	GS shall provide the ticket start date to a user  
        6.1.2.	GS shall allow users to up-vote tickets and for that tickets up-votes to be attached to the issue
### Subsystems

![Gridwatch](https://user-images.githubusercontent.com/100613227/168118471-84b41dc2-fa2d-4f73-99e9-f2471d5dffe7.jpg)

## Quality Requirements

1. Scalability  
    1.1. The system must be able to service requests from up to 100 000 users within 10 seconds.  
    1.2. The system must have a serviceable (meaning providing an application which meets core requirements) to the following Operating Systems including Windows, MacOs, Android and IOS.
2. Reliability  
    2.1. The system must not, in the case of an unexpected event, lose user information.  
    2.2. The system must not, in the case of an unexpected event, lost ticket information.  
    2.3. The system should be usable again within 30 minutes of an unexpected event.  
    2.4. There should not be a time where the system is unavailable except for an unexpected event. 
3. Maintainability  
    3.1. Each application should run independent of one another meaning that if one application were to be disabled or not run that other applications should be usable.
4. Security  
    4.1. Every password stored should be hashed.  
    4.2. Every password should have salt added to it and this salt should be hashed and stored.  
    4.3. Every input that would send a query through to a database should be sanitized.
5. Usability  
    5.1. Every page which is presented to a user will have a back button  
    5.2. No page presented to a user will contain any dead links.    
    5.3. No page should have overlapping content at any screen size.  

## Service Contracts

[Our Contracts](https://docs.google.com/document/d/1_MseKhbbCtb429Wd2ccoPvzcKfJ5YGE39PJHzBluYms/edit?usp=sharing)

## Class Diagram

![Class Diagram](https://user-images.githubusercontent.com/100613227/168155525-e9d6675a-b271-480d-91c9-bcda1c0cbcde.jpg)


## Trace-ability Matrix

![image](https://user-images.githubusercontent.com/100613227/168158965-4b20a046-3ff2-43d2-acf6-00b5d2ed59d7.png)

## User Stories

![image](https://user-images.githubusercontent.com/100613227/168221713-c603d7a1-4882-4509-9ef6-1629bd9c2503.png)

## Architecture
In this section we will discuss the architectures that our system will use.

### Design Strategy
Our architectural design strategy choice was to use the decompositional strategy. This strategy means that we are able to generate our approach to choosing architectural patterns by reducing our use cases into sub-systems and identifying suitable architectural patterns to suit the needs of the specific sub-system. 

### Styles
There are two primary choices of styles that we would like to represent in our system:  
1. Service-Oriented Architectures. This style was chosen as the system will need to communicate with an API and to a shared database. Each of these will need to act as a service consumer and sometimes as a service provider. The system will also need to integrate some AI technologies which may not be written in the same language as front-end services or the system API. 
2. Layered Architectures. This style lends itself directly to scalability. We intend to use this style to facilitate many users.

### Design & Pattern  
  
Below is a visual representation of our entire systems architecture:

![Untitled Diagram drawio](https://user-images.githubusercontent.com/100613227/172830486-b0f4a0f8-c944-44a6-94fe-32183bcf8fd6.png)

A brief re-explanation of the system should be given before continuing. Above we see 3 separate clients being represented which all communicate with the same centralised database. These clients are each 2 layered architectures and each client performs its own operations. Each client, while having a similar structure, each are present to serve a different user of the system.

From here we will present an explanation for each architecture. 

1. The use of a layered architecture allows us to separate our front-end sub-systems from our application layers sub-systems. This provides scalability as more layers can be introduced and flexibility as changes need only be made in their specific layer. 
2. For our presentation layer we are using an MVC architecture to manage our front-end systems and provide an up to date view for our users. Using an MVC architecture also allows for modular updates and contributes towards our quick loading client.
3. The system will require some AI functionality at each client and to service this we are using a main program and subroutine architecture. This architecture enables us to have one main AI program that can easily be added to and modified. 

### Constraints

1. Clients developed should be cross-platform. Mobile applications should service both IOS and Android while web clients should service Windows and MacOS
2. The architecture that is chosen should be easily scalable. 
3. The system should be able to be hosted using cloud services. 


## Technology Choices
1. Front-end: AngularJS
2. Back-end: Narwhal and NestJS
3. Database: PostgreSQL
4. Hosting: Azure