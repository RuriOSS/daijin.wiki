<p align="center">纵有疾风起，人生不言弃</p>      

--------   
# 变量：   
### 环境变量名设置：  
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
## 配置：
#### 配置文件位置：      
```shell
/data/data/com.termux/files/usr/etc/container.conf
```
#### 示例：
```shell
${CHROOT_IMG}=/data/example.img
${CHROOT_DIR}=/data/example
${SELINUX}=y
${HOSTNAME}=Moe-hacker
${OUTPUT}=y
${SLEEP}=y
```
上述配置即：      
```shell
容器镜像为/data/example.img 
容器目录为/data/example 
关闭SELinux 
主机名为Moe-hacker 
启用脚本输出 
启用停顿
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
│   └── container #老版本的脚本，多合一，输出为彩色而非全红，没有赛博朋克特效，但核心部分相同
└── README.md #github的readme文档
```
# 执行逻辑：      
&emsp;执行install.sh安装此项目到/data/data/com.termux/files/usr/share/termux-container      
&emsp;执行container时，判断是否有root权限，没有的话就调用sudo执行，(仅调用$1内容)。然后判断$1内容执行termux-container目录下的相应脚本。      
&emsp;container-update直接用git更新termux-container中的文件      
&emsp;其它子脚本调用container.conf时直接export为环境变量，根据相应变量执行。





