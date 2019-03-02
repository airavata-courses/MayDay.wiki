# Welcome to Sanjeevni !
> An online portal for searching information about doctors and drugs


## Nakpkin Drawing
[[https://github.com/airavata-courses/MayDay/blob/master/NapkinDiagram_v2.JPG|alt=napkindiagram]]



## Architecture Diagram
[[https://github.com/airavata-courses/MayDay/blob/master/arch_diagram.PNG|alt=architecture]]

## Proposed functionalities
 - Login [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Signup [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Google Login [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Search doctors by name [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Advanced search doctors [[https://img.shields.io/badge/working%20-no-red.svg]]
 - Search drugs by name [[https://img.shields.io/badge/working%20-no-red.svg]]
 - Advanced search drugs [[https://img.shields.io/badge/working%20-no-red.svg]]
 - See Doctors nearby  [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - See recent searches  [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - See frequent searches [[https://img.shields.io/badge/working%20-no-red.svg]]
 - Logout [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Search practices [[https://img.shields.io/badge/working%20-no-red.svg]]
 - Advanced search practices [[https://img.shields.io/badge/working%20-no-red.svg]]
 

## Microservices Description
- develop-microservice-red: (Java) This service is developed for Profile management. Login, Signup and User profile modules will utilise this service. Once the user sign up with the website, the username and other details will be stored in DB and then retrieved for logging in and displaying user profile.

- develop-microservice-purple: (Typescript with Node and Express) This service acts as a gateway to "BetterDoctor API" to retrieve information about doctors, practices and other drugs and medical related information".

- develop-microservice-blue : (Python Falcon) This service is developed for search analytics. Once the user searches for a keyword, the information is stored and retrieved as part of recent searches or trending search. (DB integration is in R&D, currently, a .json file is being used to store data)

## Website User Interface and Working Functionality for Milestone 1
The front end of the project is developed using Angular 7 : (Branch) - develop-client-rhino
- The user can log in using google Oauth
- The user can search for doctors using the name. - The result will be displayed in console and search result page is targetted for milestone 2
- The user can view doctors nearby on the home screen. Name of the doctor, qualification, and bio is being retrieved from service Purple.
- On click of "View more", user can see a list of keywords searched previously. This data is being retrieved from service Blue. Automatic rendering of this section is targetted for milestone2.

## Assignment 1 : [Instructions](https://github.com/airavata-courses/MayDay/wiki/Assignment1)
## Assignment 2 : [Instructions](https://github.com/airavata-courses/MayDay/wiki/Assignment2)

## Contacts
- Shashank (shashekh@iu.edu)
- Arpit (arbansal@iu.edu)
- Roja (rojraman@iu.edu)