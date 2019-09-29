* ### Get Gateway Service
  * Open SAP client，T-Code: `SMGW`
  * menu → goto → Parameters → Display → find attribute `gateway service`
    * e.g. `sapgw00`

* ### Configuration in Linux
  * Open `/etc/services` file and add the following at the end
  ````
  sapgw00    3300/tcp                    #SAP Gateway
  ````

* ### Configuration in Windows
  * Open `C:\Windows\System32\drivers\etc\services` file and add the following at the end
  ````
  sapgw00    3300/tcp                    #SAP Gateway
  ````

* #### `Please replace sapgw00 with the name of the gateway service obtained in SMGW!`