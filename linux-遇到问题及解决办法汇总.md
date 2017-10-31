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
```
