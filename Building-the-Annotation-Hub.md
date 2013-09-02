### 1. Libraries
After making sure Java 6 is installed, these are the libraries and tools needed:

**A) Grails version 2.2.1**

Here is the archive of some of the latest Grails distributions: http://grails.org/download/archive/Grails

### 2. Project structure

In order to build the Annotation Hub it is necessary to replicate the following structure:

* catcha
  * AfShared
  * AfSecurity
  * AfPersistence
  * Catch

For reaching this configuration you can run the following commands in your shell:

     git clone https://github.com/annotationsatharvard/catcha.git
     cd catcha/
     git clone https://github.com/annotationframework/AfShared.git
     git clone https://github.com/annotationframework/AfSecurity.git
     git clone https://github.com/annotationframework/AfPersistence.git
