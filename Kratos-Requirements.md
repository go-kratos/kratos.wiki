## Requirements
* [Go (Version>=1.12 and GO111MODULE=on)](https://golang.org/dl/)
* [Protobuf](https://github.com/google/protobuf)
* [Go Protobuf](https://github.com/gogo/protobuf)
* [Swagger Docs](https://github.com/go-swagger/go-swagger)

## Installation
**安装Go环境**
```shell
// MacOS
brew install go

// Ubuntu/Debian
sudo snap install --classic go

// Linux
wget https://dl.google.com/go/go1.12.4.linux-amd64.tar.gz
sudo tar -xzf go1.12.4.linux-amd64.tar.gz -C /usr/local
// 在文件最下面添加
vim ~/.bashrc
export GO111MODULE=on
export GOROOT=/usr/local/go
export GOPATH=/data/go
export PATH=$PATH:$GOPATH/bin
export PATH=$PATH:$GOROOT/bin

// Windows
下载：https://dl.google.com/go/go1.12.4.windows-amd64.msi
环境配置：GOPATH和PATH
```