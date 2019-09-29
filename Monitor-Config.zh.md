* ### 获取网关服务
  * 打开SAP客户端，T-Code: `SMGW`
  * 菜单栏 → goto → Parameters → Display → 找到属性`gateway service`
    * e.g. `sapgw00`

* ### Linux系统
  * 打开`/etc/services`文件，于末尾添加以下内容：
  ````
  sapgw00    3300/tcp                    #SAP Gateway
  ````

* ### Windows系统
  * 打开`C:\Windows\System32\drivers\etc\services`文件，于末尾添加以下内容：
  ````
  sapgw00    3300/tcp                    #SAP Gateway
  ````

* #### `请把sapgw00替换成在SAP获取的网关服务名称！`