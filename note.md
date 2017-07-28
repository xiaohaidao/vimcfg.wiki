# boost库 笔记 
## 注意事项
* BOOST默认是static连接
* boost/python.hpp会自动变成连接动态库，可加BOOST_PYTHON_STATIC_LIB宏解决
* link为boost库link到自己工程的方式，static or shared
* runtime-link为boost库运行时的方式，static or shared

# u-boot笔记记录
## 总结
* 修改文件或目录
    * add board/samsung/smdk2440/
    修改Kconfig,指定对应的TARGET、SOC、BOARD、VENDOR
    * add include/configs/smdk2440.h
    配置CONFIG_硬件
    * modify arch/arm/Kconfig
    增加TARGET，选择CPU，arch/Kconfig可以查看CPU、SOC等变量用处
    * modify arch/arm/cpu/arm920T/
    此为CPU架构,子目录可以增加不同的SOC方案
    * arch/arm/include/asm 
    这里里面好像是SOC架构的配置头文件，还不明白用处
