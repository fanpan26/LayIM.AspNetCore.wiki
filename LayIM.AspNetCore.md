项目基于 .NET CORE 2.1 环境开发

模块划分：
LayIM.AspNetCore 核心模块，中间件实现，提供了ILayIMServer接口和ILayIMStorage接口

LayIM.AspNetCore.IM.RongCloud ILayIMServer接口的实现。

LayIM.AspNetCore.Storage.SqlServer ILayIMStorage接口的实现

如果不想用融云或者第三方组件的话，目前js端还没有做接口支持。
