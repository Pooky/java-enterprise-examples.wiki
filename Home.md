Welcome to the Java Overview Wiki!

Web technologies
===================

* [Servlets](./Servlets) - Simple scripts for handling request and response.
* JSP (Java Server Pages)
* JSF (Java Server Faces)
* Vaadin - Server - side java and HTML5
* GWT - Google Web Toolkit

Java Containers
========================

* [Tomcat](./Tomcat) (Servlet Container)
* [GlassFish](./GlassFish) (Servlet Container Open-source)
* [JBoss/Wildflay](./JBoss)

Build Tools
==================
* [Maven](./Maven) - repository based build tool
* [Ant](./Ant) - old similar to linux Make file 
* [Eclipse](./Eclipse) - IDE for development

Java packing formats
=======================
* [JAR](./JAR) - simple JAR (Java Archive) for common libraries or runable programs 
* [WAR](./WAR-Structure) - Web Application Archive
* [EAP](./EAP) - Enterprise Application Archive for Java EE

Java security
========================
* [Shiro](https://shiro.apache.org/) - management and authorization

Web services
======================
* JAX-RS Java API for RESTful Web Services https://docs.jboss.org/author/display/JBWS/JAX-WS+Tools
* JAX-WS Java API for XML Web Services

XML
======================
* [JAXB](./JAXB) Java Entity to XML translator

Database
====================
* Java Persistence
* Hibernate

Java EE
====================
Java Enterprise Edition is set of standards which should enable to decouple and split logic of application.

Dependency Injection
==========================
Don't use application to create new instance of class like "new Class()". Dependency Injection delegate this to Container or some other library to inject this instance into variable. Usually you need to configure it and correctly setup annotation for the variables, which need to be setup.

Container or library will after that create the new instance of Class instead of you. It's good if you want to have differend implementation of classes and switch between them. 

* https://mobiarch.wordpress.com/2013/01/11/spring-di-and-cdi-comparative-study/
* http://docs.jboss.org/weld/reference/latest/en-US/html/
