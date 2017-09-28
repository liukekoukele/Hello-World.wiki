### 搭建Qt Create环境
*  系统：Linux ubuntu 14.04 
*  QT Create版本：2.5.2 QT opensource版本：4.8.5 or 4.8.6 下载地址：[点击进去](http://download.qt.io/archive/qt/)

* 安装步骤
1. cd到下载的源代码目录下，解压：tar zxvf qt-everywhere-opensource-src-4.8.4.tar.gz
2. 进入解压后文件目录，执行配置：
  -- cd qt-everywhere-opensource-src-4.8.4/
  -- ./configure
 此时已经生成了Makefile 然后执行：make   -j4
 -- 执行:make install
3. 然后安转Qt Create 按步骤进行即可
  安装完成后，使用文本编辑器编辑生成的桌面快捷方式
  修改成如下
```
[Desktop Entry]
Exec=bash -i -c qtcreator %F
Icon=qtcreator
Type=Application
Terminal=false
Name=Qt Creator
GenericName=Integrated Development Environment
MimeType=text/x-c++src;text/x-c++hdr;text/x-xsrc;application/x-designer;application/vnd.nokia.qt.qmakeprofile;application/vnd.nokia.xml.qt.resource;
Categories=Qt;Development;IDE;
InitialPreference=9
```
自此环境已搭建完成

### 使用QT 运行ROS
1.  打开QT，使用'Open File or Project' 打开顶级目录或者你需要的包的目录下的'CMakeLists.txt',选择编译目录为对应的'build'目录，在参数行输入：“-DCMAKE_BUILD_TYPE=Debug” 执行[RunCmake]即可生成object.
2. 如果打开的ROS包下有多个，可以在左侧的'Projects'中设置运行程序，也可以再次重新设置build目录
*（按照本方法安装的Qt不能通过qtcreate去添加新文件）*
详细可参看[IDES](http://wiki.ros.org/IDEs#QtCreator)

### apt-get 安装Qt for ROS插件版

详情请参考[点击](https://github.com/ros-industrial/ros_qtc_plugin/wiki)
1. 安装
```
sudo add-apt-repository ppa:levi-armstrong/qt-libraries-trusty
sudo add-apt-repository ppa:levi-armstrong/ppa  
sudo apt-get update && sudo apt-get install qt57creator
sudo apt-get install qt57creator-plugin-ros
```
以上执行成功即可安装成功.使用windows或者左上角的search 在里面输入qt即可搜索到Qt 5.7  拖到桌面上，使用编辑器打开生成的qt57creator.desktop
文件修改为如下
```
#!/usr/bin/env xdg-open
[Desktop Entry]
Exec=bash -i -c /opt/qt57/bin/qtcreator.sh %F
Icon=QtProject-qtcreator
Type=Application
Terminal=false
Name=Qt 5.7.1 Creator
GenericName=Integrated Development Environment
MimeType=text/x-c++src;text/x-c++hdr;text/x-xsrc;application/x-designer;application/vnd.nokia.qt.qmakeprofile;application/vnd.nokia.xml.qt.resource;
Categories=Qt;Development;IDE;
InitialPreference=9
#主要时Exec行 加bash -i -c ××.sh %F
```
2. 使用Qt Create进行ROS开发（*以find_object_2d为例*）

 1> 打开Qt Create 新建一个ROS workspace(由于这个带插件的Qt不能直接使用CMakelists.txt直接加载，旧版本可以，但是不能加文件)
 New Project->import Project->import ROS Workspace->输入名字和路径即可创建成功。
创建成功后拷贝find_object_2d到src下，在QT可以动态识别 ，我们可以直接构建，运行.

3. 快速创建一个带Qt GUI的ＲＯＳ包

　ＲＯＳ提供了一个快速创建Ｑｔ　ＧＵＩ　的工具catkin_create_qt_pkg，我们只需要安装就可以像创建普通包一样去创建一个带ＧＵＩ的ＲＯＳ包
```
sudo apt-get install ros-indigo-qt-ros11
source /opt/ros/indigo/setup.bash
```

### 使用Ｑｔ Create进行ROS调试
* 使用Qt Create对ROS进行调试时，需要注意一下两点：

 1> 不能直接使用Menu bar上的Debug按钮进行调试，要使用Debugs->Start Debugging->Attach to Unstarted Applishtion->选择要调试的ROS程序->Start Watching,然后Ctrl+R运行成功

 2> 打的断点不能马上识别，要等待大概2-5秒钟的时间才能识别.



 