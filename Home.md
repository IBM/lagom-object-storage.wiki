## Short Name
 Lagom integration with IBM Cloud Object Storage
##  Short Description
 This code pattern shows how to directly access IBM object storage from a Lagom application.  Lagom is an open source framework for architecting microservices in Java.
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

Lagom is a Swedish word which roughly translates as: “just the right amount”.  It aims to find the correct balance of boundaries between services, looking for a harmonious mix of isolation requirements, bounded contexts, and operational capabilities.

## Flow
![flow](https://github.com/IBM/Lagom-object-storage/blob/master/temparchi.png)

1. Local Lagom app is set up with access to IBM Cloud Object Storage
2. User initiates transactions with app using calls to a REST API
3. Transactions are stored locally in a Cassandra database
3. Every 5th transactions results in a status log recording in COS

# Included components
 
* [IBM Cloud Object Storage](https://control.bluemix.net/storage/objectstorage): Build and deliver cost effective apps and services with high reliability and fast speed to market in an unstructured cloud data store.
* [Lagom](https://www.lagomframework.com/): An open source framework built with the shifting from monoliths to microservices-driven application architecture in mind.
 
# Featured technologies

* [Cloud](https://www.ibm.com/developerworks/learn/cloud/): Accessing computer and information technology resources through the Internet.
* [Java](https://java.com/): A secure, object-oriented programming language for creating applications.

## Blog
[blog](https://developer.ibm.com/code/2018/06/06/lagom-application-integration-ibm-cloud-object-storage/)

## Links
* [Lagom: First Impressions and Initial Comparison to Spring Cloud](https://ordina-jworks.github.io/microservices/2016/04/22/Lagom-First-Impressions-and-Initial-Comparison-to-Spring-Cloud.html): A blogpost going further in depth about Lagom.
* [Guide to Reactive Microservices Using Lagom Framework](http://www.baeldung.com/lagom-reactive-microservices): Implementation of an example application using a reactive microservices driven architecture.
* [Meet Lagom, the latest monolith killer](https://jeroenbellen.com/meet-lagom-the-latest-monolith-killer/): A brief blogpost introduction to Lagom.
