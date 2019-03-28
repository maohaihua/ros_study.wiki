
https://answers.ros.org/question/191070/compile-roscore-for-arm-board/
https://blog.csdn.net/dddxxxx/article/details/82973576

https://blog.csdn.net/jacka654321/article/details/83035415

https://blog.csdn.net/Chenming_Hnu/article/details/60469410

https://blog.csdn.net/Chenming_Hnu/article/details/74737263

http://wiki.ros.org/docker/Tutorials/GUI
http://wiki.ros.org/docker/Tutorials/Docker


https://hub.docker.com/_/ros/

https://blog.csdn.net/xihuanzhi1854/article/details/81673196

https://docs.docker.com/install/linux/docker-ce/ubuntu/

docker常用命令

docker load -i  ./xxx.tar ： 将tar包导入为本地镜像

docker ps	：列出所有正在运行的容器

docker image ls		：列出所有的镜像

docker start <name>	：启动容器

docker stop <name>	：暂停容器

docker rm <name>	：删除容器

docker  run -it <name>	：启动容器


Install using the repository

Before you install Docker CE for the first time on a new host machine, you need to set up the Docker repository. Afterward, you can install and update Docker from the repository.
Set up the repository

    Update the apt package index:

    $ sudo apt-get update

    Install packages to allow apt to use a repository over HTTPS:

    $ sudo apt-get install \
        apt-transport-https \
        ca-certificates \
        curl \
        gnupg-agent \
        software-properties-common

    Add Docker’s official GPG key:

    $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

    Verify that you now have the key with the fingerprint 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88, by searching for the last 8 characters of the fingerprint.

    $ sudo apt-key fingerprint 0EBFCD88
        
    pub   rsa4096 2017-02-22 [SCEA]
          9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
    uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
    sub   rsa4096 2017-02-22 [S]

    Use the following command to set up the stable repository. To add the nightly or test repository, add the word nightly or test (or both) after the word stable in the commands below. Learn about nightly and test channels.

        Note: The lsb_release -cs sub-command below returns the name of your Ubuntu distribution, such as xenial. Sometimes, in a distribution like Linux Mint, you might need to change $(lsb_release -cs) to your parent Ubuntu distribution. For example, if you are using Linux Mint Tessa, you could use bionic. Docker does not offer any guarantees on untested and unsupported Ubuntu distributions.

        x86_64 / amd64
        armhf
        arm64
        ppc64le (IBM Power)
        s390x (IBM Z)

    $ sudo add-apt-repository \
       "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
       $(lsb_release -cs) \
       stable"



