### Protobuf gRPC & HTTP
通过kratos工具进行快速创建protobuf项目：
```shell
kratos new --proto kratos-demo
```

查看 `kratos-demo/api/api.proto` 文件：
```protobuf
service Demo {
	rpc SayHello (HelloReq) returns (.google.protobuf.Empty); // gRPC Method
	rpc SayHelloURL(HelloReq) returns (HelloResp) {           // gRPC Method
        option (google.api.http) = {
            get:"/kratos-demo/say_hello"                          // HTTP Method
        };
    };
}

message HelloReq {
	string name = 1 [(gogoproto.moretags)='form:"name" validate:"required"'];
}

message HelloResp {
    string Content = 1 [(gogoproto.jsontag) = 'content'];
}
```
该 `api.proto` 文件，对应生成的源文件为：`api.pb.go/api.bm.go/api.swagger.json`  
然后，在`internal/server/http/http.go`和`internal/server/http/server.go`会看到注册server：
```
pb.RegisterDemoBMServer()
pb.RegisterDemoServer()
```

可直接运行该项目：
```shell
cd kratos-demo
kratos run
```

打开浏览器访问：http://localhost:8000/kratos-demo/say_hello?name=kratos
```
{
  code: 0,
  message: "0",
  ttl: 1,
  data: {
    content: "hello kratos"
  }
}
```

这时候会发现，在proto里面定义的HTTP API已经生效了~