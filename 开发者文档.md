# 📕编译说明
## 构建工具
- Qt6 IDE 开源社区版（注意这里只是IDE，不是依赖库）
- MSVC编译器（不要用MinGW）
- vcpkg（包依赖管理）

> 特别说明一下，为什么我没有选择Qt6作为依赖库，原因是OpenSpeedy需要编译出x86和x64的速度补丁，而恰好Qt6是不支持x86架构的，所以只能选择Qt5作为依赖库来编译整个项目


## 依赖库
- Qt5 x86和x64 静态库
- Qt5 winextras 模块

# 🔨开发环境搭建
## Qt6 IDE
我们使用开源版的IDE就够了，直接去官网下载，正常流程安装

下载地址：https://www.qt.io/download-open-source

## MSVC 编译器
使用VS Studio安装器安装，安装的时候在弹出的界面选择C++桌面开发选项

下载地址：https://visualstudio.microsoft.com

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/5b810378-df60-4b51-97eb-d873096fbb85" />

## 安装Qt5静态依赖库
OpenSpeedy 依赖Qt5静态库编译，推荐使用vcpkg安装Qt5的静态库，可以省去很多编译的麻烦

安装vcpkg可以参考[官方文档 set-up-vcpkg章节](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started?pivots=shell-powershell#1---set-up-vcpkg) 

vcpkg安装成功后，执行一下命令安装依赖库
``` cmd
rem 安装32bit的qt5静态库
vcpkg install qt5:x86-windows-static

rem 安装64bit的qt5静态库
vcpkg install qt5:x64-windows-static

rem 安装qt5 winextras 模块
vcpkg install qt5-winextras:x64-windows-static
vcpkg install qt5-winextras:x86-windows-static
```

> 如果你在安装qt5-winextras时报错缺少MFC/ATL库，请跳转到FAQ章节，查看解决方法

## 配置QtCreator构建套件
安装好Qt5的静态库后，需要在IDE中配置，方能在编译的时候告诉编译工具使用对应的Qt5静态库版本，操作步骤如下

1. 添加Qt版本
选择安装好的Qt5静态库的qmake：x86的Qt5静态库 & x64的Qt5静态库
<img width="60%" src="https://github.com/user-attachments/assets/b7950c95-4e29-4898-8698-bfa9fda60f8a">

<img width="60%" src="https://github.com/user-attachments/assets/e1717f1c-a366-4e9a-9038-7c1016f1ca6f">

<img width="60%" src="https://github.com/user-attachments/assets/e3d98b24-865a-4f39-a114-32dfacbb3349">

2. 设置构建套件

注意x86的编译器需要和x86的Qt静态库匹配，x64的编译器需要和x64的Qt静态库匹配

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/0a2f967b-2957-4ab4-8602-015c64d98e9d" />

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/d3dc30b0-7ce4-4961-b0b4-98046c126353" />

## 编译项目
打开项目的CMakeLists.txt文件，选择刚刚创建好的构建套件

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/18cff8a9-7d6f-4bde-aa63-b892ffa55c5e" />

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/90d72b57-542f-4413-aec2-b7b35f446ed2" />

# 项目介绍

## 项目架构

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/5baea416-9130-4fcd-805a-b4dc77fff9d2" />

## 技术原理
时间函数篡改主要是通过inline hook + Trampoline跳板技术实现，原理图如下

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/30abc2b8-76b9-4a6b-a5fa-8309d859fb92" />


# 🔍FAQ
## 安装qt5-winextras库报错
如下图，原因是因为没有安装MFC和ATL库

解决方法：通过Visual Studio安装器安装MFC和ATL即可, 打开VS安装器，点击修改，弹出安装界面，勾选适用于最新xxx的MFC、ATL

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/fbee491e-ea84-4208-92e7-c6a3f09397aa" />


<img width="100%" alt="image" src="https://github.com/user-attachments/assets/d186a1e0-6151-4856-9d06-c961b96a986a" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/41cbbee5-5163-4a42-9822-cce5f98eb67c" />

## 编译前代码页（936）报错
提示包含不能在当前代码页（936）中表示的字符，如下图

解决办法：需要将Windows系统设置成默认UTF-8编码的格式

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/519bd932-1998-49d3-a4a5-a264038d8ff6" />

在设置 -> 时间和语言 -> 语言和区域 -> 相关设置 > 管理语言设置 -> 更改系统区域设置
打开Beta版：使用Unicode UTF-8提供全球语言支持开关

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/48ed6393-778f-4b93-bf10-0a2e5e7f4219" />



