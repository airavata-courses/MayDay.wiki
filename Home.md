# Welcome to Sanjeevni !
> An online portal for people to search for information about doctors and drugs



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
 - Search practices [[https://img.shields.io/badge/working-yes-brightgreen.svg]]
 - Advanced search practices [[https://img.shields.io/badge/working%20-no-red.svg]]
 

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
	- checkout branch develop-microservice-red
		> git checkout develop-microservice-red
	- change directory to ./com.microservice.red
		> cd ./com.microservice.red
	- start red microservice
		> mvn jetty:run
- Step 4 : Set up microservice blue
	- clone repo airavata-courses/MayDay
		> git clone https://github.com/airavata-courses/MayDay.git
	- change directory to ./MayDay
		> cd ./MayDay
	- checkout branch develop-microservice-blue
		> git checkout develop-microservice-blue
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
        - install python package falcon
                > pip install falcon-cors
	- start blue microservice 
		> python ./server/\_\_init\_\_.py
- Step 5 : Setup microservice purple
	- clone repo airavata-courses/MayDay
		> git clone https://github.com/airavata-courses/MayDay.git
	- change directory to ./MayDay
		> cd ./MayDay
	- checkout branch develop-microservice-purple
		> git checkout develop-microservice-purple
	- install typescript globally
		> npm install typescript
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
	- checkout branch develop-client-rhino
		> git checkout develop-client-rhino
	- install angular cli globally
		> npm install -g @angular/cli
	- install dependencies
		> npm install
	- start front end rhino
		> ng serve
## Testing front end and microservices
- Test red microservice
	`localhost:8080/rest/test`
	> should see a OK message on the browser
- Test blue microservice
	`localhost:8000/test`
	> should see a OK message on the browser
- Test red microservice
	`localhost:3000/test`
	> should see a OK message on the browser
## Contacts
- Shashank (shashekh@iu.edu)
- Arpit (arbansal@iu.edu)
- Roja (rojraman@iu.edu)