# OpenGL

##

教程[仓库](https://github.com/opengl-tutorials/ogl)
API[Reference](https://www.khronos.org/registry/OpenGL-Refpages/gl4/)
[教程](https://learnopengl-cn.github.io/)

- glew：是gl扩展库
- glfw：是轻量级窗口库，可替代glut
- glm：数学库

MindGraphic：
- 着色器
- 模型
- 视图
- 投影

OpenGL只支持画三角形

### 矩阵

平移矩阵
$\begin matrix
1 & 0 & 0 & x
0 & 1 & 0 & y
0 & 0 & 1 & z
0 & 0 & 0 & 1
\end$

缩放矩阵
$\begin matrix
x & 0 & 0 & 0
0 & y & 0 & 0
0 & 0 & z & 0
0 & 0 & 0 & 1
\end$

4x4矩阵投影，近大远小。MVP观察投影矩阵

可参考学习[现代计算机图形学入门](https://www.bilibili.com/video/BV1X7411F744?p=4)

