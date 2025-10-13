# 编译环境
OpenSpeedy 依赖于Qt5静态库编译，推荐使用vcpkg来安装Qt5的静态库

## 1. 安装依赖库

``` cmd
rem 安装32bit的qt5静态库
vcpkg install qt5:x86-windows-static

rem 安装64bit的qt5静态库
vcpkg install qt5:x64-windows-static

rem 安装qt5 winextras 模块
vcpkg install qt5-winextras:x64-windows-static
vcpkg install qt5-winextras:x86-windows-static
```

## 2. QtCreator构建套件配置

1. 添加Qt版本

<img width="60%" src="https://github.com/user-attachments/assets/b7950c95-4e29-4898-8698-bfa9fda60f8a">


2. 选择安装好的Qt5静态库的qmake：x86的Qt5静态库 & x64的Qt5静态库

<img width="60%" src="https://github.com/user-attachments/assets/e1717f1c-a366-4e9a-9038-7c1016f1ca6f">

<img width="60%" src="https://github.com/user-attachments/assets/e3d98b24-865a-4f39-a114-32dfacbb3349">


3. 设置MSVC编译器：x86的MSVC编译器 & x64的MSVC编译器

![image](https://github.com/user-attachments/assets/d6b76a8f-d7ad-4369-8b98-ec1ba5572133)

![image](https://github.com/user-attachments/assets/575afdf6-3380-4a91-bfbf-537f3c256c89)


# FAQ
- 安装qt5-winextra库的时候报错，如下图，原因是因为没有安装MFC和ATL库
<img width="60%" alt="image" src="https://github.com/user-attachments/assets/fbee491e-ea84-4208-92e7-c6a3f09397aa" />

解决方法：通过Visual Studio安装器安装MFC和ATL即可, 打开VS安装器，点击修改，弹出安装界面，勾选适用于最新xxx的MFC、ATL
<img width="60%" alt="image" src="https://github.com/user-attachments/assets/d186a1e0-6151-4856-9d06-c961b96a986a" />

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/41cbbee5-5163-4a42-9822-cce5f98eb67c" />


