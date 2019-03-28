
docker命令集
命令 	说明
容器生命周期管理
run 	创建一个新容器并运行
start 	开启一个容器并使其在后台运行
stop 	停止一个容器
restart 	重启一个容器
kill 	杀掉一个容器进程
rm 	删除容器
pause 	暂停容器
unpause 	恢复暂停容器
create 	从镜像中创建一个容器
exec 	对一个容器执行shell命令
容器操作
ps 	列出容器
inspect 	获取容器或镜像的元数据
top 	查看正在运行中的容器进程信息
attach 	链接正在运行的容器
events 	从docker服务器获取事件
logs 	获取docker日志
wait 	让一个容器进入等待，使其进入阻塞状态
export 	讲一个容器的文件系统打包至tar
port 	列出一个容器的端口映射情况
container 	管理已经运行的容器的
deploy 	部署新的堆栈或更新已有堆栈的
update 	更新容器
rename 	重命名容器
volume 	卷管理
容器文件系统操作
commit 	提交一个容器的文件系统，使之生成一个新的镜像
cp 	向一个正在运行的容器复制文件，或将容器中的文件复制出来
diff 	检查一个容器文件系统更改情况
镜像仓库操作
login 	docker登入
logout 	docker登出
pull 	拉取镜像
push 	推送镜像至服务器
search 	在docker hub上查询镜像
镜像管理
images 	列出镜像
rmi 	删除镜像
tag 	修改本地某一镜像的标记，使其镜像属于某一仓库
build 	通过指定Dockerfile文件编译镜像
history 	查看镜像历史
save 	将制定镜像保存成tar文件
load 	从tar中恢复镜像
import 	从tar中创建一个新镜像
checkpoint 	设置checkpoint，类似于恢复点，可以让镜像撤销到曾经设置的某一个checkpoint上
image 	docker镜像管理
manifest 	docker镜像清单管理
trust 	docker可信镜像管理
集群管理
swarm 	docker集群管理工具
node 	docker集群节点控制
stack 	docker集群堆栈管理
其他命令
info 	查询docker信息
version 	查询docker版本
system 	docker系统管理
stats 	docker容器资源使用统计
config 	管理docker配置
network 	docker网络管理
plugin 	docker插件管理
secret 	docker敏感信息管理
service 	docker服务管理
--------------------- 
作者：PaulYoung_Blog 
来源：CSDN 
原文：https://blog.csdn.net/talkxin/article/details/83061973 
版权声明：本文为博主原创文章，转载请附上博文链接！