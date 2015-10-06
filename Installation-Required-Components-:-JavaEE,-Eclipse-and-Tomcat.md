In order to build and run swe-573 project, you need to install Java SDK, Eclipse and Tomcat. This page is about installation details for these component on Mac OS X. 

1. [Java EE 7 SDK](http://www.oracle.com/technetwork/java/javaee/downloads/index.html) 
2. [Eclipse Mars 4.5](http://www.eclipse.org/downloads/download.php?file=/oomph/epp/mars/R1a/eclipse-inst-mac64.tar.gz) 
3. [Tomcat 8](http://tomcat.apache.org/download-80.cgi) 

The JDK installer package come in an dmg and installs easily on the Mac.
After installation, open terminal :

_`java -version`_

you'll see java details : 

<p>_`java version "1.7.0_79"`_</p>
<p>_`Java(TM) SE Runtime Environment (build 1.7.0_79-b15)`_</p>
<p>_`Java HotSpot(TM) 64-Bit Server VM (build 24.79-b02, mixed mode)`_</p>

Tomcat 8.x requires Java 7 or later.

# Installing Eclipse
To install the Eclipse IDE, unpack the compressed (.zip or .tar.gz) file you downloaded from Eclipse, then move the unpacked folder into Application folder. You can use Eclipse directly after that. 


# Installing Tomcat 

1. Download a binary distribution of the core module from [here](http://tomcat.apache.org/download-80.cgi). 

2. Open the archive and now you have 'apache-tomcat-8.0.27' folder into Downloads.
~/Downloads/apache-tomcat-8.0.27

3. Open to Terminal and move the unarchived distribution to /usr/local

_`sudo mkdir -p /usr/local`_
_`sudo mv ~/Downloads/apache-tomcat-8.0.27 /usr/local`_

4. To make it easy to replace this release with future releases, we are going to create a symbolic link that we are going to use when referring to Tomcat 

_`sudo rm -f /Library/Tomcat`_
_`sudo ln -s /usr/local/apache-tomcat-8.0.26 /Library/Tomcat`_

5. Change ownership of the /Library/Tomcat folder hierarchy:
_`sudo chown -R <your_username> /Library/Tomcat`_


6. Make all scripts executable:
_`sudo chmod +x /Library/Tomcat/bin/*.sh`_


In order to start Tomcat, you should run "startup.sh" 
_`busradeniz:Downloads busradeniz$ /Library/Tomcat/bin/startup.sh`_
_`Using CATALINA_BASE:   /Library/Tomcat`_
_`Using CATALINA_HOME:   /Library/Tomcat`_
_`Using CATALINA_TMPDIR: /Library/Tomcat/temp`_
_`Using JRE_HOME:        /Library/Java/JavaVirtualMachines/jdk1.7.0_79.jdk/Contents/Home`_
_`Using CLASSPATH:       /Library/Tomcat/bin/bootstrap.jar:/Library/Tomcat/bin/tomcat-juli.jar`_
_`Tomcat started.`_

 
After starting Tomcat, you can see default Tomcat page on your browser (localhost:8080)

To stop Tomcat :  

_`busradeniz:Downloads busradeniz$ /Library/Tomcat/bin/shutdown.sh `_
_`Using CATALINA_BASE:   /Library/Tomcat`_
_`Using CATALINA_HOME:   /Library/Tomcat`_
_`Using CATALINA_TMPDIR: /Library/Tomcat/temp`_
_`Using JRE_HOME:        /Library/Java/JavaVirtualMachines/jdk1.7.0_79.jdk/Contents/Home`_
_`Using CLASSPATH:       /Library/Tomcat/bin/bootstrap.jar:/Library/Tomcat/bin/tomcat-juli.jar`_


