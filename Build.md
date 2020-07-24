# Windows and Java
A problem on Windows is that the default path to JAVA_HOME does contain spaces.  A solution is to create a directory `c:\links` and place softlinks to the respective Java installations there.  The command to use is `mklink`.  See the example below:

`mklink c:\links\jdk11 "c:\Program Files\Amazon Coretto\jdk11.0.7_10"`  
`set JAVA_HOME=c:\links\jdk11`  
`PATH=%JAVA_HOME%\bin`  

Note that for switching sdks `PATH` as well as `JAVA_HOME` need to be updated.
