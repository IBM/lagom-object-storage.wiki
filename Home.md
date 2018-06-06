## Short Name
 Lagom and IBM Cloud Object Storage
##  Short Description
 This code pattern shows how to directly access IBM object storage from a Lagom application.
## Offering Type
Cloud
## Introduction
IBM Cloud Object Storage is the ideal storage choice for a variety of use cases, such as backup and recovery, data archive, and content repository, as well as scalable cloud storage for analytics and cloud-native applications. Lagom provides an opinionated framework that acts like guide rails to speed you along the process. We demonstrate the integration of Lagom applications and IBM Cloud Object Storage in this pattern.

## Author
[Andy Shi](https://developer.ibm.com/code/advocates/andyshi/)

## Code: 
[https://github.com/IBM/Lagom-object-storage](https://github.com/IBM/Lagom-object-storage)

## Video
[![Demo Video](https://img.youtube.com/vi/enOFlo4JD6M/0.jpg)](https://www.youtube.com/watch?v=enOFlo4JD6M)

## Overview
It is commonly known that Lagom framework uses the Play Framework, an Akka message-driven runtime and Kafka for decoupling services. Lagom is also known to supports severals databases, with Cassandra being the default. However storage seems to be a topic less mentioned in Lagom. Since it happens underneath the persistence layer, most often we don't pay enough attention. IBM Cloud Object Storage offers RESTful APIs which can connect applications directly to object storage buckets. In this code pattern, we will showcase an Lagom application using REST APIs to communicate with IBM Cloud Object Storage. The built in Cassandra database serves as in-memory data store in this case.

## Flow
![flow](https://github.com/IBM/Lagom-object-storage/blob/master/temparchi.png)


## Technologies
* Lagom: An open source framework built with the shifting from monoliths to microservices-driven application architecture in mind.
* Object Storage: Automating the deployment, scaling and management of containerized applications. 

## Components
* IBM Cloud Object Storage: A highly scalable cloud storage service, designed for high durability, resiliency and security. 

## Blogs
[blog](https://developer.ibm.com/code/2018/06/06/lagom-application-integration-ibm-cloud-object-storage/)
## Links

   


