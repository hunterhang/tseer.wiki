# Tseer 安装很多坑，在此整理一下子简单的安装方法。
# 本文章，没有使用默认的etcd存储，使用了mysql 存储。

一，编译Tarscpp
wget http://dev.mysql.com/get/Downloads/MySQL-5.6/mysql-5.6.33-linux-glibc2.5-x86_64.tar.gz
将lib,include 库拷贝到 /usr/local/mysql 中即可。
二，修改TSeer中的build中的CMAKELIST的。tars路径 

三，安装rapidjson
git clone https://github.com/Tencent/rapidjson.git，最好直接下载压缩包。
修改CMAKELIST 中的rapidjson/include 的路径

四，安装tseer
1. 修改TseerAgent 和 TseerServer中的安装路径 ，installpath=/usr/local
2.将build中的CMAKELIST 拷贝到 ../ 层中，再执行 cmake .. ,再make 

cmake ../ -DINSTALL_PATH=/usr/local/tseer -DUSE_MYSQL=ON -DMYSQL_DIR=/usr/local/mysql
make
make install
TseerAgent TseerServer在build 目录 中

3. cd  /data/soft/TSeer/build/TseerServer/TseerServer/bin ; 
执行 ./TseerServer --config=../conf/TseerServer.conf 
在/usr/local 目录 下生成对应进程目录 

五，导入mysql 
1. 修改 /data/soft/TSeer/build/mysql/db.sql 中的 t_servicegroup_info表的 ‘key’ 字段为 ‘srvkey’; 
2. 修改 /data/soft/TSeer/build/mysql/db.sql 中的 t_server_patchs 表的   KEY `index_i_2` (`tgz`(50))，删除掉，以及前面的逗号。
3.登录mysql 终端，创建db  ；create database tseer; 
4. 在mysql终端，导入数据。 source /data/soft/TSeer/build/mysql/db.sql

六，启动TseerServer
1. mkdir -p /usr/local/Tseer/TseerServer/bin 
2. cp /data/soft/TSeer/build/cmake/installscript.tgz /usr/local/Tseer/TseerServer/bin
3. cp /data/soft/TSeer/build/TseerServer/TseerServer/bin/TseerServer /usr/local/Tseer/TseerServer/bin/
4.  cp /data/soft/TSeer/build/TseerServer/TseerServer/conf/TseerServer.conf /usr/local/Tseer/TseerServer/conf/
5. /usr/local/Tseer/TseerServer/conf/TseerServer.conf ,修改 store=mysql .  及 mysql 的配置。 注意：启动时，查看  tail -f  /usr/local/Tseer/TseerServer/app_log/Tseer/TseerServer/Tseer.TseerServer_db.log  日志，防止DB配置错误等。
6. 启动服务 ./TseerServer --config=../conf/TseerServer.conf

七，启动TseerAgent

1,mkdir -p /usr/local/Tseer/TseerAgent/bin
2. cp /data/soft/TSeer/build/TseerAgent/TseerAgent/bin/TseerAgent /usr/local/Tseer/TseerAgent/bin
3.  cp /data/soft/TSeer/build/TseerAgent/TseerAgent/conf/TseerAgent.conf /usr/local/Tseer/TseerAgent/conf/
4. ./TseerAgent --config=../conf/TseerAgent.conf 
5. 查看启动日志  tail -f /usr/local/Tseer/TseerAgent/app_log/Tseer/TseerAgent/Tseer.TseerAgent.log 
 注意：Tseer.TseerAgent_HeartBeat.log 中出现 Agent regist failed, ret:-1，貌似是正常的。
