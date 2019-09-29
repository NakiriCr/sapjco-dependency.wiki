* ## Introduction
  RFC is a call to a function module. In SAP system, the ability of remote call is provided by RFC interface system. RFC allows calls between different SAP systems (R/3 and R/2), or between SAP systems and non-SAP systems.

* ## Function Structure
  SAP RFC functions, like normal SAP functions, and it allows remote calls.<br>
  Function defination：`FUNCTION_NAME(IMPORT, EXPORT, CHANGING, TABLES, EXCEPTIONS)` <br>
  * **IMPORT** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; args for `function input`
  * **EXPORT** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; args for `function output`
  * **CHANGING** &nbsp;&nbsp;&nbsp; change
  * **TABLES** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; args both for `function input` and `function output`（Similar to java object）
  * **EXCEPTIONS** &nbsp; define exception types

* ## Function Call in SAP
  * **CALL FUNCTION** $RFC_FUNCTION_NAME **DESTINATION** $DESTINATION_NAME