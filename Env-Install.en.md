* ### File List
  * `libsapjco3.so` → runtime dependency for linux
  * `sapjco3.dll` &nbsp;&nbsp;&nbsp; → runtime dependency for windows
  * `sapjco3.jar` &nbsp;&nbsp;&nbsp; → test for installing

* ### Installation in Linux
  * Download the `libsapjco3.so` file of the `/runtime` folder corresponding architecture in the repository
  * Place the `libsapjco3.so` file under `$JAVA_HOME/jre/lib/amd64/server/` folder
  * Open the `/etc/profile` file and add the following at the end
  ````shell
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$JAVA_HOME/jre/lib/amd64/server/
  ````
  * Execute the following command to refresh the environment
  ````shell
  source /etc/profile
  ````

* ### Installation in Windows
  * Download the `sapjco3.dll` file of the `/runtime` folder corresponding architecture in the repository
  * Place the `sapjco3.dll` file under `$JAVA_HOME/jre/bin/` folder

* ### Verify that the installation was successful
  * Download the `sapjco3.jar` file of the `/libs` folder in the repository
  * The console locates the jar path and executes command `java -jar sapjco3.jar`
    * If the following errors occur, check that the JAVA_HOME variable is configured; check that the above steps are completed in turn
    ```java
    java.lang.UnsatisfiedLinkError: no sapjco3 in java.library.path
    ```
    * If the following errors occur, make sure to use the new version of the `libsapjco3.so` file (libsapjco3.so is downward compatible with sapjco3.jar)
    ```java
    java.lang.ExceptionInInitializerError: Native library sapjco3 is too old. Found library 
    /apps/jdk8/jre/lib/amd64/server/libsapjco3.so has version "720.440", but required is at least version...
    ```
    * If there are no errors and the installation works normally, the installation is successful