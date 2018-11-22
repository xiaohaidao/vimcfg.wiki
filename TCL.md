# tcl

## 特殊变量

| 特殊变量         | 描述                                                                        |
| argc             | 指命令行参数的个数。                                                        |
| argv             | 指包含命令行参数的列表。                                                    |
| argv0            | 是指被解释的文件或由调用脚本的名称的文件名。                                |
| env              | 用于表示是环境变量数组元素。                                                |
| errorCode        | 为最后的Tcl错误的错误代码。                                                 |
| errorInfo        | 为最后Tcl错误的堆栈跟踪信息。                                               |
| tcl_interactive  | 分别将其设置为1和0交互和非交互模式之间切换。                                |
| tcl_library      | 用于设置的标准Tcl库的位置。                                                 |
| tcl_pkgPath      | 提供一般都安装包的目录列表。                                                |
| tcl_patchLevel   | 指的是Tcl解释目前的补丁级别。                                               |
| tcl_platform     | 用于表示使用对象，包括byteOrder, machine, osVersion平台和操作系统数组元素。 |
| tcl_precision    | 指的是精度，即位数转换为浮点数时，字符串保留。默认值是12。                  |
| tcl_prompt1      | 指的是主提示符。                                                            |
| tcl_prompt2      | 指无效的命令二次提示。                                                      |
| tcl_rcFileName   | 为用户提供了具体的启动文件。                                                |
| tcl_traceCompile | 用于控制字节码编译的跟踪。用0表示无输出，1为概要和2为详细。                 |
| tcl_traceExec    | 用于控制执行的字节码的跟踪。用0表示无输出，1为概要和2为详细。               |
| tcl_version      | 返回Tcl解释器的最新版本。                                                   |

## 代码程序

example:
```tcl
#!/usr/ibn/tclsh

#单行注释
if 0  {
    这里是多行注释
    多行的喔
}

# 大小写敏感
# 标示符规则:[A-Za-z_][A-Za-z_0-9$]*
# 命令语法: commandName arg1 arg2 ... argN

puts "Hello world!" ;# 行内注释

set a 3
puts $a ;# 3
puts [expr $a + 7 + 3] ;# 13

# 字符串
set myStr "Hello world!"
set myStr2 {Hello world!}

# 列表
set myList {red green blue}
puts [lindex $myList 2] ;# blue
set myList "red green blue"
puts [lindex $myList 1] ;# green

# 字典map/数组
set myDic(english) 80
puts $myDic(english) ;# 80
set myDic(0) 80
set myDic(2) 81

# 句柄
set myfile [open "filename" r]

```

* 数学表达式 expr
默认精度12位, 可用tcl_precision改变精度

* 运算符
+ - * / %
== != > < >= <=
&& || !
& | ^ << >>
? :

* if语法
```
if {boolean_expresstion} {
    # doSomething()
} elseif {boolen_expresstion_2} {
    # doSomething()
} else {
    # doSomething()
}
```

* switch语法
```
switch String {
    matchStr1 {
        # doSomething()
    }
    matchStr2 {
        # doSomething()
    }
    default {
        # doSomething()
    }
}
```

* 循环
```
while {boolean_expression} {
    # doSomething()
    # continue
    # break
}

for {initialization} {condition} {increment} { ;# 没有用;代替
    # doSomething()
    # continue
    # break
}
```

### 数组
```
[array size varname] ;# 计算数组大小
[array names varname] ;# 检索数组索引
for {set index 0} {$index < [array size varname]} {incr index} { ;# 数组迭代
    # do
}
foreach index [array names varname] { ;# 关联数组迭代
    # do
}
```

### 字符串

compare str1 str2 ;# 相等返回0， str1在str2之前出现返回-1，否则返回1
str1 str2 ;# str1中第一次出现str2索引位置，没有返回-1
last str1 str2 ;# str1中最后一次出现str2索引位置，没有返回-1
index str1 in_str ;# 返回索引字符
length str1 ;# 字符串长度
match pattern str1 ;#
range str1 index1 index2
tolower str1
toupper str1
trim str ?char? ;# char 默认是空白
trimright str char
trimleft str char
wordend findstr1 index
wordstart findstr1 index

```
set s1 "Hello"
set s2 "world"
[string compare s1 s2] ;# == -1
```

```
set s1 Hello
append s1 world ;# s1 == "Hello world"
[format "%s %d %f %e %x" Tcl 4 1.5 15.11 79] ;# Tcl 4 1.500000 1.51100e+01 4f
[scan ]
```

### list列表

```
set listName {item1 item2 ...}
set listName [list item1 item2 ...]
set listName [split "item1 item2 ..."]
append listName split_char value
append listName value
llength listName ;# 列表长度
lindex listName index ;# 索引
linsert listName index value1 .. ;# 插入索引
lreplace listName first_index last_index value1 ... ;# 替换
lset listName index value ;# 修改索引项
lassign listName var1 .. ;# listName复制到后面变量
lsort listName
```

### 字典

```
dict set dicName key value
dict create dicName key1 value1 key2 value2 ...
[dict size dictName]
[dict keys dictName] ;# 所有key
[dict values dictName] ;# 所有value
[dict get dictName keyName]
[dict exists dictName keyName]
```

### 函数
```
proc processName {arguments} { ;# {arg_name default_value} 默认参数值
    # body
}
```
### 命名空间

```
namespace eval MyMath {
    variable myResult
    namespace export Add ;# 导出空间
}

namespace import MyMath::* ;# 导入空间
namespace forget MyMath::* ;# 取消导入空间

proc MyMath::Add {a b} {
    set ::MyMath::myResult [expr $a + $b]
}
MyMath::Add 10 23 ;# myResult = 33

```

### 文件IO
```
open fileName mode ;# mode[r/w/a/r+/w+/a+]
close fileName
puts $fileName "text to file" ;# write to file
read $fileName ;# read from file
```

### 错误处理

```
error message info code ;# info在errorInfo中设置,code在errorCode中处理
catch script resultVarName
if {[catch {puts "Result = [Div 10 0]"} errmsg]} {
   puts "ErrorMsg: $errmsg"
   puts "ErrorCode: $errorCode"
   puts "ErrorInfo:\n$errorInfo\n"
}
```

### 内置函数

### 正则

regexp option pattern searchString fullMatch subMatch1 subMatch2 ...


