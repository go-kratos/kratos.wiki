## Requirements
* [Golang](https://golang.org/dl/)
* [Protobuf Compiler](https://github.com/google/protobuf)
* [Go Protobuf Generator](https://github.com/gogo/protobuf)
* [Swagger Docs](https://github.com/go-swagger/go-swagger)

## Installation
**安装Go环境**
> Go Version>=1.12 and GO111MODULE=on
```shell
// MacOS
brew install go
vim ~/.bashrc
export GO111MODULE=on
export GOPATH=~/gopath

// Linux
wget https://dl.google.com/go/go1.12.4.linux-amd64.tar.gz
sudo tar -xzf go1.12.4.linux-amd64.tar.gz -C /usr/local
vim ~/.bashrc
export GO111MODULE=on
export GOROOT=/usr/local/go
export GOPATH=~/gopath
export PATH=$PATH:$GOPATH/bin
export PATH=$PATH:$GOROOT/bin

// Windows
下载：https://dl.google.com/go/go1.12.4.windows-amd64.msi
添加环境变量：
set GO111MODULE=on
set GOPATH=D:\\gopath
```

**安装 protobuf compiler**
```shell
// Mac
brew install protobuf

// Ubuntu/Debian
sudo snap install --classic protobuf

// Linux
wget https://github.com/google/protobuf/releases/download/v3.7.1/protoc-3.7.1-linux-x86_64.zip
sudo tar -xzf go1.12.4.linux-amd64.tar.gz -C ~/.protobuf
vim ~/.bashrc
export PROTOBUF=~/.protobuf
export PATH=$PATH:$PROTOBUF/bin

// Windows
下载：https://github.com/protocolbuffers/protobuf/releases/download/v3.7.1/protoc-3.7.1-win64.zip
解压文件到：C:\\protobuf
添加环境变量：
set PATH=%PATH%;C:\\protobuf\bin
```

**安装 go protobuf generator**
```shell
go get github.com/gogo/protobuf/protoc-gen-gogofast
kratos tool protoc api.proto
```

**安装 swagger docs tool**
```shell
go get github.com/go-swagger/go-swagger/tree/master/cmd/swagger
swagger serve api/api.swager.json
```