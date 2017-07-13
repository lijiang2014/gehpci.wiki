Welcome to the gehpci wiki!

# Install and Quick run

## Install Go
[ref](https://github.com/astaxie/build-web-application-with-golang/blob/master/zh/01.1.md)
[国内镜像](https://www.golangtc.com/download)
> DO NOT USE  ```sudo apt-get install golang``` , AS IT'S TOO OLD VERSION 


mkdir -p ~/go/src
export GOPATH=$HOME/go
## Install pkgs

目前比较复杂，未来正式发布后可以直接通过 go get 直接部署安装并解决依赖
 
```
mkdir /usr/local/go
 export GOPATH=/usr/local/go
go get github.com/astaxie/beego
go get  github.com/gorilla/websocket
go get  gopkg.in/ldap.v2
```

## Download 
cd $GOPATH/src
git clone https://github.com/lijiang2014/gehpci.git
mkdir swagger
cp swagger.json swagger/.
## Run
 bee run -gendoc=true -downdoc=true

## API TEST PAGE

http://localhost:9090/swagger/