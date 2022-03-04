# C Sharp入门

{{TOC}}

* 基础语法
    * 类和对象、继承
    * 字符串、数组
    * 集合
    * 泛型
    * 委托和事件
    * 异常
* 接口FFI
* WinForm/WPF

## C#语言

### 变量和表达式

* 类C
* 区分大小写

#### 注释

```c#
// this is comment
/* this is comment */
/* this is
           comment */
```

#### 变量

`<type> <name>;`

(<destinationType>)<sourceVar>强制将<sourceVar>类型转成<destinationType>

| 类型    | 别名           | 大小           |
| -       | -              | -              |
| sbyte   | System.SByte   | 带符号1 byte   |
| byte    | System.Byte    | 不带符号1 byte |
| short   | System.Int16   | 带符号2 byte   |
| Ushort  | System.UInt16  | 不带符号2 byte |
| int     | System.Int32   | 带符号4 byte   |
| uint    | System.UInt32  | 不带符号4 byte |
| long    | System.Int64   | 带符号8 byte   |
| ulong   | System.UInt64  | 不带符号8 byte |
| float   | System.Single  |                |
| dobule  | System.Double  |                |
| decimal | System.Decimal |                |
| char    | System.Char    | 带符号2 byte   |
| bool    | System.Boolean | false/true     |
| string  | System.String  |                |

enum <typeName> {
    <value1>,
    <value2>= <actualVal1>,
    ...
}

enum <typeName> : <underlyingType> {
    <value1>,
    <value2>= <actualVal1>,
    ...
}

struct <typeName> {
    <accessibility> <type> <name>; // accessibility: public/protected/private/internal
    <accessibility> <returnType> <FunctionName>(...) => <code>;
}

**数组**

<baseType>[] <name>;
<baseType>[] <name> = new <baseType>[size];
<baseType>[] <name> = { ... };
数组成员访问：array[<index>]
`int?[] array`中的问号?旨在让编译器知道int[]数组可包含空对象。
多维数组<baseType>[,...] <name>;
数组的数组<baseType>[][] <name>;

```c#
int[,] heights = { { 1, 2, 3 }, {2, 3, 4}, {3, 4, 5} };
foreach (int height in heights){
    // WriteLine(height);
}
int[][] heights = { new int[]{ 1, 2, 3 },  new int[]{2, 3, 4}, new int[]{3, 4, 5} };
foreach (int[] height in heights){
foreach (int h in height){
    // WriteLine(h);
}
}
```

**字符串**

字符串插入

```c#
int integer = 2;
string mes = $"The {integer} desktop app in the book!";
MessageBox.Show($"{mes}");
```

字符串换行和反斜杠

```c#
@"A short list:
item 1
itme 2"
@"C:\Windows\System32\" == "C:\\Windows\\System32\\"
```

#### 表达式

+、-、\*、/、%、+var、-var、++var、--var、var++、var--

=、+=、-=、\*=、/=、%=

#### 命名空间

```c#
namespace System {
namespace Text {
    // ...
}
}
using System.Text;
using static System.Text.Function;
```
### 流程控制

#### 布尔运算符

==、!=、<、>、<=、>=、&&、||、&=、|=、^=

#### 分支

**三元运算符**

<test> ? <resultIfTrue> : <resultIfFalse>

**if语句**

if (<test>)
    <code executed if <test> is true>;

if (<test>) {
    <code executed if <test> is true>;
} else {
    <code executed if <test> is false>;
}

**switch语句**

switch (<testVar>) {
    case <comparisonVal1:
        <code>;
        break;
    case <comparisonVal2:
        <code>;
        break;
    case <tyoe> <name> when <expr>: // case the type
        <code>;
        break;
    case var x: // case any type
        <code>;
        break;
    case null: // null is type
        <code>;
        break;
    ...
    default:
        <code>;
        break;

}

#### 循环

do {
  <code>
} while(<test>);

while (<test>) {
  <code>
}

for (<initialization>; <condition>; <operation>) {
    <code>
}

foreach (<baseType> <name> in <array>) {
    <code>
}

循环中断：break/continue/return

### 函数

static <returnType> <FunctionName>(<paramType> <paramName>, ...) {
    // 不能在命名空间下
    // ...
    return <returnValue>;
}

lambda:
static <returnType> <FunctionName>((<paramType> <paramName>, ...) => <expr>;

参数数组:
static <returnType> <FunctionName>(..., params <type>[] <name>);

参数索引：ref <paramType> <paramName>
输出参数：out <paramType> <paramName>

元祖：(<type> Item1, <type> Item2,...) <varName> = (...)

委托(delegate): delegate <returnType> <FunctionName>(...);

### 类

<accessibility> [abstract|sealed] class <className> : <baseClass|baseInterface> { // accessibility: internal(default)/public
    // sealed密封类无法继承
    // 只能有一个基类,可另外继承多个Interface
    // partial 修饰class可以将类定义在不同位置文件，修饰函数也可以但函数要求严格很多关键字都不能用且不能有返回值
    // 所有类都基于System.Object
    // class members
    <accessibility> [readonly|const] <type> <name>; // accessibility: public/protected/private/internal
    <accessibility> [viratual|abstract|override|extern] <returnType> <Function>();

    public int MyIntProp {
        [accessibility] get {
            // Property get code.
            return myInt;
        }
        [accessibility] set {
            // Property set code.
            myInt = value ?? 0;
        }
    }

    public <className>() : this(...) {} // 构造
    public <className>(...) : base(...) {} // 构造
    ~<className>() {} // 析构
}

<accessibility> interface <interfaceName> : <baseInterfaceName>,... {
    // members
    [new] [accessibility] <returnType> <FunctionName>(...);
}

### 集合、迭代器

Dictionary/List

IEnumerator/yield

浅度复制：System.Object.MemberwiseClone()

IComparable/IComparer

<operand> is <type>

<operand> as <type>

### 泛型

引用类型可以是null，`System.Nullable<int> nullableInt;int? nullableInt;缩写`

`op1 ?? op2`与`op1 == null ? op2 : op1`等价

`?.`如果为null返回null,`int? cout = coutomer.orders?.Count() ?? 0;`

`var value = default(T1)`

```c#
class MyGenericClass<T1, T2> where T1 : constraint1, constraint2 ... {
    public void Function<T, U>(...) { // 方法泛型名不能和类泛型重名

    }

}
```

协变: `public interface IProducer<out T>{ ... }`，可以把子类泛型参数传给其他泛型参数

抗变: `public interface IProducer<in T>{ ... }`，抗变类型参数只能用作方法参数

## C#高级特性

### 事件

Timer对象的Elapsed事件调用`System.Timers.ElapsedEventHandler`委托类型

`public event <eventHandle> <eventName>`

### 匿名方法

`delegate(<parameter>...) { <code> };`

Lambda:`(<parameters...) => <code>;`

### 特性

```c#
[DoesInterestingThings(1000, WhatDoesItDo = "voodoo")]
public class DecoratedClass {}

// 读取特性
Type classType = typeof(DecoratedClass);
object[] customAttributes = classType.GetCustomAttributes(true);
foreach (object customAttribute in customAttributes) {
    DoesInterestingThingsAttribute attribute =
        customAttribute as DoesInterestingThingsAttribute;
}

// 特性创建
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method,
                AllowMultiple = false)]
class DoesInterestingThingsAttribute : Attribute {
    public DoesInterestingThingsAttribute(int howManyTimes) {
        HowManyTimes = howManyTimes;
    }
    public string WhatDoesItOd { get; set; }
    public string HowManyTimes { get; private set; }
}

```

### 初始化

`<ClassName> <variableName> = new <ClassName> { <propertyOrField1> = <value1>,... }`

### 类型推导

`var <varName> = <value>`

匿名类型:`var animal = new {Name="", Age=11，Weight=30.2};`

动态类型：`dynamic <varName>`

**可选参数**

`[optional] <parameterType> <parameterName>`

`MyMethod(<paramName>:<paramValue>,...)`

### LINQ

`var <varResult> = from <var> in <arrays> where <expr> [orderby <var...> [descending]] select <var...>`
`var <varResult> = <arrays>.where(<var> => <expr>)`

**聚合运算符**

`Count(),Min(),Max(),Average(),Sum()`


**Reference**

* [C#在线教程](http://c.biancheng.net/csharp/)
* [C#文档](https://docs.microsoft.com/zh-cn/dotnet/csharp/)
* [dotnet standard library](https://docs.microsoft.com/zh-cn/dotnet/standard/class-library-overview)
* [WPF文档](https://docs.microsoft.com/zh-cn/dotnet/desktop/wpf/?view=netframeworkdesktop-4.8)
* [使用C++/CLI进行.NET编程](https://docs.microsoft.com/zh-cn/cpp/dotnet/dotnet-programming-with-cpp-cli-visual-cpp?view=msvc-170)

