**模块划分**
1. **LayIM.AspNetCore.Core** 核心模块，中间件实现，提供了ILayIMServer接口和ILayIMStorage接口
2. **LayIM.AspNetCore.IM.RongCloud ILayIMServer**接口的实现。
3. **LayIM.AspNetCore.Storage.SqlServer ILayIMStorage**接口的实现

_如果不想用融云或者第三方组件的话，不过目前js端还没有做接口支持，还在开发中。。。_
