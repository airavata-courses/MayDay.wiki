# Welcome to Sanjeevni !
> An online portal for searching information about doctors and drugs


## Nakpkin Drawing
[[https://github.com/airavata-courses/MayDay/blob/master/NapkinDiagram_v2.JPG|alt=napkindiagram]]



## Architecture Diagram
[[https://github.com/airavata-courses/MayDay/blob/master/arch_diagram.PNG|alt=architecture]]

## Proposed functionalities
 - Login [[https://img.shields.io/badge/working%20-no-red.svg]]
 - Signup [[https://img.shields.io/badge/working%20-no-red.svg]]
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


## Installation
- Step 1 : Software downloads
	- Python 2.7 from https://www.python.org/download/releases/2.7/
	- Java SE JDK 1.8 from https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
	- Npm & node from https://www.npmjs.com/get-npm
	- Maven from http://ftp.wayne.edu/apache/maven/maven-3/3.6.0/binaries/apache-maven-3.6.0-bin.zip
- Step 2 : Set environment variables and path 
	- Add environment variable MAVEN_HOME and set path to ${MAVEN_HOME}/bin
	- Add environment variable JAVA_HOME and set path to ${JAVA_HOME}/bin
	- Add environment variable NPM_HOME and set path to ${NPM_HOME}/bin
- Step 3 : Set up microservice red
	- clone repo airavata-courses/MayDay
		> git clone https://github.com/airavata-courses/MayDay.git
	- change directory to ./MayDay
		> cd ./MayDay
	- checkout branch microservice-red-release/0.1.0
		> git checkout microservice-red-release/0.1.0
	- change directory to ./com.microservice.red
		> cd ./com.microservice.red
	- start red microservice
		> mvn jetty:run
- Step 4 : Set up microservice blue
	- clone repo airavata-courses/MayDay
		> git clone https://github.com/airavata-courses/MayDay.git
	- change directory to ./MayDay
		> cd ./MayDay
	- checkout branch microservice-blue-release/0.1.0
		> git checkout microservice-blue-release/0.1.0
	- install pip
		> python -m pip install -U pip
	- install python package virtualenv
		> python -m pip install virtualenv
	- start python virtual environment
		> virtualenv venv
	- activate virtual environment
		> ./venv/bin/activate
	- install python package falcon
		> pip install falcon	
	- install python package msgpack
		> pip install msgpack
	- install python package waitress
		> pip install waitress
	- install python package falcon-cors
		> pip install falcon-cors
	- start blue microservice 
		> python ./server/\_\_init\_\_.py
<br>To test the service you can use the Test blue microservice url given below.

- Step 5 : Setup microservice purple
	- clone repo airavata-courses/MayDay
		> git clone https://github.com/airavata-courses/MayDay.git
	- change directory to ./MayDay
		> cd ./MayDay
	- checkout branch microservice-purple-release/0.1.0
		> git checkout microservice-purple-release/0.1.0
	- install typescript globally
		> npm install -g typescript
	- install dependencies
		> npm install
	- run transpiler
		> tsc
	- start purple microservice
		> npm run start:only
- Step 6 : Setup front end rhino
	- clone repo airavata-courses/MayDay
		> git clone https://github.com/airavata-courses/MayDay.git
	- change directory to ./MayDay
		> cd ./MayDay
	- checkout branch client-rhino-release/0.1.0
		> git checkout client-rhino-release/0.1.0
	- install angular cli globally
		> npm install -g @angular/cli
	- install dependencies
		> npm install
	- start front end rhino
		> ng serve
> At any point of time if you get errors like command not found even after installing npm packages, just export path of that package to $PATH or %PATH%
## Testing front end and microservices
- Test red microservice
	`localhost:8080/rest/customers/test`
	> should see a OK message on the browser
- Test blue microservice
	`localhost:8000/test`
	> should see a OK message on the browser
- Test purple microservice
	`localhost:3000/test`
	> should see a OK message on the browser
## Contacts
- Shashank (shashekh@iu.edu)
- Arpit (arbansal@iu.edu)
- Roja (rojraman@iu.edu)