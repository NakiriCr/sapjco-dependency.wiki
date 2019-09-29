* ### 文件清单
  * `libsapjco3.so` → linux运行时依赖
  * `sapjco3.dll` &nbsp;&nbsp;&nbsp; → windows运行时依赖
  * `sapjco3.jar` &nbsp;&nbsp;&nbsp; → 安装测试

* ### 在Linux中安装
  * 下载仓库中`/runtime`文件夹对应架构的`libsapjco3.so`文件
  * 将`libsapjco3.so`文件置于`$JAVA_HOME/jre/lib/amd64/server/`文件夹下
  * 打开`/etc/profile`文件，于末尾添加以下内容
  ````shell
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$JAVA_HOME/jre/lib/amd64/server/
  ````
  * 执行以下命令刷新环境
  ````shell
  source /etc/profile
  ````

* ### 在Windows中安装
  * 下载仓库中`/runtime`文件夹对应架构的`sapjco3.dll`文件
  * 将`sapjco3.dll`文件置于`$JAVA_HOME/jre/bin/`文件夹下

* ### 验证是否安装成功
  * 下载仓库中`/libs`文件夹的`sapjco3.jar`文件
  * 控制台定位到该jar包的位置，执行命令`java -jar sapjco3.jar`
    * 若出现以下错误，请检查JAVA_HOME变量是否已配置；检查上述步骤是否依次完成
    ```java
    java.lang.UnsatisfiedLinkError: no sapjco3 in java.library.path
    ```
    * 若出现以下错误，请确保使用新版的`libsapjco3.so`文件（libsapjco3.so向下兼容sapjco3.jar）
    ```java
    java.lang.ExceptionInInitializerError: Native library sapjco3 is too old. Found library 
    /apps/jdk8/jre/lib/amd64/server/libsapjco3.so has version "720.440", but required is at least version...
    ```
    * 若没有出现错误，正常运行，则安装成功