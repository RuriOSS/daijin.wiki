<p align="center">纵有疾风起，人生不言弃</p>      

--------   
# 变量：   
### 全局变量名设置：  
```shell    
${CHROOT_IMG}:容器镜像文件      
${CHROOT_DIR}:chroot容器绝对路径或挂载点      
${SELINUX}:[y/n], 是否关闭SELinux      
${HOSTNAME}:设置主机名      
${OUTPUT}:[y/n]是否启用输出      
${SLEEP}:[y/n]是否启用停顿      
${LOOP}:镜像文件对应的loop文件，此变量为脚本自动创建      
```
### container-configure中的特殊变量：      
```shell
${SIZE}:镜像文件大小，单位为Gb      
${URL}:rootfs下载链接   
```
# 脚本结构：      
```shell
termux-container
├── container #主脚本，安装时被复制存放在/data/data/com.termux/files/usr/bin中，调用termux-container目录中的子脚本，执行时会自动获取root权限
├── container-configure #用于配置此脚本并解压rootfs
├── container-echo #没用的输出
├── container-help #帮助信息
├── container-mount #用于挂载镜像但不运行chroot
├── container-run #用于挂载系统并运行chroot
├── container-unmount #用于解除系统挂载
├── container-update #用于更新此项目
├── install.sh #用于此项目安装
├── LICENSE #许可证
├── old #存放之前的老版本
│   └── container #老版本的脚本，多合一，输出为彩色而非全红，没有赛博朋克特效
└── README.md #github的readme文档
```
# 执行逻辑：      
&emsp;执行install.sh安装此项目到/data/data/com.termux/files/usr/share/termux-container      




