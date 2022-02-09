# Windows内核和驱动

目标：
- 单核全占
- 任务等级
- 同任务分片
- 调用普通程序
- 异常捕捉
- 内核用户态运行
- 虚拟内存映射
- 高精度中断


基于PC的自动化的Windows实时扩展的期望是：
单任务执行的确定性
多个应用程序的协调行为
高精度时间戳
即刻反应外部事件
循环记录的测量数据有很小的偏差（抖动）
实时精确监测过程状态
不仅是“相对快的计算机”，而且是“硬”实时

Kithara实时套件是一个提供一些机制来很好解决这些问题的一个模块化的实时扩展。以下是一些基本特点：
使用系统最高的优先级（高于其他Windows应用程序）
对于重要的任务不可以被其他优先级函数打断
对外部事件的高精确度反应（例如，定时器，中断，通信接口等）
可编程高频率的周期定时器（时间等距）
基于优先级的抢占式实时多任务
硬件的并行性利用（多核CPU，实时任务分配）
实时任务执行的可扩展性，为了让实时任务最大限度的独占CPU内核
支持目前所有的Windows操作系统，32位和64位版本

## 调试环境

[官方硬件开发说明网站](https://docs.microsoft.com/en-us/windows-hardware/drivers/)

驱动安装命令`devcon`,

系统调试信息
`.sympath srv*c:\symble_win*https://msdl.microsoft.com/download/symbols`

打印DbgPrint;修改默认输出信息`ed Kd_DEFAULT_Mask 8`

启动虚拟机调试
```
bcdedit /debug on
bcdedit /dbgsettings SERIAL debugport:n baudrate:115200
windbg -b -k com:pipe,port=\\.\pipe\com_1,resets=0,reconnect -y
```

[VirtualKd](https://github.com/4d61726b/VirtualKD-Redux)

## 内核结构

分三层
- 硬件抽象层(Hardware Abstraction Layer(HAL))
- 内核层
- 执行体层

PE结构：
| 0     | PE头开始                                  | 段表开始 | 段数据开始 | 文件大小-1 |
| DOS头 | PE头["PE\0\0"--数据目录(COFF头/PE可选头)] | 段表     | 段数据                  |

设备驱动程序有三种基本类型：
- 即插即用驱动
- 内核扩展驱动
- 文件系统驱动

Job管理进程，限制和管理进程资源

利用IDT中断描述符表将中断或异常与一个处理改中断或异常的服务例程联系起来。
在此基础上的软件机制，允许驱动程序为特定的中断向量添加ISR中断服务例程。
中断控制器APIC允许设定每一个硬件中断的优先级，windows没用而是用IRQL中断请求级别。等于或小于当前级别被屏蔽
延迟过程调用DPC，硬件中断服务例程(例如定时器timer)可以把一些相对不紧急的事情方到一个DPC对象中处理，从而缩短处理器停留在高IRQL的时间
APC是线程相关例程，例如IO完成时通知可以用APC来实现

ProcMon监视软件

## windows并发和同步

### APIC中断

本地APIC接收到中断源包括：处理器管脚、本地APIC定时器、性能监视计数器中断、热传感器中断、APIC内部错误中断。
intelx86定义了256个中断向量，CPU的中断向量表也称为中断描述符表IDT。
设备驱动程序为他的设备注册一个中断服务例程ISR。
中断请求级别IRQL：PASSIVE_LEVEL代表了最低的IRQL，DISPATCH_LEVEL代表了线程调度器正在运行;3-26被分配给设备
DISPATCH_LEVEL或更高的IRQL只能访问非换页内存区。

改变IRQL是通过KeRaiseIrql和KeLowerIrql函数来完成。KeGetCurrentIrql可获得当前处理器的IRQL

- 中断对象

结构体KINTERRUPT中断对象是Windows提供的一种中断扩展机制，允许设备驱动程序将一个中断服务例程ISR与某一特定的中断向量关联起来。

InterruptListEntry域使得一组中断对象相互连接起来

- DPC延迟过程调用

DPC是介于硬件中断和线程调度之间的一个IRQL，主要用途是供设备驱动程序在相对低于IRQL状态下完成IO任务，以及提供内核本身来实现定时器、时限结束处理及电源失败恢复等任务。
DPC有两种类型：普通的(可以在任何一个线程环境中运行)和线程的(智能在一个专门的DPC线程中运行)。
每个处理器的KPRCB数据结构都包含两个DPC链表。

- 时钟中断和定时器管理

系统全局的时间由第一个处理器来维护，而其他的处理器只负责处理该处理器上的DPC以及与线程调度有关的事项。

有DPC需要处理、定时器到期以及当前线程的时限已结束，三件事情可以导致立即请求一个DISPATCH_LEVEL软件中断

- APC异步过程调用

每个APC都是在特定的线程环境中运行。APC是针对线程，每个线程都有自己特有的APC链表。
APC_LEVEL软件中断，高于普通线程，当一个线程获得控制时，它的APC过程会立刻被执行。非常适合于实现各种异步通知事件，例如IO的完成通知可以用APC来实现。
两种内核模式APC：普通的(NormalRoutine成员不为NULL的)和特殊的(和普通相反)。两种共用一个APC链表，特殊的在链表前部普通在后。

- 异常分发

内核模式异常：第一次交给内核调试器处理，调试器没处理则调用RtDispatchException函数分发到基于调用帧的异常处理器，没处理再第二次交给内核调试器，处理了返回否则系统崩溃。
用户模式异常：第一次交给调试器，没处理交给内核调试器。否则异常信息填充到用户栈中并KeUserExceptionDispatcher两次将异常分发给基于调用帧的异常处理器。第二次再让调试器处理，否则进程被终止。

### 不依赖线程调度的同步机制

SYNCH_LEVEL在单处理器系统上等于DISPATCH_LEVEL，在多处理器上等于IPI_LEVEL-2。
当一个处理器需要修改另一个处理器的KPRCB结构是必须提升IRQL至SYSNCH_LEVEL并获取KPRCB自旋锁。
KeRaiseIrqlToDpcLevel/KeRaiseIrqlToSynchLevel两个提升函数。
当一个处理器要屏蔽所有其他活动时可以将IRQL提升至HIGH_LEVEL。

队列自旋锁

- 基于线程调度的同步机制

DPerfLite观察线程之间同步关系工具

IRPMon，IRP完成情况的监视工具

## Windows系统高级话题

### 网络

Windows网络体系结构：
- 用户模式
    - 网络应用
    - 网络API的DLL，例如ws2_32.dll,wininet.dll
- 内核模式
    - 网络API驱动程序，例如afd.sys,netbios.sys
- TDI规范
    - 协议驱动程序例如tcpip.sys
- NDIS规范
    - NDIS库，ndis.sys
    - NDIS小端口驱动程序,e100bex.sys
- 网络硬件

WindowsVista及以后网络体系结构：
- 用户模式
    - Winsock
- WSK(Winsock Kernel)
- WFP(Windows过滤平台)
- NDIS 6

# Windows驱动

## 驱动程序的基本结构

- DRIVER_OBJECT, 驱动对象
    - DEVICE_OBJECT，可以指向下一个形成设备链

### NT驱动基本结构

- DriverEntry/DriverUnload驱动入口/结束函数
- IoCreateDevice/IoDeleteDevice创建/删除设备对象
- IoCreateSymbolicLink/IoDeleteSymbolicLink创建/删除符号链接

WinObj/DeviceTree查看驱动对象


### 字符串

RtlInitUnicodeString(&str, L"string!");函数初始化UNICODE_STRING字符串
RTL_CONSTANT_STRING(L""))

### 内存和链表

- ExAllocatePoolWithTag
- ExFreePool
- Lookaside
- RtlZeroMemory
- RtlFillMemory
- RtlCopyMemory
- RtlCompareMemory

使用ntoskrsl.exe导出函数表

LIST_ENTRY作为链表

- InsertHeadList/InsertTailList
- RemoveHeadList/RemoveTailList

### 文件操作

- ZwCreateFile/ZwOpenFile/ZwClose
- ZwWriteFile/ZwReadFile
- ZqSetInformationFile/ZwQueryInformationFile

### IRP派遣函数

设置回调函数PDRIVER_OBJECT->MajorFunction[Level]

IoCreateDevice的时候设置读写方式：
- BUFFER读写，由系统从内核到用户层互相复制buffer
- 直接读写：将用户Buffer区映射到内核模式地址,MDL记录这段虚拟地址。

除了ReadFile和WriteFile，DeviceIoControl也可以与驱动程序相互通信。ReadFileEx、WriteFileEx是异步操作。

### 中断IRQ、同步

KeGetCurrentIrql获得内核当前IRQL等级,KeRaiseIrql将IRQL提高

IRPTrace工具跟踪IRP事件

**StartIO**

- StartIO：串行化IO,系统通过KDEVICE_QUEUE数据结构队列来实现,DriverObject->DriverStartIo来设置
- 自定义StartIO队列

**中断**

用函数IoConnectInterrupt将中断对象和中断服务例程(ISR)联系起来，为DIRQL级别，不会被IRQL的中断打断.
KeSynchronizeExecution将IRQL提升到DIRQL

**DPC例程**

DPC例程一般和中断服务例程ISR配合使用，不紧急处理的代码放在DPC中。除了ISR都不会将它打断。

[Windows驱动之中断资源](https://blog.csdn.net/xiangbaohui/article/details/105394581)

KiInterruptDispatch/KiChainedDispatch/KiInterruptDispatchNoLock
KiDistributeTimers

通过\__sidt指令获得P2C_IDTS结构，

### 定时器

- 用I/O定时器例程,间隔1s
- DPC例程实现定时器
- 每个CPU有定时中断

**DPC定时器**

KeinitializeTimer初始化定时器对象，KeinitializerDpc初始化DPC,KeSetTimer开启定时器,KeCancelTimer取消定时器，

KeWaitForSingleObject/KeDelayExecutionThread/KeStallExecutionProcessor

KeQuerySystemTime当前系统时间，ExSystemTimeToLocalTime当前时区时间，RtlTimeToTimeFields,

### 驱动调用驱动

ZwCreateFile/ZwReadFile/ZwWrite驱动中通过函数调用其他驱动

ZwOpenSymbolicLinkObject/ZwQuerySymbolicLinkObject通过符号链接打开设备

IoGetDeviceObjectPointer/ObDereferenceObject

IoBuildSynchronousFsdRequest/IoAllocateIrp手动创建IRP，然后构造IO堆栈，调用IoCallDriver调用设备对象派遣函数

### 分层驱动

device_obect中的AttachedDevice指向被挂载的设备对象。
IoAttachDeviceToDeviceStack将设备对象挂载在另一个设备对象上,IoDetachDevice

**IO堆栈**

IO_STACK_LOCATION数据结构表示,IRP每穿越一次设备堆栈，IO_STACK_LOCATION记录本次操作的某些属性。

IoGetCurrentIrpStackLocation获得当前IO堆栈,IoCallDriver向下移动一个单位，IoSkipCurrentIrpStackLocation向上移动一个单位,IoSetCompletionRoutine设置完成回调函数

DeviceTree查看设备栈，比WinObj强大

**拆分多个IRP**

DriverB:IoCallDriver DriverA->complietion function IoCallDriver DriverA -> util complition

AddDevice是Windows即插即用(PNP)部件负责调用。根据ProductID和VendorID等信息加载驱动，AddDevice将自己创建的设备挂载在物理设备对象PDO上

功能设备对象FDO是DEVICE_OBJECT数据结构。

### 即插即用PNP

插入、拔出设备都会引发IRP_MJ_PNP的IRP

用IoRegisterDeviceInterface为设备创建设备链接

EzDriverInstaller测试加载WDM驱动

### 电源管理

PoRequestPowerIrp

### NDIS驱动

协议驱动、小端口驱动、过滤驱动

- DriverEntry中填写协议特征(回调函数列表)
- NdisRegisterProtocalDriver将自己注册位协议驱动
- 系统对每个网卡调用协议回调函数,回调中决定是否绑定一个网卡NdisProtCreateBinding/NdisOpenAdapter/
- 发生各种事件调用回调

协议安装：网络连接->属性->安装->协议。
ndisedge安装：控制面板->添加硬件->安装我手动从列表选择的硬件->网络适配器->从磁盘安装

## 工具资源

- tlist /t ：进程树
- poolmon: Pool Monitor
- gflags: Global Flags
- windbg
- Process Explorer:查看进程细节
- Process Monitor
- DebugView:日志打印信息
- Msinfo32:列出已安装的驱动程序.系统摘要->软件环境->系统驱动程序
- Kernrate:内核性能剖析工具
- PCHunter
- Interrupt Affinity Policy：
- srvinstw:驱动安装
- DriverStudio:调试测试包

windgb:
- !pcr/!prcb查看KPCR/KPRCB内容
- !idt:查看中断分配表
- !dt nt!\_KINTERRUPT <地址>：查看中断关联的中断对象内容。
- !irql:查看IRQL
- bp <DriverName>!DriverEntry下入口断点


**Reference**
- [Windows Research Kernel Source Code](https://github.com/HighSchoolSoftwareClub/Windows-Research-Kernel-WRK-)
- [Windows 驱动程序框架](https://docs.microsoft.com/zh-cn/windows-hardware/drivers/wdf/)
- [内核模式驱动程序体系结构-中断Affinity](https://docs.microsoft.com/zh-cn/windows-hardware/drivers/kernel/interrupt-affinity-and-priority)

