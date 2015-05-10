# Drury Explorer

## Description
Drury Explorer is a mobile app to be used on Android devices which provides a tour of the Drury Campus. 
## High Level Inception
Initial Use Case Model:

![High Level Inception Use Case](https://github.com/jpolodna01/Drury-Explorer/blob/master/UseCaseDiagram1.jpg)

### Risk Analysis:

* Where do we keep the database after deployment?
* Who will maintain the app (keep info up to date, add/remove buildings)?
* Learning the Android architecture
* How to keep records of student appointments?
* WHat is the possibility/difficulty of porting from Android to Apple?
* Apple style apps are "fresh" but how will it hold up on Android?
* Accuracy of phone GPS (REALLY BAD at pinpointing exact location)

### Cost Analysis:

Initial estimate (based in math void of some important variables): 5 person months for our group

### Tech Plan:

The **Primary Technologies** are those which we felt certain it would be possible to exclude from our work given they are essential to the app and few alternatives existed.

**Primary Technologies** <br/>
1. Google Maps <br />
2. MySQL <br />
3. SQLite <br />
4. Android SDK <br />

The **Secondary and Undecided Technologies** were technologies that we were deciding between and/or not sure if they were essential. All of the technologies are not essential with the exception of the final two, Android Studios and Eclipse, as it is necessary to use one or the other for development.

**Secondary and Undecided Technologies** <br/>
1. Appery.io <br/>
2. PhoneGap <br/>
3. Appmakr <br/>
4. App inventor for android <br/>
5. Appcelerator and titanium <br/>
6. Android Studios <br/>
7. Eclipse

### Deployment Diagram:

![Deployment Diagram: High level Inception](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/DeploymentDiagramSprint1.jpg)

# Sprint 1

## Sprint 1 - Inception Phase

### Use Case:

![Use Case-Sprint 1](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/UseCaseDiagram1.jpg)

### Risk Analysis:

* Android Studio is in Beta and may be buggy or lack features we need.
* Google does not have many tutorials for android studio, most tutorials are for Eclipse.
* We need to learn Android architecture.
* Map plugins may or may not be what we need.
* We are students and each of us work a lot.

### Cost Analysis:

![Cost Estimate Sprint 1](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint%201%20Inception%20-%20Cost%20Analysis.jpg)

### Tech Plan:

* Daiv: Google Maps Expert
* Daniel: MySQL, PHP
* Josef: Android Studio, SQLite, PHP


### Deployment Diagram:

![Deployment Diagram Sprint 1 Inception](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/DeploymentDiagram1.jpg)

## Sprint 1 Elaboration Phase

Our goal with this phase was to take everything established in inception and develop it into an architecture for the construction phase of development.

### Use Case

![Use Case](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Elaboration/UseCase.jpg)

### Class Diagram

![Class Diagram](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Elaboration/ClassDiagram.jpg)

### Sequence Diagrams

![Sequence Diagram](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Elaboration/Sequence1.png)

This sequence diagram is one of three that displays how the system operates through a single request being processed. The process for doing so is identical across the other two for map and halls.

### Component Diagram

![Component Diagram](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Elaboration/Component.jpg)

### Deployment Model

![Deployment Diagram](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Elaboration/DeploymentModel.jpg)

### Acceptance Plan

Our goals for the conclusion of Sprint 1 primarily revolved around accomplishing a minimally interactive interface that would allow a user to select different pages with a tab system. This meant the user must be able to switch between different pages freely and without error.


### Construction Phase Plan

Daiv: Use Case and Class Diagrams
Daniel: Sequence Diagram, Component Model, ERD, and finished design template
Josef: Deployment Model and ERD

## Sprint 1 Construction Phase

### Use Case
![Use Case ](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Construction/UseCase.png)

### Class Diagram
![Class Diagram](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Construction/ClassDiagram.jpg)

### Component Diagram
![Component Diagram](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Construction/Component.png)

### Deployment Model
![Deployment Model](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Construction/DeploymentModel.jpg)

### ERD
![ERD](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Construction/ERD.jpg)

### Screen Template
![Screen Template Mock](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Construction/Mock.png)

### Acceptance Procedures

For acceptance we were primarily interested in the app being capable of pulling up the pages, switching the tabs, and observing the correct titles on the tabs. 

### Unit and Integration Testing

**Unit testing**
![Testing 1](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Construction/Test1.png)

**Integration Testing**
![Testing 2](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Construction/Test2.png)

### Current Issues

Action bar tabs implemented were not linked to the tabs but rather buttons, and the pages were not destroyed upon visiting a new activity page. The latter of the problems could lead to a nasty accumulation of pages that could hinder the performance of the app by consuming excessive resources.

### Transition Plan

Daiv: Use Case and Class Diagram 
Daniel: Component and Sequence Diagrams, and Risk Analysis
Josef: Tech Plan, Deployment Diagram, and Risk Analysis

## Sprint 1 Transition Phase

###  Use Case
![Use Case](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Transition/UseCase.png)

###  Class Diagram
![Class Diagram](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Transition/UseCase.png)

###  Risk Analysis

* Android Studio being in beta did not prove to be an issue
* Despite the lack of Android Studio specific tutorials, Eclipse tutorials have been sufficient
* Android Architecture is not too difficult
* Do not require plugins for the map, only Google maps API
* Regardless of being students, we were capable of completing everything we needed to.
* SQLite is a tentative risk given Sprint 1
* Google maps might not provide every desired function

### Tech Plan

* Android Studio
* Google Maps
* SQLite

Both Android Studio and Google maps were sufficient in establishing a skeletal framework for the remainder of the project and filled our needs in every manner for the first sprint. SQLite was not implemented in Sprint 1 despite our efforts to do so, but with the useful functionality it provides with on-board database management, we might very well implement it in the future.

### Component Diagram

![Component Diagram]https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Construction/Component.png)

### Deployment Diagram
![Deployment Model](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Transition/DeploymentModel.jpg)

### Sequence Diagram
**Hall Sequence**
![Hall Sequence Diagram](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Transition/SequenceHall.png)

**Department Sequence**
This was interchangeable with the hall sequence diagram, so not included.

**Map Sequence**
![Map Sequence](https://github.com/jpolodna01/Drury-Explorer/blob/master/Sprint1/Sprint1Transition/SequenceMap.png)


### Acceptance Test Report

The DU Explorer App is now capable of everything we established we were desired in it being capable of doing in our acceptance report drafted previously: pulling up pages, switching tabs, and seeing the correct titles.

### Client Meeting

Our meeting with the client was a great success as we demoed to her our app at its current stated and explained the future direction for development. Everything was received with approval and no alterations were required to our development path.

# Sprint 2

# Sprint 3