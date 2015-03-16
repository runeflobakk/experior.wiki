Prerequisites
=============================

Experior uses [Maven](http://maven.apache.org) to build and launch the demo project.
_Currently, only [Firefox](http://firefox.com) is supported by the editor_.


Build project and launch demo
--------------------------------------
The Experior project consists of two Maven modules and one root Maven project.
The project must be built and installed to your local Maven repository (if you're a first-time Maven user, the meaning of this is not important right now). To build the project and try the demo, run these commands from the directory you just checked out the source code:
```
mvn install
cd experior-testapp
mvn test -P fitnesse
```

After running the last command, eventually this will be logged to your console:
```
[INFO] FitNesse started
```
together with some info about the running FitNesse server. There will also pop up a small window at the top-left of your screen. Use this to shut down the FitNesse server when you are done. To try the demo project, open up this address in Firefox: `http://localhost:8080/KravTester`. Choose a test and use the "Experior" button to the left to edit the test.