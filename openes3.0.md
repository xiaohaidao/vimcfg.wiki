# OpenGL ES 3.0 Programming Guide

OpenGL ES是OpenGL在嵌入式设备下的图形库，参考OpenGL然后的在资源有限的设备上的实现

## 简介

###  OpenGL ES 3.0

3.0实现了具有可编程着色功能的图形管线，由OpenGL ES API规范和OpenGL ES SL着色语言规范组成

```mermaid
graph TB
A[API]
B[顶点缓冲区/数组对象]
C[顶点着色器]
D[纹理]
F[片段着色器]
G[变换反馈]
H[图元装配]
I[光栅化]
J[逐片段操作]
K[帧缓冲区]
A-->B
A-->C
A-->D
A-->F
C-.->G
C-->H
H-->I
I-->F
D-->C
D-->F
F-->J
J-->K
K-->A
```

- 顶点着色器
- 图元(Primitive)装配
- 光栅化
- 片段着色器
- 逐片段操作

### EGL

EGL是OpenGL ES和原生窗口系统之间的接口

## 示例

esCreateWindow调用后，接下来调用Init，注册回调函数Draw被调用于渲染，循环调用Draw/Update直至窗口关闭。

## EGL 简介

### 窗口系统的通信

硬件直接显示、类似Windows系统上窗口显示等，抽象成EGLDisplay用于原生窗口系统接口


EGL Pbuffer屏幕外渲染区域，帧缓冲区更高效

## 着色器和程序

```c
glCreateShader
glShaderSource // Load the shader source
glCompileShader
glGetShaderiv // Check the compile status
glDeleteShader
```

## 着色语言

`#version 300 es`指定着色器版本

和C语言一致。

`layout`

### 统一变量

在全局作用域中声明。

`uniform mat4 viewProjMatrix;`

```
uniform TransformBlock {
    mat4 matViewProj;
    mat3 matNormal;
    mat3 matTexGen;
};
```

### 顶点和片段着色器输入/输出

`in/out vec3 v_color`

### 精度

`highp/varying lowp/mediump`

### 不变性

`invariant`

## 顶点属性、顶先数组和缓冲区对象

`glVertexAttrib*`

## 图元装配和光栅化

OpenGL ES 3.0默认将窗口原点(0,0)描述为左下。

## 顶点着色器

顶点着色器融入管线和顶点着色器中执行变换、照明、蒙皮和位移贴读。使用变换反馈模式将顶点输出捕捉到缓冲区对象。

## 纹理

## 片段着色器

- 贴图
- 多重纹理
- 雾化
- Alpha测试
- 用户裁剪平面

## 片段操作

剪裁矩形测试、模板缓冲测试、深度缓冲区测试、多重采样、混合和抖动

## 帧缓冲区对象

渲染缓冲区对象是一个由应用程序分配的2D图像缓冲区。
帧缓冲区对象（FBO）是一组颜色、深度和模板纹理或者渲染目标。

## 同步对象和栅栏(Fecne)






