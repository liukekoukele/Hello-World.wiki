##### 使用tab键自动补全时，提示：

```
 Warning: error while crawling /home/liuzhenkun: boost::filesystem::status: Permission denied: "/home/liuzhenkun/.gvfs"
```

 *解决办法：

```
sudo umount /home/useraccount/.gvfs 
rm -rf .gvfs
```
