##### 使用tab键自动补全时，提示：

```
 Warning: error while crawling /home/liuzhenkun: boost::filesystem::status: Permission denied: "/home/liuzhenkun/.gvfs"

解决办法：
sudo umount /home/useraccount/.gvfs 
rm -rf .gvfs
```

#####  Qt 在不同线程之间通过信号/槽来传递自定义数据类型cv::Mat的时候，提示错误：
```
QObject::connect: Cannot queue arguments of type 'QList<RootNode>'  
(Make sure 'QList<RootNode>' is registered using qRegisterMetaType().)  
```
在同一个线程中传递上述类型是没有错误的。 

解决方法
```
#include <QMetaType>  
qRegisterMetaType<cv::Mat>("cv::Mat");
//注册一下即可
```


##### ubuntu一直循环在登录界面
  问题：装NVIDIA驱动或者与其相关的库时，如果安装失败了，可能会导致NVIDIA驱动也损坏
  解决：重新安装NVIDIA驱动即可
##### Ubuntu无法挂载Windows10 硬盘的解决方法
 ```
Error mounting /dev/sda1 at /media/linuxidc/WIN7: Command-line `mount -t "ntfs" -o
1. 在终端输入如下命令，查看分区挂载情况
sudo fdisk -l 

2. 修复挂载错误的相应的分区,如提示中的/dev/sda5，输入：
sudo ntfsfix /dev/sda5
```