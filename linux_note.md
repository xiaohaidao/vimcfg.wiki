## 一些命令记录

nohub command > 2> &  // 后台运行，退出用户也不退出程序
debootstrap --arch=$(arch) --variant=$(type) $(version) path // 文件系统生成工具
sudo chroot // 切换文件系统命令
mkfs.*  // 格式化成*类型文件

ldd  // 查看文件所需动态库
readelf  // 反汇编,查看依赖


