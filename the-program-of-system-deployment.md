```
1、准备干净的debian8.2操作系统；
2、安装git、tree、vim、ssh、kernel-package、libncurses5-dev、subversion软件包，其中
	git需要
	$ git config --global user.name "Your Name"
	$ git config --global user.email "email@example.com"

	ssh需要
	a、生成新的密钥
	ssh-keygen -t rsa -C "email@example.com"

	b、将密钥添加到github中
	将默认的id_rsa.pub文件中的内容拷贝到github页面的setting > ssh中
3、将git池内容拖到本地
	git clone git@github.com:matianfu/barcelona-4.3.3.git
	git clone git@github.com:matianfu/mininas_bootstrap.git
4、移动mininas_bootstrap目录到barcelona-4.3.3目录下，并重命名为winsun
5、进入winsun目录，执行.ild脚本（运行前可能需要清除make menuconfig中某个配置信息，问马老师^_^，另外svn需要找个路径先手工checkout一下，不然自动化部署会失败）
6、完成后，将barcelona-4.3.3/winsun/output目录下所有文件拷贝到U盘上
7、开始进行U盘安装系统，安装到提示安装成功的界面时，回到shell界面，运行
	autorun
8、安装完成，不要拔U盘，直接终端执行reboot重启系统
9、在安装界面直接切换到shell终端，执行tar_mmc备份安装好的系统
10、后期在烧写emmc时，只要在shell终端执行untar_tar即可
```
