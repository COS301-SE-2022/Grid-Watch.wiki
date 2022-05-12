# SRS Documentation for the Gridwatch System

### Created by the Denied Access Team of the University of Pretoria COS 301 Module
* Anru Nel (u20646284)
* Joshua Young (u20442018)
* Leonardo Wessels (u17229457)
* Tshegofatsho Motlatle (u17066736)
* Thebe Kgaphola (u18371435)

## User Characteristics
## Functional Requirements
### Functional Requirements
# SRS Functional Requirements
## As follows are the function and non-functional requirements for the Gridwatch System henceforth referred to as the GS
### Functional Requirements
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
    2.5.	GS shall provide a guest facility to provide more information about the issue being registered  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.	GS shall require a user to pin the location of the issue being registered  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.2.	GS shall require a user to take a picture of the issue being registered  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.3.	GS shall require a user provide a description of the issue being registered
3.	GS shall provide a web-based portal (referred to as GSWP) for authorized officials  
    3.1.	GS shall display user created tickets to an authorized official  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.	GS shall allow a user to sort displayed tickets  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.1.	GS shall allow an official to sort tickets by upvotes  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.2.	GS shall allow an official to sort tickets by ticket progress  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.3.	GS shall allow an official to sort tickets by pending acceptance status  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1.4.	GS shall allow an official to sort tickets by ticket opened status  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.2.	GS shall display average time to complete similar issues  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3.	GS shall allow a ticket to be explored  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3.1.	GS shall allow an official to request the dispatch of a technical team   
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3.2.	GS shall allow an official to view details about a user created issue  
4.	GS shall communicate newly registered issues to authorized officials  
    4.1.	GS shall create an entry for the registered issue on the GSWP
5.	GS shall provide a cell phone application for technicians  
    5.1.	GS shall create work requests ticket for issues brought forward by authorized officials  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.1.	GS shall allow a technician to request or deny work requests  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.2.	GS shall upon a work request acceptance, allow a technician to communicate work request details with the public  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.2.1.	GS shall communicate to the public a work requests work start date  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.2.2.	GS shall communicate to the public a work requests estimated repair cost  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.2.3.	GS shall communicate to the public a work requests estimated repair time
6.	GS shall provide a cell phone application for the public  
    6.1.	GS shall facilitate a user viewing all reported outages in their area  
        6.1.1.	GS shall provide information about specific outages in a user’s area  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1.1.1.	GS shall provide the estimated progress of a ticket to the user  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1.1.2.	GS shall provide the estimated cost of a ticket to the user  
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1.1.3.	GS shall provide the ticket start date to a user  
        6.1.2.	GS shall allow users to upvote tickets for a higher priority

## Service Contracts
## Class Diagram
## Use Case Diagram

![Gridwatch](https://user-images.githubusercontent.com/100613227/168118471-84b41dc2-fa2d-4f73-99e9-f2471d5dffe7.jpg)

## Quality Requirements
## Trace-ability Matrix