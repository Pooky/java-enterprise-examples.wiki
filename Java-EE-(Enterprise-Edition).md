Java EE
====================
Java Enterprise Edition is set of standards which should enable to decouple and split logic of application.

Current version: 

Dependency Injection (DI)
==========================
Don't use application to create new instance of class like "new Class()". Dependency Injection delegate this to Container or some other library to inject this instance into variable. Usually you need to configure it and correctly setup annotation for the variables, which need to be setup.

Container or library will after that create the new instance of Class instead of you. It's good if you want to have differend implementation of classes and switch between them. 


* https://mobiarch.wordpress.com/2013/01/11/spring-di-and-cdi-comparative-study/


Web services
======================
* JAX-RS Java API for RESTful Web Services 
* JAX-WS Java API for XML Web Services

XML
======================
* [JAXB](./JAXB) Java Entity to XML translator

Database
====================
* Java Persistence
* Hibernate

Java security
========================
Management and authorization - link: https://shiro.apache.org/

