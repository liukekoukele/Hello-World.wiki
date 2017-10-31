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
