** Slated for deletion after content moves to source tree in https://github.com/googlei18n/libphonenumber/pull/1853 **

# How to run the Java Demo
Shaopeng Jia, March 8th, 2011

## About this document
This document explains how to build and run the demo of the Java version of libphonenumber, **from the command line** on **Linux** or **Mac**, using Google App Engine. By following the instructions here, you can build a demo running against any revision of the Java code by supplying a jar file you build on your own, or downloading one from the [Downloads page](http://code.google.com/p/libphonenumber/downloads/list).

## Detailed steps for non-Eclipse users
### 1. Installing Google App Engine
Download and follow the instructions from [here](https://cloud.google.com/appengine/downloads) to install the Java SDK of Google App Engine. This document assumes it is named as appengine-java-sdk (you may want to rename the directory after unpacking).

### 2. Checkout the demo code
Check out the Java code if you haven't already done so:

```
git clone https://github.com/google/libphonenumber.git
```

Place the java directory on the same level with the unpacked appengine sdk directory.

If you save the appengine sdk directory in a different place, you will need to update ` java/demo/build.xml ` to point to the right location.

### 3. Get the jars for the phone number library

The ` libphonenumber `, ` offline-geocoder `, ` carrier ` and ` prefixmapper ` jars need to be saved under ` demo/war/WEB-INF/lib/ `.

You can either download them from the [Downloads page](http://repo1.maven.org/maven2/com/googlecode/libphonenumber/libphonenumber/), or you can build them yourself:

```
git clone https://github.com/google/libphonenumber.git
cd libphonenumber/java
ant jar
cp build/jar/* demo/war/WEB-INF/lib
```

### 4. Run the demo code

Start the server:
```
cd demo
ant runserver
```
This will start a server on your localhost, and you can try it out by pointing your browser to http://localhost:8080/

### Troubleshooting

If you get a warning from App Engine to ask you to upgrade your JRE to Java 1.6 or later, you might need to install Java 1.6 and point your JAVA\_HOME to it. To see your current JAVA\_HOME, use
```
echo $JAVA_HOME
```
To see the list of JDKs currently installed, use
```
update-java-alternatives -l
```
To reset the ` JAVA_HOME `, use
```
export JAVA_HOME=[path to Java 1.6 SDK]/jre
```
Now you should be able to use ` ant runserver ` to start the server on your localhost.

### Uploading your own demo App Engine application

In case you want to upload the demo to your own App Engine application, follow the steps to [register a application with App Engine](http://code.google.com/appengine/docs/java/gettingstarted/uploading.html) first. Then type the following command:
```
../appengine-java-sdk/bin/appcfg.sh update war
```
The demo will then be uploaded to ` http://application-id.appspot.com/ `