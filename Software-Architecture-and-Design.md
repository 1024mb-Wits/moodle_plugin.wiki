This page provides a description of the software architecture and design according to our current system and current client requirements.

## High level overview of the system

_insert description of 3-tier architecture?_

## High level sections of the system

_insert high level sections?_

## Architectural Viewpoints

## 4 + 1 Architectural View Model

Below we describe our system architecture in terms of the viewpoints that comprise the 4+1 Architecture View model.

### Logical View

The logical view supports the functionality (or services) that the system should provide to its users. It includes the decomposition of the system into key abstractions in the form of objects and classes, which make use of inheritance and encapsulation.

The actors in our system include lecturers, students, and the Moodle plugin. The Moodle plugin involves the use of the HTML widget for tree construction and editing, as well as question types. A renderer is also involved in this 

**_INSERT CLASSES AND OBJECTS ETC_**

Our users, the lecturers and students, will have the following functionality provided to them:

Lecturer:

* The lecturer will be able to create a new question of type AVL
* The lecturer will be able to alter the settings of the question they create; they will be able to choose what the question content actually is in terms of theory.
* The lecturer will be able to construct and edit an AVL tree using the HTML widget provided by the plugin
* The lecturer will be able to add the question they have created to quizzes or assessments on Moodle.

Student:

* The student will be able to construct and edit trees as well as the information (such as height of nodes) on the trees using the HTML widget. Their answers will then be recorded, and automatically marked by the plugin upon assignment submission

The state diagram below depicts how the objects of the system interact to provide this functionality to the users. 

![State Diagram drawio (1) drawio (2)](https://user-images.githubusercontent.com/101238947/167304590-2172928e-1f3a-40fa-b17f-aca5de57a5b9.png)


## Development View

The development view of software architecture is concerned with how the software itself is organised from the point of view of the programmers. The software is decomposed into subsystems containing interfaces. This view describes the components of the software and how they interact. 

The following component diagram depicts the development view of the system.

**_ADD SOFTWARE DECOMP_**
**_INSERT COMPONENT DIAGRAM_**

## Process View

The process view focuses on the system processes and how they communicate. It takes into account some non-functional requirements, as it is concerned with how the system behaves when running. 

The following **activity diagram** depicts a process view of the system; it shows the processes of the system through activities performed by the system.

![activity attempt (1) drawio (1) drawio](https://user-images.githubusercontent.com/101238947/167308978-e95f840f-1125-41bd-8fba-747feb2a6f3b.png)


## Physical View

The physical view is concerned with the physical aspects of the system: how it is physically distributed, how the distributed parts are physically connected, and how the software is mapped to the hardware. This relates to the system engineer’s point of view of the system.

The following **deployment diagram** depicts the physical view of the system:

![deployment diagram drawio](https://user-images.githubusercontent.com/101238947/167224387-a943385c-0006-4d26-b2e0-8583cf588c00.png)


### Scenarios or Use Case View

This view uses the use cases (the way that roles interact with the system to achieve goals) to describe the system architecture.

![use cases moodle no html drawio](https://user-images.githubusercontent.com/101238947/167304001-6ea71437-1f2b-49c3-af98-1418b31c3432.png)

