# kratos tool

`kratos tool`是基于proto生成http&grpc代码，生成缓存回源代码，生成memcache执行代码，生成swagger文档等工具集，先看下的执行效果：

```shell
kratos tool

swagger(已安装): swagger api文档 Author(goswagger.io) [2019/05/05]
protoc(已安装): 快速方便生成pb.go和bm.go的protoc封装，windows、Linux请先安装protoc工具 Author(kratos) [2019/05/04]
kratos(已安装): Kratos工具集本体 Author(kratos) [2019/04/02]

安装工具: kratos tool install demo
执行工具: kratos tool demo
安装全部工具: kratos tool install all

详细文档： https://github.com/bilibili/kratos/wiki/Kratos-Tools
```
> 小小说明：如未安装工具，第一次运行也可自动安装，不需要特别执行install

目前已经集成的工具有：
* [kratos](https://github.com/bilibili/kratos/wiki/Kratos-Tools) 为本体工具，只用于安装更新使用；
* [protoc](https://github.com/bilibili/kratos/wiki/Kratos-Tools:-kratos-protoc) 用于快速生成gRPC、HTTP、Swagger文件，该命令Windows，Linux用户需要手动安装 [protobuf compiler](https://github.com/bilibili/kratos/wiki/Kratos-Requirements) 工具。
* [swagger](https://github.com/bilibili/kratos/wiki/Kratos-Tools:-kratos-swagger) 用于显示自动生成的HTTP API接口文档，通过 `kratos tool swagger serve api/api.swagger.json` 可以查看文档。