This page provides a description of the software architecture and design according to our current system and current client requirements.

## High- level overview of the system

_insert description of 3-tier architecture?_

## High level sections of the system

_insert high level sections?_

## Architectural Viewpoints

###  4 + 1 Architectural View Model

Below we describe our system architecture in terms of the viewpoints that comprise the 4+1 Architecture View model.

**Logical View**

The logical view supports the functionality (or services) that the system should provide to its users. It includes the decomposition of the system into key abstractions in the form of objects and classes, which make use of inheritance and encapsulation.

The actors in our system include lecturers, students, and the moodle plugin. The Moodle plugin involves the use of the HTML widget for tree construction and editing, as well as question types. Therefore, the list of objects in our system is as follows:

**_INSERT CLASSES AND OBJECTS ETC_**

Our users, the lecturers and students, will have the following functionality provided to them:

Lecturer:

* The lecturer will be able to create a new question of type AVL
* The lecturer will be able to alter the settings of the question they create; they will be able to choose what the question content actually is in terms of theory.
* The lecturer will be able to construct and edit an AVL tree using the HTML widget provided by the plugin
* The lecturer will be able to add the question they have created to quizzes or assessments on Moodle.

Student:

* The student will be able to construct and edit trees as well as the information (such as height of nodes) on the trees using the HTML widget. Their answers will then be recorded, and automatically marked by the plugin upon assignment submission

The class diagram below depicts how the objects of the system interact to provide this functionality to the users. 

**_INSERT STATE OR CLASS DIAGRAM_**

**Development View**

The development view of software architecture is concerned with how the software itself is organised from the point of view of the programmers. The software is decomposed into subsystems containing interfaces. This view describes the components of the software and how they interact. 

**_ADD SOFTWARE DECOMP_**
**_INSERT COMPONENT DIAGRAM_**

**Process View**

The process view focuses on the system processes and how they communicate. It takes into account some non-functional requirements, as it is concerned with how the system behaves when running. 

**_INSERT DESCRIPTION_**

![](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=activity%20attempt%20(1).drawio#R7VzbdqM2FP2arD5llrnbj4lzmWkzXe3ydC596SJGtpkAcoWI7X59JSMMksBWGG6JJy8xByHD2VvnbB0JXxjTcHuP3PXqI%2FRAcKGPvO2FcXOh65qjjck%2FatmlFlO3UsMS%2BR5rlBtm%2Fn%2BAGUfMmvgeiLmGGMIA%2B2veOIdRBOaYs7kIwQ3fbAED%2FlvX7hJIhtncDWTrF9%2FDq9Q6tka5%2FT3wl6vsm7UROxO6WWNmiFeuBzcFk3F7YUwRhDj9FG6nIKDOy%2FySXndXcfZwYwhEWOWC3eWXP6fgb%2Ff6%2FrcPydPnL7%2B63v0l6%2BXZDRL2wOxm8S7zAOmFOJscXK9wGBCbRj6Sh1nT8zF2EZ5hF9PzCz8IpjCAaH%2BhMdr%2F0cYYwSdQOLNYsDPyM2Q3BBAG24KJPdM9gCHAaEeaZGdtRihGsDFz9yZHy2CmVQGozOYyfiwPHecuJB%2BYF1%2FgUV3Box6hGDuECK%2FgEkZucJtbi56mnvAJH68CfxkR2yPEGIbkBIi8K0pw2skaRKmFDaDxUa8jmEQeoA8x2l9FHvsrPXhnZYffiuduttzRjh1VYkcosQT4iIuctB11w1GEEQhc7D%2FzI7EMMHbpH9Ant5Izw%2BGZoZkC5umNsquKI0fsKONU1pEmdBTDBM2B1NGeP4fnqU8pQ6LUFEYLf5kgQMz%2FJiDGPowoxwDGfrSMJcbliFNKbVY%2BBrO1O6dnNyRu84xz0ZzRyKQ4L2CEy0a1MNpv7ZvRzW0Z7w5XNDHadR4KfSIP90Ob4ngXsW9svFsSODMQ0Eykj64%2BP%2FD44B0JmueDjd43No48cBCguYp8F4fMuUCiWX1DMpEg%2BSumeLz%2F9PEhvS%2BaO6jIS0UdcU%2ByH0wUMIwAaWu7IYUgeozXBy%2BdA3hm77FOk%2BXiNPDnT3yU86P9d8cgjkPAMuKbBMgUdUEmRU8BZLcFkG3XEJu8HPyehOusfQQj2iC%2F7AHCNQPmO9EaOwaNm5DhysEGtj7%2BWvj8LdeX5ChXlPQgE5S5EOVkaK5KK4RoDYxTwXaM6Yails2GRMNilih7d1dosKbaMi70LEhUQ%2BOpaI%2BEyeCJ9trEEsiX3kGjOlaThezMfeY17FuNFWIwt0rmqR0H87GEhuz%2BFQwfk%2Fi066t9V%2BXtJnxq8z41ShKk2alLZXUjx%2BN82j4PSJb057wn%2BWhc7dcswuZR9Vsh3pZH2PrxUDkcjhXDYQEiqwSizPaDJQBdYIg5EqCvmLmfjJeGJXRUUUtoKnRmkWGozGq8iHQ6Q48VKTl5m4wUOzLGHTNSpXR8Vox0FAlpvU1C9h4i9WETsj6xLEViGT%2BJ1Qqx7O6IVTL7fh3Bb6LIUW1gJHWEaZk4N1AlqbhGZIk1npZJarws%2BjFuNczQFxR76jNt4FMMq3aYE8KluMjYNoEmMl96LR2OakS7%2FguHhmqyVg6Eyvz8odKFIa9jXljXHox%2BoRRdI%2Fjse9m62WFZhiDPFmWsG4k9GGzxsSIRY0ixPsRMLtvqMCfeB8Qu7YEIfc%2Fb86%2BsKsVzshJJ9TKTUTHRKlbuOt1iYpQIEuv6rDES069ploBUVl5tDSTz9W%2BtsvRhba0yVTTOoPZWlWTE%2BqklY1Rfa1KSYjmI5WwRyelWslglOWsYGua1l7JMVRVjmt1QzdErknBXVOuh2tnF2nl9imiq0cgcVr1TDFq6WE1Sna9JHXVMSbvDeueRSf9LWPoDAUm1uG4OqzpwqFVWlYVU2XaonmYddVwesOW9G32wrZGC%2B0kS2apZrRsSTYTkZ4sKWzlkCZX0cceV9MyvtedEVIX3OSOajPgZkd3hlMh%2Fcu5164MD%2FjEt%2B3dtdXdnL0re33kAc5wgMiUXHRtv%2FDBwC3MQ6bFLnFPpiUveEZa889FwShxhi0myMU%2BU7MPHiVe2%2F7RZRxh2j544qskLrvhAizTufh%2F1xie3JW60Bp7P77EWXDbUbXhHmaBePNJ4CMnfO9WdvFZbIMrvLsySx3APU75b8pVuhW8HNkNXBK29d4Fk0OT81qJIqlknaEZcHQP1tL5nMeu0vld9ebAbaXYpcnAsBATl1T%2BhH0PopzllVoqTvKLwEUJav283eTrG4JKnrCM%2B7TNinjH9eM8bMkpRurhCMyhe0TbxnLR9PbvYj1LhBVvbhfdsNVkUd%2FsajClvbU%2BTJ84BC130VKKSzwuq%2FlOmKUeeGxCQgIx%2BQsVDNekbKrvDGvjrUDfZ23Yn1Y3qXvVsNAxF3egCCW29pry5FH%2BMwXJaEzjlnpXrl1dRvAGIJvPvCfG3d%2BYBxlR9e9Vsa86b6YGfAebFAcZWDTDD2n57aQrzJ2tSN8BIdTiRpm2vEHf47t8bI%2B%2FAOWnX5aQ2FijZ8aRerkbdAeA9uvsfbEAAJygaeNY7UVyopp1y1jtg0kLWI4f5z7uloOY%2Fkmfc%2Fg8%3D)

**Physical View**

The physical view is concerned with the physical aspects of the system: how it is physically distributed, how the distributed parts are physically connected, and how the software is mapped to the hardware. This relates to the system engineer’s point of view of the system.

**_INSERT DESCRIPTION_**
**_INSERT DEPLOYMENT DIAGRAM_**


**Scenarios or Use Case View**

This view uses the use cases (the way that roles interact with the system to achieve goals) to describe the system architecture.

**_INSERT DESCRIPTION_**
**_INSERT USE CASE DIAGRAM_**


