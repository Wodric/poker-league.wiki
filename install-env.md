To easily configure your environnement to develop poker-league:
* Install Eclipse with vaadin, maven and git plugins/ Tomcat 8
* Checkout git repository
* Change TomcatPath variable in pom.xml with the catalina base
* After configuring the server, set the "Server Locations" to "Use Tomcat installation" and set Deploy path to webapps path of your tomcat
* To launch configuration verify the following java variable is set: -Dcatalina.base="your/tomcat/path"

