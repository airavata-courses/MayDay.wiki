# Welcome to Sanjeevni!
> An online portal to find information about doctors, their practices and locations.


## Napkin Drawing
[[https://github.com/airavata-courses/MayDay/blob/master/Napkin%20Diagram.png|alt=napkindiagram]]



## Architecture Diagram
[[https://github.com/airavata-courses/MayDay/blob/master/Architecture%20Diagram1.jpg|alt=architecture]]


[[https://github.com/airavata-courses/MayDay/blob/master/ArchitectureDiagram.jpg|alt=architecture]]

## Proposed functionalities
 - Login [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Signup [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Google Login [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Search doctors by name [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Advanced search doctors [[https://img.shields.io/badge/working%20-no-red.svg]]
 - See Doctors nearby  [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - See recent searches  [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Logout [[https://img.shields.io/badge/working-yes-brightgreen.svg]] 

## Microservices Description
- develop-microservice-red: (Java) This service is developed for Profile management. Login, Signup and User profile modules will utilize this service. Once the user signs up with the website, the username and other details will be stored in DB and then retrieved for logging in and displaying user profile.

- develop-microservice-purple: (Typescript with Node and Express) This service acts as a gateway to "BetterDoctor API" to retrieve information about doctors and their practices as well as their contact information.

- develop-microservice-blue : (Python Falcon) This service is developed for search analytics. Once the user searches for a keyword, the information is stored and retrieved as part of recent searches or trending search.


## [Milestone 1](https://github.com/airavata-courses/MayDay/wiki/Milestone-1)
## [Milestone 2](https://github.com/airavata-courses/MayDay/wiki/Milestone-2)
## [Milestone 3](https://github.com/airavata-courses/MayDay/wiki/Milestone-3)
## [Milestone 4](https://github.com/airavata-courses/MayDay/wiki/Milestone-4)