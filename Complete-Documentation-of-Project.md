# Complete Documentation of GamesDashboard

Aim: The aim of the project is to get into coding with all necessary points mentioned.
Here Game Dashboard is the final output when an csv file is input to the web page. The automatic linking of Graphana Dashboard with 3 graphs is the final output.

# UML
UML diagrams basically gives the overview of the project. 
Anyone who wants to gain insight into a system, UML diagram helps there.
The use case diagram made is composed of Systems, Actors, Use Cases and Relationships. A use case is a sequence of steps which defines an interaction between an actor (a person who interacts with the system or an external system) and the system itself. Use case diagrams use the specifications of a use case and model the functional components of a system.

[UML](https://github.com/rohanmengade/game-dashboard/blob/master/UML_Use%20case.PNG)

# Metrics
Sonarqube
SonarQube analyzes the code for quality areas and presents the results on a website.
Start Sonarqube from locally and then go to http://localhost:9000/dashboard?id=com.game.dashboard%3Agame-dashboard

Screenshot
![Screenshot](https://github.com/rohanmengade/game-dashboard/blob/master/Sonarcube_Screenshot.PNG)

[Game-dashboard](http://localhost:9000/dashboard?id=com.game.dashboard%3Agame-dashboard)

# Clean Code Development
Here in the code necessary clean code is maintained.

[Clean Code](https://github.com/rohanmengade/game-dashboard/wiki/Clean-Code)

# Build Management Maven
Build management  of the the project is done with Maven and then pushed it to docker.
[YML ](https://github.com/rohanmengade/game-dashboard/blob/master/.travis.yml)
![Maven](https://github.com/rohanmengade/game-dashboard/blob/master/Maven.PNG)![Maven2](https://github.com/rohanmengade/game-dashboard/blob/master/Maven2.PNG)

# Unit-Tests
These are to ensure a section of an application meets its design and behaves as intended. Here, the some unit tests written are integrated in build.
[GameDashboardServiceTest.java](https://github.com/rohanmengade/game-dashboard/blob/master/src/test/java/com/game/dashboard/GameDashboardServiceTest.java)
![Unit Tests](https://github.com/rohanmengade/game-dashboard/blob/master/Test1.PNG)

# Continous Delivery
With continous Delivery, our code is always in a deployable state. That means many users can change it daily. On demand deployments is the main aim of CD.
With continous delivery higher quality is obtained as well as it is economical. Best products are the output of CD.
[travis](https://travis-ci.com/rohanmengade/game-dashboard/builds/148098608)

![TravisScreenshot](https://github.com/rohanmengade/game-dashboard/blob/master/Build_Travis_Master.PNG)

# IDE IntelliJ. 
IDE used is IntelliJ. 
What are your favourite Key-Shortcuts?
Shift + F10 --> Run
Shift + F9 --> Debug
Ctrl + N --> go to Class
Ctrl + Shift + N --> go to File
F9 --> resume program
Ctrl + F --> Find
Ctrl + R --> Replace
Ctrl + N --> open class
Ctrl + Shift + N --> to open file quickly
Ctrl + space --> code compilation


# DSL

# Functional Programming
Functional programming in Java follows basic concepts such as Functions as first class objects, Pure functions and Higher order functions. 
Functions as first class objects: means that developer can create an "instance" of a function, as have a variable reference that function instance, just like a reference to a String, Map or any other object. Functions can also be passed as parameters to other functions.

Pure functions:In Pure Function, the execution of the function has no side effects. The return value of the function depends only on the input parameters passed to the function.

A function is a higher order function if :  The function takes one or more functions as parameters or the function returns another function as result.

Functional programming has rules such as No state, No side effects, Immutable variables, Favour recursion over looping.



# Input project Screenshot
![Data File Upload](https://github.com/rohanmengade/game-dashboard/blob/master/Start_upload%20file.PNG)


# Output Dashboard project Screenshot
![Dashboard](https://github.com/rohanmengade/game-dashboard/blob/master/Output_Dashboard.PNG)

# Database where (MySQL) data is stored before generating dashboard
![MySQL_Screenshot](https://github.com/rohanmengade/game-dashboard/blob/master/MySQL_Screenshot.PNG)