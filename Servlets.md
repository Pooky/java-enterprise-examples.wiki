Servlets are simple java scripts which allow handle, process or modify request and response with HTTP protocol. 
This Servlet Technology is basically the most simplest java interface in communication between server and client through network HTTP standard. 

When computer make request to remote server, on that server need to run some some service (container) which will listen on specific port, to which is this request forwarded. After this service notice this request, it is processed by some logic and usually response is returned. This request could be file, image, folder or something else. The service need by some logic decide what he will do with the incoming request. The request can be forwarded, rejected, processed or ignored. 

Very nice description is also here: http://eriklievaart.com/blog/cgi2.html

Most of the time, we want to generate content dynamically on server, current date, greetings to different person and so on. We need some language, which will tell server, what we want to do with content and how to handle requests and what to send as response. We have several options:

| Server 		| Language
| ------------ 	| --------------------------------
| Apache		| PHP, Perl, Python, Ruby, Rails
| MS Server		| Asp.net
| Tomcat 7 		| Java (Servlet, JSP)
| NginX | Only static files

In this case, Tomcat 7 is not really WebServer (or HTTP server) but Servlet and JSP Container which is fully complaint with Java Servlet specification.
There is many versions, which have different features, each version of Tomcat supports different one. 


Links
================
* [Servlet Specification 3.0](http://download.oracle.com/otn-pub/jcp/servlet-3.0-fr-eval-oth-JSpec/servlet-3_0-final-spec.pdf)

Servlet history
===============================
|   VERSION   |      DATE      |   JAVA EE / JDK    |                             FEATURES / CHANGES                              |
-------------|----------------|--------------------|-----------------------------------------------------------------------------|
| Servlet 4.0 | September 2017 | JavaEE 8           | HTTP/2                                                                      |
| Servlet 3.1 | May 2013       | JavaEE 7           | Non-blocking I/O, HTTP protocol upgrade mechanism                           |
| Servlet 3.0 | December 2009  | JavaEE 6, JavaSE 6 | Pluggability, Ease of development, Async Servlet, Security, File Uploading  |
| Servlet 2.5 | September 2005 | JavaEE 5, JavaSE 5 | Requires JavaSE 5, supports annotation                                      |
| Servlet 2.4 | November 2003  | J2EE 1.4, J2SE 1.3 | web.xml uses XML Schema                                                     |
| Servlet 2.3 | August 2001    | J2EE 1.3, J2SE 1.2 | Addition of Filter                                                          |
| Servlet 2.2 | August 1999    | J2EE 1.2, J2SE 1.2 | Becomes part of J2EE, introduced independent web applications in .war files |
| Servlet 2.1 | November 1998  | Unspecified        | First official specification, added RequestDispatcher, ServletContext       |
| Servlet 2.0 |                | JDK 1.1            | Part of Java Servlet Development Kit 2.0                                    |
| Servlet 1.0 | June 1997      |                    |                                                                             |
