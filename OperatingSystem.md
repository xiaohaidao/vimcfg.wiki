# 操作系统

## 第零章

### 系统抽象

#### 执行环境 Execution Environment

主要负责给其上执行的软件提供相应的功能和资源，并可在计算机系统中形成多层次的执行环境。

- 计算机硬件
- 函数库->计算机硬件
- 函数库->操作系统->计算机硬件
- 函数库->Jave虚拟机->操作系统->计算机硬件
- 函数库->Jave虚拟机->操作系统->Hypervisor/VMM->计算机硬件

CPU在执行过程中，可以在不同层次的执行环境之间切换，这称为**执行环境切换**。主要通过特定的API/ABI来完成

执行环境是一个概念，一种机制，用来完成应用程序在运行时的数据与资源管理、应用程序的生存期等方面的处理，它定义了应用程序有权访问的其他数据或资源，并决定了应用程序的行为限制范围。

#### 执行流(正常、异常、中断、陷入Trap)

#### 进程

#### 地址空间

#### 文件

## 第一章

- 设计和实现建立在裸机上的执行环境

### 应用程序环境与平台支持

RISC-V指令集扩展
- RV32/64I：基本整数指令集
- M扩展：提供整数乘除法相关指令
- A扩展：提供原子指令和一些相关的内存同步机制
- F/D扩展：提供单/双精度浮点数运算支持
- C扩展：提供压缩指令扩展
- G扩展：是基本整数指令集I再加上标准指令集扩展MAFD的总称，riscv64gc也等同于risc64imafdc

### 移除标准库依赖

增加
```toml
# ${Project}/.cargo/config
[build]
target = "riscv64gc-unknown-none-elf"
```

`cargo build`的时候不必加上`--target`

在`main.rs`开头加上`#![no_std]`取消标准库,`println`和`panic!`宏都是标准库提供

`lang_items.rs`保存这些语义项，在里面提供panic处理函数的实现并通过标记通知编译器采用我们的实现
```rust
// ${Project}/src/lang_items.rs
use core::panic::PanicInfo;

#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    loop {}
}

// ${Project}/src/main.rs
mod lang_items;
```

在`main.rs`开头加上`#![no_main]`告诉编译器没有一般意义上的main函数

`file`/`rust-readobj -h`/`rust-objdump -S`查看生成二进制信息

### 构建用户态执行环境

Rust编译器要找的入口函数是`_start()`,在`main.rs`中添加如下内容
```rust
// ${Project}/src/main.rs
#[no_mangle]
extern "C" fn _start() {
    loop{};
}
```

用`qemu-riscv64 target/riscv64gc-unknown-none-elf/debug/os`执行这个程序，可以看到执行死循环。

增加程序退出机制，保证程序优雅的退出：
```rust
// os/src/main.rs
#![feature(llvm_asm)]

const SYSCALL_EXIT: usize = 93;

fn syscall(id: usize, args: [usize; 3]) -> isize {
    let mut ret: isize;
    unsafe {
        llvm_asm!("ecall"
            : "={x10}" (ret)
            : "{x10}" (args[0]), "{x11}" (args[1]), "{x12}" (args[2]), "{x17}" (id)
            : "memory"
            : "volatile"
        );
    }
    ret
}

pub fn sys_exit(xstate: i32) -> isize {
    syscall(SYSCALL_EXIT, [xstate as usize, 0, 0])
}

#[no_mangle]
extern "C" fn _start() {
    sys_exit(9);
}
```

实现输出字符串的相关函数
```rust
const SYSCALL_WRITE: usize = 64;

pub fn sys_write(fd: usize, buffer: &[u8]) -> isize {
  syscall(SYSCALL_WRITE, [fd, buffer.as_ptr() as usize, buffer.len()])
}

struct Stdout;

impl Write for Stdout {
    fn write_str(&mut self, s: &str) -> fmt::Result {
        sys_write(1, s.as_bytes());
        Ok(())
    }
}

pub fn print(args: fmt::Arguments) {
    Stdout.write_fmt(args).unwrap();
}

#[macro_export]
macro_rules! print {
    ($fmt: literal $(, $($arg: tt)+)?) => {
        $crate::console::print(format_args!($fmt $(, $($arg)+)?));
    }
}

#[macro_export]
macro_rules! println {
    ($fmt: literal $(, $($arg: tt)+)?) => {
        print(format_args!(concat!($fmt, "\n") $(, $($arg)+)?));
    }
}
```

### 构建裸机运行时执行环境

实现关机功能
```rust
// bootloader/rustsbi-qemu.bin 直接添加的SBI规范实现的二进制代码，给操作系统提供基本支持服务

// os/src/sbi.rs
fn sbi_call(which: usize, arg0: usize, arg1: usize, arg2: usize) -> usize {
    let mut ret;
    unsafe {
        llvm_asm!("ecall"
            : "={x10}" (ret)
            : "{x10}" (arg0), "{x11}" (arg1), "{x12}" (arg2), "{x17}" (which)
...

// os/src/main.rs
const SBI_SHUTDOWN: usize = 8;

pub fn shutdown() -> ! {
    sbi_call(SBI_SHUTDOWN, 0, 0, 0);
    panic!("It should shutdown!");
}

#[no_mangle]
extern "C" fn _start() {
    shutdown();
}
```

设置正确的程序内存布局
```
// os/.cargo/config
[build]
target = "riscv64gc-unknown-none-elf"

[target.riscv64gc-unknown-none-elf]
rustflags = [
    "-Clink-arg=-Tsrc/linker.ld", "-Cforce-frame-pointers=yes"
]
```
```ld
// os/src/linker.ld
OUTPUT_ARCH(riscv)
ENTRY(_start)
BASE_ADDRESS = 0x80200000;

SECTIONS
{
    . = BASE_ADDRESS; // 起始地址
    skernel = .;

    stext = .;
    .text : {
        *(.text.entry) // 格式<ObjectFile>(SectionName)
        *(.text .text.*)
    }

    . = ALIGN(4K);
    etext = .;
    srodata = .;
    .rodata : {
        *(.rodata .rodata.*)
    }

    . = ALIGN(4K);
    erodata = .;
    sdata = .;
    .data : {
        *(.data .data.*)
    }

    . = ALIGN(4K);
    edata = .;
    .bss : {
        *(.bss.stack)
        sbss = .;
        *(.bss .bss.*)
    }

    . = ALIGN(4K);
    ebss = .;
    ekernel = .;

    /DISCARD/ : {
        *(.eh_frame)
    }
}
```

正确配置栈空间布局
```asm
# os/src/entry.asm
    .section .text.entry
    .globl _start
_start:
    la sp, boot_stack_top
    call rust_main

    .section .bss.stack // 给_start预留一块4096*16字节的空间
    .globl boot_stack
boot_stack: // 栈底
    .space 4096 * 16
    .globl boot_stack_top
boot_stack_top: //栈顶
```
```rust
// os/src/main.rs
#![no_std]
#![no_main]
#![feature(global_asm)] // 支持在Rust代码中嵌入全局汇编代码

mod lang_items;

global_asm!(include_str!("entry.asm")); // include_str!将目录下的汇编代码转成字符串并通过global_asm!嵌入到代码中

#[no_mangle] // 避免名字混淆，方便entry.asm找到入口符号
pub fn rust_main() -> ! {
    loop {}
}
```

清空.bss段
```rust
// os/src/main.rs
fn clear_bss() {
    extern "C" {
        fn sbss();
        fn ebss();
    }
    (sbss as usize..ebss as usize).for_each(|a| {
        unsafe { (a as *mut u8).write_volatile(0) }
    });
}
```

添加裸机打印相关函数：
- 将原sys_write函数系统调用改成sbi的调用console_putchar，
- 增加panic!打印出错行信息`#![feature(panic_info_message)]`

### 理解应用程序和执行环境

内存布局

| 段      | 说明                                                                   |
| -       | -                                                                      |
| .text   | 代码段                                                                 |
| .rodata | 已初始化只读全局数据                                                   |
| .data   | 已初始化可修改全局数据                                                 |
| .bss    | 未初始化全局数据，通常程序加载者代为进行零初始化                       |
| heap    | 堆，存放程序运行时动态分配的数据，即malloc/new分配的数据，向高地址增长 |
| stack   | 栈，作用域局部变量及函数调用上下文的保存与恢复，向低地址增长           |

## 第二章

- 支持应用程序在用户态运行，且能玩完成应用程序发出的系统调用
- 能够一个接一个的自动运行不同的应用程序

### 特权级机制

- `ecall`：具有用户态到内核态的执行环境切换能力的函数调用指令（RISC-V中就有这条指令）
- `eret`：具有内核态到用户态的执行环境切换能力的函数返回指令（RISC-V中有类似的`sret`指令）

RISC-V定义了4种特权级：
| 级别 | 编码 | 名称                              |
| -    | -    | :-                                |
| 0    | 00   | 用户/应用模式(U,User/Applicatoin) |
| 1    | 01   | 监督模式(S,Supervisor)            |
| 2    | 10   | H,Hypervisor                      |
| 3    | 11   | 机器模式(M, Machine)              |

RISC-V异常一览表
| Interrupt | Exception Code | Description                    |
| -         | -              | :-                             |
| 0         | 0              | Instruction address misaligned |
| 0         | 1              | Instruction access fault       |
| 0         | 2              | Illegal instruction            |
| 0         | 3              | Breakpoint                     |
| 0         | 4              | Load address misaligned        |
| 0         | 5              | Load access fault              |
| 0         | 6              | Store/AMO address misaligned   |
| 0         | 7              | Store/AMO access fault         |
| 0         | 8              | Environment call from U-mode   |
| 0         | 9              | Environment call from S-mode   |
| 0         | 11             | Environment call from M-mode   |
| 0         | 12             | Instruction page fault         |
| 0         | 13             | Load page fault                |
| 0         | 15             | Store/AMO page fault           |

### 实现应用程序

### 实现批处理操作系统

## 第三章

- 实现建立支持躲到程序的初级操作系统
- 实现建立支持躲到程序的协作式操作系统
- 实现支持分时任务的抢占式操作系统

### 多道程序的放置和加载

### 任务切换

- 与Trap切换不同，它不涉及特权级切换
- 与Trap切换不同，它的一部分是由编译器帮忙完成
- 与Trap切换不同，他对应用是透明的

`__switch`汇编实现任务切换：
- 当前任务在栈上预留`struct TaskContext`保存上下文环境空间
- 保存栈顶位置
- 逐个对寄存器保存(ra和被调用者保存的s0-s11等)
- 切换到另一个任务地址，将当时保存寄存器、栈等恢复

### 多道程序与协作式调度

对任务的概念进一步扩展和延伸：
- 任务运行状态：未初始化、准备执行、正在执行、已退出
- 任务控制块：管理程序执行过程的任务上下，控制程序的执行和暂停
- 任务相关系统调用：应用程序与操作系统直接的接口，程序主动暂停`sys_yield`和退出`sys_exit`

```rust
// os/src/task/task.rs

#[derive(Copy, Clone, PartialEq)]
pub enum TaskStatus {
    UnInit, // 未初始化
    Ready, // 准备运行
    Running, // 正在运行
    Exited, // 已退出
}

pub struct TaskControlBlock {
    pub task_cx_ptr: usize,
    pub task_status: TaskStatus,
}

impl TaskControlBlock {
    pub fn get_task_cx_ptr2(&self) -> *const usize {
        &self.task_cx_ptr as *const usize
    }
}
```

全局的任务管理器来管理这些用任务控制块描述的应用：
```rust
// os/src/task/mod.rs

pub struct TaskManager {
    num_app: usize,
    inner: RefCell<TaskManagerInner>,
}

struct TaskManagerInner {
    tasks: [TaskControlBlock; MAX_APP_NUM],
    current_task: usize,
}

unsafe impl Sync for TaskManager {}

lazy_static! {
    pub static ref TASK_MANAGER: TaskManager = {
        let num_app = get_num_app(); // 调用 loader 子模块提供的 get_num_app 接口获取链接到内核的应用总数
        let mut tasks = [
            TaskControlBlock { task_cx_ptr: 0, task_status: TaskStatus::UnInit };
            MAX_APP_NUM
        ];
        for i in 0..num_app {
            tasks[i].task_cx_ptr = init_app_cx(i) as * const _ as usize;
            tasks[i].task_status = TaskStatus::Ready;
        }
        TaskManager {
            num_app,
            inner: RefCell::new(TaskManagerInner {
                tasks,
                current_task: 0,
            }),
        }
    };
}

// suspend_current_and_run_next和exit_current_and_run_next实现

fn mark_current_suspended() {
    TASK_MANAGER.mark_current_suspended();
}

fn mark_current_exited() {
    TASK_MANAGER.mark_current_exited();
}

fn run_next_task() {
    TASK_MANAGER.run_next_task();
}

impl TaskManager {
    fn mark_current_suspended(&self) {
        let mut inner = self.inner.borrow_mut();
        let current = inner.current_task;
        inner.tasks[current].task_status = TaskStatus::Ready;
    }

    fn mark_current_exited(&self) {
        let mut inner = self.inner.borrow_mut();
        let current = inner.current_task;
        inner.tasks[current].task_status = TaskStatus::Exited;
    }

    fn run_next_task(&self) {
        if let Some(next) = self.find_next_task() { // 寻找一个运行状态为 Ready 的应用并返回其 ID
            let mut inner = self.inner.borrow_mut();
            let current = inner.current_task;
            inner.tasks[next].task_status = TaskStatus::Running;
            inner.current_task = next;
            let current_task_cx_ptr2 = inner.tasks[current].get_task_cx_ptr2();
            let next_task_cx_ptr2 = inner.tasks[next].get_task_cx_ptr2();
            core::mem::drop(inner); // 手动释放，让__switch时可以更改
            unsafe {
                __switch(
                    current_task_cx_ptr2,
                    next_task_cx_ptr2,
                );
            }
        } else {
            panic!("All applications completed!");
        }
    }

    fn find_next_task(&self) -> Option<usize> {
        let inner = self.inner.borrow();
        let current = inner.current_task;
        (current + 1..current + self.num_app + 1)
            .map(|id| id % self.num_app)
            .find(|id| {
                inner.tasks[*id].task_status == TaskStatus::Ready
            })
    }
}
```

sys_yield和sys_eixt实现
```rust
// os/src/syscall/process.rs

use crate::task::suspend_current_and_run_next; // task子模块的接口

pub fn sys_yield() -> isize {
    suspend_current_and_run_next();
    0
}

use crate::task::exit_current_and_run_next;  // task子模块的接口

pub fn sys_exit(exit_code: i32) -> ! {
    println!("[kernel] Application exited with code {}", exit_code);
    exit_current_and_run_next();
    panic!("Unreachable in sys_exit!");
}
```

第一次进入用户态，`__switch`过来没有Trap上下文和任务上下文，`init_app_cx`初始化时先压入一个和之前相同的Trap上下文，再在它上面压入一个任务上下文，然后返回任务上下文的地址。第一次`__switch`时直接跳转到`__restore`

### 分时多任务系统与抢占式调度

RISC-V中断可以分成三类，每个都有M/S特权级两个版本
- 软件中断 (Software Interrupt)
- 时钟中断 (Timer Interrupt)
- 外部中断 (External Interrupt)

嵌套中断与嵌套Trap

时钟中断与计时器

带优先级的调度算法：stide 调度算法
- 为每个进程设置一个当前stride，表示该进程当前已经运行的"长度"。另外设置其对应的pass值(只与进程的优先权有关系)，表示对应进程在调度后，stride需要进行的累加值
- 每次需要调度时，从当前runnable态的进程中选择stride最小的进程调度。对于获得调度的进程P，将对应的stride加上其对应的步长pass
- 一个时间片后，回到上一步骤，重新调度当前stride最小的进程
证明：令P.pass = BigStride / P.priority。P.priority表示进程的优先权(大于1，溢出也能比较)，而BigStride表示一个预先定义的大常数，则该调度方案为每个进程分配的时间将与其优先级成正比。

## 第四章

- 改造应用程序，将应用程序起始地址改为0x0
- 在内核增加连续内存分配的功能
- 建立页表，管理整个系统的物理内存

### Rust中的动态分配内存

`alloc`crate中设定了一套简洁规范的接口，只要实现了这套接口，内核就可以很方便地支持动态内存分配了。

实现接口
```rust
// alloc::alloc::GlobalAlloc

pub unsafe fn alloc(&self, layout: Layout) -> *mut u8;
pub unsafe fn dealloc(&self, ptr: *mut u8, layout: Layout);
```

### 地址空间

- 分段内存管理：浪费内存资源过多，内碎片过多，限制了系统同时共存的应用数目。简单但不灵活
- 细分分段内存管理：解决内碎片过多，但外碎片过多,拼起来开销过大
- 分页内存管理：每个应用被分成若干个页面，粒度更细,虚拟页面和物理页帧的大小相同。

### SV39多级页表机制

通过修改S特权级的一个名为satp的CSR来启用分页模式

线性表占用空间太大,SV39是一种三级页表。

### 内核与应用的地址空间

### 基于地址空间的分时多任务

立即使用sfence.vma指令将快表清空，这样MMU就不会看到快表中已经过期的键值对

## 第五章

- 开发一个用户终端
- 实现若干基于进程的强大系统调用

### 进程概念及重要系统调用

## 第五章

### 进程概念及重要系统调用

### 进程管理的核心数据结构

内核栈：用应用编号替换为进程标识符来决定每个进程内核栈在地址空间中的位置

## 第六章

### 基于文件的标准输入输出

### 管道

## 第七章

### 文件系统接口

### 简易文件系统easy-fs

五个不同的层次
- 磁盘块设备接口层：定义了以块大小为单位对磁盘块设备进行读写的trait接口
- 块缓存层：在内存中缓存磁盘块的数据，避免频繁读写磁盘
- 磁盘数据结构层：磁盘上的超级块、位图、索引节点、数据块、目录项等核心数据结构和相关处理
- 磁盘块管理器层：合并了上述核心数据结构和磁盘布局所形成的磁盘文件系统数据结构，以及创建/打开文件系统的相关处理和磁盘块的分配和回收处理
- 索引节点层：管理索引节点(即文件控制块)数据结构,并实现文件创建/文件打开/文件读写等成员函数来向上支持文件操作相关的系统调用的处理

块缓存层：全局管理器尽可能将更多的块操作合并起来，并在必要的时机发起真正的块实际读写。

### 命令行参数与标准IO重定向

## 第八章

### IO设备

简单设备、多设备、支持中断的设备、高吞吐量设备

CPU三种方式与外设进行数据传输：ProgrammedIO(MMIO/PMIO)、InterruptBasedIO、DirectMemoryAccess(DMA)

大致可以分为五种I/O执行模型:
- 阻塞IO（blocking IO）
- 非阻塞IO（non-blocking IO）
- 多路复用IO（IO multiplexing）
- 信号驱动IO（signal driven I/O）
- 异步IO（Asynchronous I/O）

### IO设备驱动

- 接受中断
- 访问寄存器判断识别什么中断
- 交给指定中断处理

#### virtio驱动程序

一个 用户进程发起的IO操作的处理过程大致如下：
- 用户进程发出IO请求，经过层层下传给到驱动程序，驱动程序将IO请求的信息位置放入请求队列中并通过某种机制(如写某个设备寄存器)通知设备
- 设备收到通知后，从请求队列中的位置描述取出IO请求并在内部进行实际IO处理
- 设备完成IO处理或出错后，将结构作为IO相应的位置放入响应队列(已用环UsedRing)并以某种机制(如外部中断)通知CPU
- 驱动程序根据响应队列(已用环UsedRing)中的位置描述取出IO处理结果并最终返回给用户进程

驱动程序执行流程:
- 设备初始化
    - 重启设备状态
    - 设置设备状态域为ACKNOWLEDGE
    - 设置设备状态域为DRIVER
    - 进行设备特定的安装和配置等,设置设备状态为FEATURES_OK
    - 设置设备状态域为DRIVER_OK或者FAILED
- 虚拟队列的相关操作:可用缓冲区(可用环), 已用缓冲区(已用环)
- 向设备提供缓冲区
- 将缓冲区放入描述符表
- 更新可用环
- 通知设备
- 从设备接受

> Reference
> - [书链接](https://rcore-os.github.io/rCore-Tutorial-Book-v3/)
> - [代码仓库](https://github.com/rcore-os/rCore-Tutorial-v3.git)
> - [RISV-V手册](http://crva.ict.ac.cn/documents/RISC-V-Reader-Chinese-v2p1.pdf)
> - [设备树说明](https://buildmedia.readthedocs.org/media/pdf/devicetree-specification/latest/devicetree-specification.pdf)


