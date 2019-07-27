### 设置了共享文件夹，在虚拟机中无法访问

1、勾选了：自动挂载、固定分配

2、也安装了增强功能安装

3、进入`/media/`目录下，打开共享目录时，报错
```
"The Folder Contents could not be displayed you do not have the permissions necessary to view the contents of "share"
```

### 解决办法
把当前用户添加到 vboxsf 用户组下(通过ls -l 查看 `/media/`，发现新创建的共享目录文件的用户组为vboxsf)
```
sudo adduser <you-user-name> vboxsf
```

重启后解决
