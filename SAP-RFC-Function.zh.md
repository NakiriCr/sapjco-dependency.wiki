* ## 简介
  RFC是对一个函数模块的调用。
在SAP系统中，远程调用的能力由RFC接口系统提供。RFC允许在不同的SAP系统(R/3与R/2)之间，或SAP系统与非SAP系统之间进行调用。

* ## 函数结构
  SAP RFC函数与普通SAP函数一样，只是多了允许远程调用的功能。<br>
  函数的基本结构：`FUNCTION_NAME(IMPORT, EXPORT, CHANGING, TABLES, EXCEPTIONS)` <br>
  * **IMPORT** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 函数调用`入参`
  * **EXPORT** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 函数调用`出参`
  * **CHANGING** &nbsp;&nbsp;&nbsp; 变更
  * **TABLES** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 函数调用时，既可作为`入参`也可作为`出参`（类似Java对象）
  * **EXCEPTIONS** &nbsp; 定义异常类型

* ## SAP中函数调用
  * **CALL FUNCTION** $RFC_FUNCTION_NAME **DESTINATION** $DESTINATION_NAME