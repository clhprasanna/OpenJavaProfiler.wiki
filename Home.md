Welcome to the OpenJavaProfiler wiki!


Open Java Profiler (OJP) is intended to be used in the production environment to track or record the execution time of the public methods of an application. This tool captures the execution times of methods without requiring any changes to the source code. OJP internally makes use of Javassist API for byte code instrumentation. 

For now, OJP will be able to profile the applications deployed in Tomcat or JBoss application servers. 


# Usage Instructions

1. Extract the OpenProfiler.zip to your System folder and set the OPENPROFILER_HOME environment variable. 
Eg. OPENPROFILER_HOME = D:\OpenProfiler

2. Edit the openprofiler.properties file located in the conf subdirectory of the OpenProfiler and configure the below two properties,
appClassPath: should point to the root directory of the application classes folder to be profiled. 
Eg. 
appClassPath=%CATALINA_HOME%/webapps/CustomerInventory/WEB-INF/classes
profilingPackage: The java package of the application to be profiled for execution time. 

3. Configuration for Apache Tomact 7.0 
Edit the catalina.bat file in the ‘bin’ folder of the Tomcat and add the below line as a first statement in the “:doStart” section of the file. 
set JAVA_OPTS=%JAVA_OPTS% -javaagent:"%OPENPROFILER_HOME%\OpenProfiler-all.jar"

4. Once the application is up and running, the performance metrics for the configured application can be found in a file with name ‘perfmon.log’.