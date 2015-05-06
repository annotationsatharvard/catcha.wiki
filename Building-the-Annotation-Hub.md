### 1. Dependencies
Ensure that the following dependencies are installed:
* Java 7
* Tomcat 7
* Grails 2.2.5 (for developers only)
* MySQL 5.x+ 

It is recommended that you install Grails using GVM (http://gvmtool.net/). However, if you'd prefer to install it manually you can grab a previous release from https://grails.org/download.html.

### 2. Project structure

In order to build the Annotation Hub it is necessary to replicate the following structure:

* catcha
* annotationframework/AfShared
* annotationframework/AfSecurity
* annotationframework/AfPersistence

For reaching this configuration you can run the following commands in your shell:
```
$ git clone https://github.com/annotationsatharvard/catcha.git
$ git clone https://github.com/annotationframework/AfShared.git
$ git clone https://github.com/annotationframework/AfSecurity.git
$ git clone https://github.com/annotationframework/AfPersistence.git
```

### 3. Generating the WAR file

In order to generate the war file properly you need to position in the root of the main (catcha/Catch) Grails project and to run the following grails instruction:
```
grails war
```

This will generate the war file in the directory catcha/target

### 4. Deploying the war file

Copy the war file in the webapps directory of Tomcat or use Tomcat Manager to upload the WAR file to your Tomcat instance.

### 5. Creating the configuration file

All the Annotation Hub configurations have been externalized in the file **Catch-config.properties** (case sensitive), which content will look similar to the following:


    af.shared.name=CATCH-A
    af.shared.title=CATCH-A, Annotations at Harvard

    af.shared.logo.title=CATCH
    af.shared.logo.subtitle=Annotation Hub

    af.shared.copyright.label=Annotations @ Harvard 
    af.shared.copyright.link=http://www.annotations.harvard.edu/

    af.security.initialize.user=true
    af.security.moderation.user.request=true

    af.node.organization=Massachusetts General Hospital
    af.node.administrator.name=Dr. Paolo Ciccarese
    af.node.administrator.email.to=paolo.ciccarese@gmail.com
    af.node.administrator.email.display=paolo dot ciccarese at gmail.com

    # af.node.base.url=http://purl.org/catcha/1/ 
    af.node.base.url=http://localhost:8080/catch/

The **Catch-config.properties** file has to be included in the Tomcat classpath.