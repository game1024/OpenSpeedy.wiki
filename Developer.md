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

