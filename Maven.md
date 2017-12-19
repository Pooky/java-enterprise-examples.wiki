Maven is build tool for java, which use repository and packing system like APT-GET in Linux distribution.

Very nice cheatsheet for maven: https://blogs.sap.com/2016/09/12/mvn/



* Link: https://maven.apache.org/
* Download: https://maven.apache.org/download.cgi
* Instal: https://maven.apache.org/install.html

Install Maven
========================

Install is really simple.

1. Download Maven
2. Unzip archive into folder
3. Add ./bin location to your %PATH% for Windows, Mac or Linux

Maven folder structure
=========================
Folder location  | Folder description
---------------- | --------------------
src/main/java |	 Application/Library sources
src/main/resources | 	Application/Library resources
src/main/filters  |	Resource filter files
src/main/webapp  |	Web application sources
src/test/java  |	Test sources
src/test/resources | 	Test resources
src/test/filters |	Test resource filter files
src/it |	Integration Tests (primarily for plugins)
src/assembly | 	Assembly descriptors
src/site |	Site
LICENSE.txt |	Project's license
NOTICE.txt |	Notices and attributions required by libraries that the project depends on
README.txt |	Project's readme


Maven test command
====================
Maven can run test for you. You can use "mvn test" to run tests.

By default Maven uses the following naming conventions when looking for tests to run:

Folder: src/test/java

    Test*
    *Test
    *TestCase

Your test class doesn't follow these conventions. You should rename it or configure Maven Surefire Plugin to use another pattern for test classes.

