 * [Tseer安装教程说明(Mysql版本)](#tseer安装教程说明mysql版本)
 * [通俗的介绍Tseer](#通俗的介绍tseer)
 * [使用Tseer的背景](#使用tseer的背景)
 * [安装教程](#安装教程)
	* [环境依赖](#环境依赖)
	* [编译Tarscpp](#编译tarscpp)
	* [安装rapidjson](#安装rapidjson)
	* [安装tseer](#安装tseer)
	* [导入mysql](#导入mysql)
	* [启动TseerServer](#启动tseerserver)
	* [调试 TseerAgent](#调试-tseeragent)
	* [安装java jdk](#安装java-jdk)
	* [安装resin，类似于apache程序](#安装resin类似于apache程序)
	* [安装 admin后端的java程序(resin与TSeerServer部署在同一台机器)](#安装-admin后端的java程序resin与tseerserver部署在同一台机器)
	* [安装TseerAgent](#安装tseeragent)
 * [二次改造的说明](#二次改造的说明)
	* [getRouterNode 获取调用 的IP，Port](#getrouternode-获取调用-的ipport)
	* [reportStat 上报接口调用状态](#reportstat-上报接口调用状态)
 * [管理端效果展示](#管理端效果展示)
 * [性能测试](#性能测试)
 * [在PHP团队的应用](#在php团队的应用)
 * [源码解析](#源码解析)
	* [C   SDK API 功能解析](#c-sdk-api-功能解析)
	* [TseerAgent 功能解析](#tseeragent-功能解析)
 * [（HSB）内部体验](#hsb内部体验)

### Tseer安装教程说明(Mysql版本)
* **Tseer 安装教程（Mysql版）**（官方的教程是采用ETCD存储的，通过python+ shell来实现一键安装，只支持ETCD存储）
* 本WIKI 是以mysql存储的tseer安装教程，且是单步安装，易于理解，维护及二次开发.如果本wiki中某个参数配置不对，可直接查看本项目的源码，本项目的源码是编译通过的。所有的源码库都编译安装在/usr/local目录下面
* 文末，对SDK API 和 Agent的功能做了简要描述

### 通俗的介绍Tseer
> 腾讯开源的负载均衡组件，在内部叫L5。有以下特点：
1. 支持多程负载均衡策略（随机，轮休，Hash,权重）
1. 支持按Set,IDC,ALL 来获取IP
1. 每台机器上部署TseerAgent，负载从TseerServer拉取IP列表，并缓存在本地。当在A服务调用B服务前，需要先调用TseerAgent获取一个IP，Port。完成服务调用后，A服务需要向TseerAgent上报调用状态（时延，IP，PORT，是否超时等）
1. 有C++/Java SDK，使用时，不需要关心细节；PHP语言使用时，可参考C++ SDK的实现原理，封装一个PHP SDK.
1. WEB管理端，负责添加，修改，删除IP,PORT。 缩扩容时，会使用到。
1. 官方开源地址 https://github.com/Tencent/TSeer

### 使用Tseer的背景
* C++/PHP 的微服务组件,实现服务发现、熔断、负载均衡的作用。
* PHP团队的痛点. PHP服务的调用链路通常是:A服务->Nginx(4层代理)->B服务，改造后，可实现点对点通讯（A服务->B服务）。

### 安装教程
####  环境依赖
> 以下依赖中，gcc/g++,bison,flex,cmake 都可以通过yum 安装，本文中不再详细描述

* linux内核版本:	2.6.18及以上版本（操作系统依赖）  
* gcc/g++版本:	4.8.1及以上版本 (支持c++11)、glibc-devel（c++语言框架依赖,源码编译依赖）  
* bison工具版本:	2.5及以上版本（c++语言框架依赖,源码编译依赖）  
* flex工具版本:	2.5及以上版本（c++语言框架依赖,源码编译依赖）  
* cmake版本：	2.8.8及以上版本（c++语言框架依赖,源码编译依赖）  
* resin版本：	4.0.49及以上版本（web管理系统依赖,源码编译依赖）  
* Java JDK版本：	web管理系统（最低1.8）  
* Maven版本：	2.2.1及以上版本（web管理系统、java语言框架依赖）  
* rapidjson版本:	1.0.2版本（c++语言框架依赖,源码编译依赖）  


#### 编译Tarscpp
* wget http://dev.mysql.com/get/Downloads/MySQL-5.6/mysql-5.6.33-linux-glibc2.5-x86_64.tar.gz
将lib,include 库拷贝到 /usr/local/mysql 中即可。
* 安装tarscpp(因为内部通讯协议全部是tars，包括Agent，Server的框架也是使用了tars)
```
git clone https://github.com/TarsCloud/TarsCpp.git --recursive
cd TarsCpp
cmake .
make
make install //执行以后，include 和 lib 在/usr/local/tars 目录
```
#### 安装rapidjson
* git clone https://github.com/Tencent/rapidjson.git，最好直接下载压缩包。
* 拷贝include ,lib 至 /usr/local/rapidjson目录 
* 修改TseerAgent,TseerServer目录下的CMakeList.txt 中的 ```set(RAPID_JSON_DIR "/usr/local/rapidjson/include")```[下文可能会重复描述]

#### 安装tseer
> 说明 安装前，修改TseerAgent，支持Http协议，来获取IP，port和数据上报，见项目中的代码已经修改，修改的详细见文末的说明。
1. 修改TseerAgent 和 TseerServer中的安装路径 ，```installpath=/usr/local```
1. 修改TSeer中的build中的CMakeList.txt的```set(TARS_DIR "${ROOT_DIR}/thirdparty/tars")```的路径，指向/usr/local/tars。
1. 修改TseerAgent中的CMakeList.txt,添加rapidjson的路径。（可参考CMakeList.txt中的写法，或者直接看本项目中的CMakeList.txt，本项目已经修改过了）
1. 将build中的 CMakeLists.txt 拷贝到 ../ 层中，再执行 cmake .. ,再make 
```
cmake ../ -DINSTALL_PATH=/usr/local/tseer -DUSE_MYSQL=ON -DMYSQL_DIR=/usr/local/mysql 
make   
make install, 执行后，在build目录中，生成了 TseerAgent，TseerServer目录
```

#### 导入mysql 
1. 登录mysql 终端，创建db  ```create database tseer; ```
1. 在mysql终端，导入数据。 source /data/soft/TSeer/build/mysql/db.sql
1. 修改 /data/soft/TSeer/build/mysql/db.sql 中的 t_servicegroup_info表的 ‘key’ 字段为 ‘srvkey’; 
1. 修改 /data/soft/TSeer/build/mysql/db.sql 中的 t_server_patchs 表的   KEY `index_i_2` (`tgz`(50))，删除掉，以及前面的逗号。
1. ```alter table t_node_info modify column cpu_hz varchar(20) default "";```
1. ```alter table t_node_info modify column cpu_num varchar(20) default "4";```          
1. ```alter table t_node_info modify column memory_size varchar(20) default "4"; ``` 


#### 启动TseerServer
1. ```mkdir -p /usr/local/Tseer/TseerServer/bin ```
1. ```cp /data/soft/TSeer/build/cmake/installscript.tgz /usr/local/Tseer/TseerServer/bin```
1. ```cp /data/soft/TSeer/build/TseerServer/TseerServer/bin/TseerServer /usr/local/Tseer/TseerServer/bin/```
1. ```cp /data/soft/TSeer/build/TseerServer/TseerServer/conf/TseerServer.conf /usr/local/Tseer/TseerServer/conf/```
1. ```/usr/local/Tseer/TseerServer/conf/TseerServer.conf``` ,修改 store=mysql .  及 mysql 的配置。 注意：启动时，查看  tail -f  /usr/local/Tseer/TseerServer/app_log/Tseer/TseerServer/Tseer.TseerServer_db.log  日志，防止DB配置错误等。
1. vim /usr/local/Tseer/TseerServer/conf/TseerServer.conf,localip=${本机的IP}
1. 启动服务 ```./TseerServer --config=../conf/TseerServer.conf```

#### 调试 TseerAgent
1. ```mkdir -p /usr/local/Tseer/TseerAgent/bin```
1. ```cp /data/soft/TSeer/build/TseerAgent/TseerAgent/bin/TseerAgent /usr/local/Tseer/TseerAgent/bin```
1. ```cp /data/soft/TSeer/build/TseerAgent/TseerAgent/conf/TseerAgent.conf /usr/local/Tseer/TseerAgent/conf/```
1. ```vim /usr/local/Tseer/TseerAgent/conf/TseerAgent.conf```，修改 localip=${TseerServer机器的IP}
1. ```./TseerAgent --config=../conf/TseerAgent.conf ```
1. 查看启动日志  tail -f /usr/local/Tseer/TseerAgent/app_log/Tseer/TseerAgent/Tseer.TseerAgent.log 
1. 打包TseerAgent 和 TseerAgent.conf 为tgz文件，下载到桌面备用。接后续【安装 TseerAgent】章节
* 注意：Tseer.TseerAgent_HeartBeat.log 中出现 Agent regist failed, ret:-1，表示数据库字段有问题，需要修改，暂时忽略，下文中有修改mysql字段的地方，修改后即可

#### 安装java jdk
* linux版本，解压后，重命名为jdk,并拷贝到/usr/local/jdk目录 
十，安装maven
1. ```wget http://apache.fayea.com/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz```
1. ```tar vxf apache-maven-3.2.3-bin.tar.gz```
1. ```mv apache-maven-3.3.9 /usr/local/maven  ```
1. 参考：https://www.jianshu.com/p/d3ea950f4191
 
* vim /etc/profile ,添加几面几行
```
#java
export JAVA_HOME=/usr/local/jdk
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib:$CLASSPATH
export JAVA_PATH=${JAVA_HOME}/bin:${JRE_HOME}/bin
export PATH=$PATH:${JAVA_PATH}
#maven
export MAVEN_HOME=/usr/local/maven
export PATH=$PATH:$MAVEN_HOME/bin
```

* 保存后，执行 source /etc/profile

#### 安装resin，类似于apache程序
1. tar -xvf resin-4.0.49.tar.gz.  
2. mv resin-4.0.49 resin
3. mv resin /usr/local     
4. vi /usr/local/resin/conf/resin.xml
* 在这句注释下面`webapps can be overridden/extended in the resin.xml
`替换添加`
`<web-app id="/" root-directory="webapps/seer-1.0.0-SNAPSHOT"/>`

#### 安装 admin后端的java程序(resin与TSeerServer部署在同一台机器)
1. 进入 /data/soft/TSeer/web
1. 修改 web/src/main/resources/system.properties 文件，seer.api.url=http://${TseerServer机器的IP}:9904/v1/interface， seer.agent.onekey.install.url=http://${TseerServer机器的IP}:9904/installscript
1. 修改 web/src/main/resources/seer.conf,locator = Tseer.TseerServer.QueryObj@tcp -h ${TseerServer机器的IP} -p 9903 -t 50000
1. 修改 web/src/main/resources/system.properties,seer.agent.onekey.install.url=http://${TseerServer的机器IP}:9904/installscript
1. 执行mvn install，成功后，在target目录 生成了 seer-1.0.0-SNAPSHOT.war* 的发布包。
1. cp web/target/seer-1.0.0-SNAPSHOT.war /usr/local/resin/webapps/
1. 启动resin
* 注意：公司网络不稳定，多执行几次，直到安装成功; 127.0.0.1 是指TseerServer的服务对应的IP，自行根据实际情况修改。修改后，需要重新mvn install
1. 在浏览器打开 http://${WebAdminIP}：8080 ，成功访问，无报错，则表示WebAdmin安装成功。

#### 安装TseerAgent
> 按理来讲，应该放到Admin Web搭建好以后，再写这一章节，自行理解这一点
1. 调试完成TseerAgent以后，打包TseerAgent目录（包含bin文件和配置文件），以tgz结尾。后续将该将压缩包，通过web界面上传到包管理系统中
2. 上传TseerAgent包到发布包管理；
3. 在新机器上安装时，在新机器上输入 wget -q http://10.0.30.31:9904/router_agent?os=CentOs-6.2-64 -O TseerAger.v0.0.2.tgz，下载刚才打包的文件。注意：os 要与上传包文件的名称一致。
4. 下载tgz包以后，解压到/usr/local/Tseer/目录下，修改TseerAgent.conf配置文件中的 localip=${TseerServer的机器IP}
5. 启动 TseerAgent .
6. 观察日志看是否有报错，日志目录在启动时，可见其路径。也可以通过下文提到的 socket_client.php来验证接口是否可用。

### 二次改造的说明
* Agent 支持Http协议，接口详细见 TSeerAgent/test 目录下的PHP测试文件(https://github.com/hunterhang/tseer/blob/master/TSeer/TseerAgent/test/socket_client.php )
* 新增了2个文件（RouterHttpImp.cpp，RouterHttpImp.h），修改了 TseerAgentServer.cpp 文件，TSeerAgent/CMakeList.txt中新增rapidjson的路径引用。  
* Http接口，只是将之前的tars协议转换成json协议。  
> Agent新增的Http接口
#### getRouterNode 获取调用 的IP，Port
* url: /getRouterNode
* body:
```
{
	"obj":"",
	"identifier":"",
	"lbType":"lbType",
	"getType":"getType"
}
```
* 协议说明：
```
//向Agent查询服务节点的数据结构
struct AgentRouterRequest
{
	1 optional LB_GET_TYPE getType;		//获取方式，必填
	2 optional LB_TYPE lbType;		//负载均衡方式，按照需要填写
	3 optional string obj;			//请求服务路由名称，必填
	4 optional string setname;		//set信息，当按照SET方式获取时必填
	6 optional string apiVer;		//API的版本号的版本号，选填
	7 optional long hashKey;		//hash key，选择哈希负载均衡时必填
	8 optional string identifier;	        //进程号，用于区分客户端,必填
};
//上面的结构体为请求参数说明，下面为返回结构体的说明
//服务节点信息
struct RouterNodeInfo
{
	1 optional string ip;		    //服务ip地址
	2 optional int  	port;		//端口
	3 optional bool   isTcp;		//是否使用TCP，否则为UDP
	4 optional int    weight;	    //静态权重
	5 optional string setname;    //set信息，只当节点开启了set才有
};

//从Agent获取服务节点的数据结构
struct AgentRouterResponse
{
	1 optional LB_GET_TYPE getType;	//获取方式（已废弃）
	2 optional string obj;	//服务路由名称
	3 optional string setname;		//set信息
	4 optional vector<RouterNodeInfo> resultList; //服务节点信息
};
```
#### reportStat 上报接口调用状态
* url: /reportStat
* body:
```
{
        "localIp"=>"127.0.0.1",
        "timeCost"=>30,
        "ret"=>0,
        "moduleName"=>"HSB.YouPin.User.Auth",
        "ip"=>"127.0.0.1",
        "port"=>10086,
        "obj"=>"HSB.YouPin.User.User",
        "isTcp"=>true,
        "lbType"=>"GET_IDC",
        "getType"=>"LB_TYPE_ALL",
        "identifier"=>"php"
}
```
* 协议说明：
```
//该接口没有响应包，可根据agent日志判断是否上报成功
//上报调用状态的数据结构
struct NodeStat {
	1 optional string     localIp;   //本机ip
	2 optional int      timeCost;   //调用耗时
	3 optional int      ret;    //调用返回错误码
	4 optional string     moduleName;      //主调模块名称
	5 optional string     ip;        //被调服务ip
	6 optional int      port;    //被调服务port
	7 optional string     obj;    //被调服务路由名称
	8 optional bool      isTcp;    //是否使用TCP，false为UDP
	9 optional string     setname;   //set信息
	10 optional string     apiVer;       //API的版本号的版本号，选填
	11 optional LB_TYPE     lbType;    //负载均衡方式
	12 optional LB_GET_TYPE    getType;   //获取方式
	13 optional string     identifier;      //进程号，用于区分客户端
};
```
### 管理端效果展示

![](img/1.png)
![](img/2.png)
![](img/3.png)
![](img/4.png)
![](img/5.png)

### 性能测试
* 单进程，执行10000次（TCP + Http）,每次调用Agent两个接口（/getRouterNode,/reportStat）
1. TCP + Http 测试(https://github.com/hunterhang/tseer/blob/master/TSeer/TseerAgent/test/socket_client.php)
```1000
[root@HSB-NDEV-001 bin]# php -f socket_client.php 
2000
3000
4000
5000
6000
7000
8000
9000
平时时间：0.0001999799520048 ms,总时长：1999.9995 ms
```
* 单进程，执行10000次（UDP + Http）,每次调用Agent两个接口（/getRouterNode,/reportStat）

1. UDP + Http 测试
```0.67849300 15716277660
[root@HSB-NDEV-001 bin]# php -f udp_socket_client.php 
1000
2000
3000
4000
5000
6000
7000
8000
9000
平时时间：0.0001999799770023 ms,总时长：1999.99975 ms
```
* 多进程（4核，20个进程，每个进程执行10000次），执行200000次（TCP + Http）,每次调用Agent两个接口（/getRouterNode,/reportStat）
> * AgentCPU 使用率达到 350% ,相当于每秒处理了 28571次/s,单机能支持28571/2 次远程调用，该测试方法误差较大，因为测试工具开启了20个进程，在现网的框架中，一般不会开启这么多的进程，但与PHP的SWOOLE框架的场景类似（非协程模式）。 
> * 由于使用的是Http协议，解包性能较低，如果要进一步提高Agent的处理性能，可以考虑使用轻量级PB协议;C++的SDK使用的是Tars 协议,与PB类似,所以C++团队,使用SDK的性能会更高,根据经验约7万+/秒,在此不做验证.(仅PHP团队,需要考虑这一点,因为PHP使用Tars协议比较复杂,也不便于做链接池)


```
[root@HSB-NDEV-001 bin] php -f test.php
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
# 1571794596,平时时间：0.0013998600889911 ms,总时长：14000.00075 ms
```
* tcp & udp 协议比较
![tcp&udp区别](img/6.png)
* 结论：以上测试是，通过链接池的方式，agent与进程在同一台机器上。使用UDP，TCP在同一台机器上，时延一样，因为ack机制是异步的；以上测试，CPU负载都非常低。因此，agent采用了tcp协议。

### 在PHP团队的应用
![](img/7.png)
* 说明
> PHP 实现一个TseerApi的类，做以下几件事情：
1. 提供两个方法：1)GetRouterNode() ;  2)ReportStat();
1. 与TarsAgent通讯的链接池（参考项目中提到的socket_client.php）
1. 由于C++的API中，有负责维护缓存文件；可以考虑，对TseerAgent做二次改造，也维护一个缓存文件，在TseerAgent挂掉时，PHP进程可以读取缓存文件
1. 注意链接池中的黏包问题，如果此处不好处理，可以考虑将Http协议换成Json协议或者PB协议，此时需要对Agent做二次改造
1. Admin管理端，目前没有权限管理，需要优化
### 源码解析
#### C++ SDK API 功能解析
* 代码分为三层，RouterManager->Router->LoadBalance(工厂模式，lb_all,lb_loop,lb_random,lb_static_weight,lb_consistenthash等)
* RouterManager 管理多个Router对象，结构为：map<obj,new Router>，Router对象与obj = "BussOne.priceft.price_query.price_query|IDC|0" ,每个Router对象对应一种负载均衡策略。
* RouterManager对应了远程模式和缓存模式，当Agent不可用时，使用文件缓存模式。
* SDK API 默认为Agent模式(非Agent模式是从TseerServer端拉取IP列表，并缓存，不支持负载均衡策略)。
* 当获取单个IP列表时，每次都从Agent获取；当获取所有的IP列表（LB_TYPE_ALL）时，首次从Agent获取，并更新缓存，缓存过期时间为5秒，有效期内，从内存中获取。
* 状态上报时，只有非Agent模式和LB_GET_ALL模式，会在SDK API中记录；其它类型，都是直接发到Agent。
* 如果判断Agent不可用？当调用Agent接口连续3次失败时，此时，更新obj->对应的Router中的有效期，延长缓存时间为 +30s。
* Agent可用的状态下，负载均衡的策略，都是在Agent中做的，包括剔除节点，单机共享负载均衡；不可用时，在对应的负载均衡类中实现。
* 为什么SDK APi 要每次与Agent通讯？如果SDK缓存了IP列表，则负载均衡策略在SDK上做的，那么，一台机器上的多个进程，其负载均衡策略是独立的，同一个进程踢掉的机器，需要在其它节点重新剔除，失败率会明显升高。（个人理解）

#### TseerAgent 功能解析
* 监控3个端口，Http(改造后新增的)/Tars ，负责提供2接口给SDK调用；一个接口给TseerServer调用，负责Agent的管理（配置变更，升级，卸载）。
* 上报数据统计的结构体，每个Obj对应一个ApiRouter <std::string, ApiRouter* > ; 每个ApiRouter 对应一个LoadBalance(工厂类)的对应，负责具体的统计 和负载均衡的工作。
* 为什么某个机器的调用失败，Agent不通知其它机器？ A机器调用C失败，并不代表B机器调用C失败，因些，不需要相互通知（个人理解）。

#### 封装PHP扩展
> 如果会写PHP扩展,直接封装C++ 的SDK会比较方便,也不需要对Agent做二次改造. 可能是AgentSdk的逻辑比较复杂引起的,没有深入研究.
> 本人封装了扩展,不太完善.做了初步的压力测试,性能比直接封装PHP的链接池的性能要低一倍.
> 下面把代码提供出来,比较粗略. 仅供参考(时间原因,写得比较粗糙,没有深入研究,PHP扩展语法比较复杂).
* get_router($arr) 获取IP,Port. 返回array
```
PHP_FUNCTION(get_router)
{
        zval *array, *entry;
        zend_string *string_key;
        zend_string *new_key;
        zend_ulong num_key;
        zend_long change_to_upper=0;

        if (zend_parse_parameters(ZEND_NUM_ARGS(), "a|l", &array, &change_to_upper) == FAILURE) {
                return;
        }

        array_init_size(return_value, zend_hash_num_elements(Z_ARRVAL_P(array)));

        Tseerapi::RouterRequest req;
        req.lbGetType = Tseerapi::LB_GET_ALL;
        ZEND_HASH_FOREACH_KEY_VAL(Z_ARRVAL_P(array), num_key, string_key, entry) {
                if(Z_TYPE_P(entry) == IS_STRING)
                {
                        zend_string *val = zval_get_string(entry);
                        if(std::string(string_key->val) == "obj")
                        {
                                req.obj = val->val;
                        }
                        if(std::string(string_key->val) == "set_info")
                        {
                                req.setInfo = val->val;
                        }
                        zend_string_release(val);
                }else if(Z_TYPE_P(entry) == IS_LONG)
                {
                        if(std::string(string_key->val) == "lb_get_type")
                        {
                                zend_long val = zval_get_long(entry);
                                req.lbGetType = (Tseerapi::LB_GET_TYPE)(val);
                        }

                }

        } ZEND_HASH_FOREACH_END();
        if(req.obj.empty())
        {
                php_error(E_WARNING, "array->obj is empty!\n");
                return ;
        }

        std::string err;
        int ret = ApiGetRoute(req,err);
        array_init(return_value);
        add_assoc_long(return_value,"ret",ret);
        add_assoc_string(return_value,"err_msg",(char *)err.c_str());
        add_assoc_string(return_value,"ip",(char *)req.ip.c_str());
        add_assoc_long(return_value,"port",req.port);
        return ;
```
* report_state($arr) 获取上报结果,返回array
```
PHP_FUNCTION(report_state)
{
        zval *array, *entry;
        zend_string *string_key;
        zend_string *new_key;
        zend_ulong num_key;
        zend_long change_to_upper=0;
        zend_long ret;
        zend_long timecost;

        if (zend_parse_parameters(ZEND_NUM_ARGS(), "a|l", &array, &change_to_upper) == FAILURE) {
                return;
        }

        array_init_size(return_value, zend_hash_num_elements(Z_ARRVAL_P(array)));

        Tseerapi::RouterRequest req;
        req.lbGetType = Tseerapi::LB_GET_ALL;
        ZEND_HASH_FOREACH_KEY_VAL(Z_ARRVAL_P(array), num_key, string_key, entry) {
                if(Z_TYPE_P(entry) == IS_STRING)
                {
                        zend_string *val = zval_get_string(entry);
                        if(std::string(string_key->val) == "obj")
                        {
                                req.obj = val->val;
                        }
                        if(std::string(string_key->val) == "set_info")
                        {
                                req.setInfo = val->val;
                        }
                        zend_string_release(val);
                }else if(Z_TYPE_P(entry) == IS_LONG)
                {
                        if(std::string(string_key->val) == "lb_get_type")
                        {
                                zend_long val = zval_get_long(entry);
                                req.lbGetType = (Tseerapi::LB_GET_TYPE)(val);
                        }
                        if(std::string(string_key->val) == "ret")
                        {
                                ret = zval_get_long(entry);

                        }
                        if(std::string(string_key->val) == "timecost")
                        {
                                timecost = zval_get_long(entry);
                        }

                }

        } ZEND_HASH_FOREACH_END();
        if(req.obj.empty())
        {
                php_error(E_WARNING, "array->obj is empty!\n");
                return ;
        }

        std::string err;
        int ret1 = ApiRouteResultUpdate(req,ret,timecost,err);
        array_init(return_value);
        add_assoc_long(return_value,"ret1",ret);
        add_assoc_string(return_value,"err_msg",(char *)err.c_str());
        return ;
}
```
* PHP 调用
```
$res = get_router(array("obj"=>"BussOne.priceft.price_query.price_query","lb_get_type"=>2));
{
  ["ret"]=>
  int(0)
  ["err_msg"]=>
  string(0) ""
  ["ip"]=>
  string(10) "10.8.10.24"
  ["port"]=>
  int(6555)
}
$ret = get_router(array("obj"=>"BussOne.priceft.price_query.price_query","lb_get_type"=>2,"ret"=>0,"timecost"=>200));
{  
  ["ret"]=>
  int(0)
  ["err_msg"]=>
  string(0) ""
}
```
* 其它编译参数,备注
```
./ext_skel --extname=tseer --proto=./tseer_functions.def 
./configure --with-php-config=/usr/local/php5.6/bin/php-config  CC="g++" CPPFLAGS="-I/data/soft/TSeer/api/cplus/Tseerapi/lib/" LIBS="-l/data/soft/TSeer/api/cplus/Tseerapi/lib/libtseerapi.a" 
```

### （HSB）内部体验
1. Web管理端： http://10.0.30.31:8080
1. 编译机器：http://10.0.30.31/home/zhanghong/TSeer/
1. 部署目录：/usr/local/Tseer








 
