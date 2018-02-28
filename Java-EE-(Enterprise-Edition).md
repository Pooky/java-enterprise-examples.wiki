Java Enterprise Edition
====================
Java EE is set of standards which was developed by Java Community and the aim is to enable better development of bigger (enterprise application) and also to decouple and split logic of application. 

This standards are mainly abstracts. Many ares of this standards is implemented differently, by various companies (vendors).


| Version | Name | Released |
| --- | --- | --- |
| Java EE 9 | J4EE, Eclipse Enterprise for Java | unknown |
| Java EE 8 | [Java EE 8, JSR 366 (Java Specification Request)](https://jcp.org/en/jsr/detail?id=366) | 18 Sep, 2017 |
| Java EE 7 | [Java EE 7, JSR 342 (Java Specification Request)](https://jcp.org/en/jsr/detail?id=342) | 28 May, 2013 |
| Java EE 6 | [Java EE 6, JSR 316 (Java Specification Request)](https://jcp.org/en/jsr/detail?id=316) | 10 Dec, 2009 |

Main ideas of Java EE
==================
* Containers
* Dependency Injection
* Persistence
* Servlets
* XML Binding
* Web-Services

Dependency Injection (DI)
==========================
Don't use application to create new instance of class like "new Class()". Dependency Injection delegate this to Container or some other library to inject this instance into variable. Usually you need to configure it and correctly setup annotation for the variables, which need to be setup.

Container or library will after that create the new instance of Class instead of you. It's good if you want to have differend implementation of classes and switch between them. 


* https://mobiarch.wordpress.com/2013/01/11/spring-di-and-cdi-comparative-study/


Web services
======================
* JAX-RS Java API for RESTful Web Services 
* JAX-WS Java API for XML Web Services

XML Binding
======================
* [JAXB](./JAXB) Java Entity to XML translator

Persistence
====================
* Java Persistence
* Hibernate

Java security
========================
Management and authorization - link: https://shiro.apache.org/

Java Mapping
================
Dozer

