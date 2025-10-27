想了解如何编译项目和项目技术原理：可跳转至[开发者文档](https://github.com/game1024/OpenSpeedy/wiki/%E5%BC%80%E5%8F%91%E8%80%85%E6%96%87%E6%A1%A3)

# 基本使用

## 1. 游戏加速
找到想要加速的游戏进程，勾选加速，将滑杆拖动到自己需要的速度倍率

<img width="50%" src="https://github.com/user-attachments/assets/2d1c8cf6-d6f4-420e-9800-18d3def83651">

## 2. 进程搜索
可以通过搜索进程名称，快速找到游戏进程

<img width="50%" src="https://github.com/user-attachments/assets/d730c389-2a35-469e-9333-d3c759fc0ac2">


## 3. 快捷键
目前OpenSpeedy支持设置5个常用速度档位，并且可以使用快捷键来快速切换，极大地提高了变速的灵活性

<img width="20%" src="https://github.com/user-attachments/assets/3b2082ee-1d34-450e-a679-1ab7479210ba">

## 4. 多语言支持
目前支持
- 中文（简体）
- 中文（繁體）
- English
<img width="50%" src="https://github.com/user-attachments/assets/ae315111-f1d5-4be7-ad86-16601471eb1c">


# FAQ
## 🔥1. 为什么我的加速没生效 
如果发现勾选了进程后，加速依然没有生效，可能原因如下

### 1️⃣ 注入器异常
1. 可以先检查一下注入器的状态
2. 如果有注入器是异常退出的状态，再检查目录下bridge32.exe bridge64.exe程序是否存在（可能被杀毒软件杀掉）
3. 如果被杀毒软件杀掉，将bridge32.exe bridge64.exe加入杀软的白名单即可

<img width="50%" src="https://github.com/user-attachments/assets/0f141567-82b0-47f2-a090-92c3bda0f10a">

### 2️⃣ 关闭垂直同步
1. 检查游戏是不是有垂直同步设置，如果有请关闭掉，该设置会锁定帧率影响变速
2. 检查N卡驱动面板里的“垂直同步” 选项，如果有请关闭掉
<img width="60%" src="https://github.com/user-attachments/assets/ab16d971-b9c6-4484-8307-4041f1436c1c">

<img width="60%" src="https://github.com/user-attachments/assets/9f452624-bb10-4769-b86c-b982eab4b2ff">

### 3️⃣ 游戏是管理员权限进程
少部分游戏是以管理员权限运行的，如图带一个小的盾牌，或者运行时会提示用户账户控制权限,

![image](https://github.com/user-attachments/assets/f2c583a5-c4e0-4f79-8f82-b3bc85a45ea7)
<img width="30%" src="https://github.com/user-attachments/assets/7a334c7b-ebc2-4ed4-9ddb-ca5c34d7a465">

此时，需要同样以管理员权限运行OpenSpeedy，方法是右键->以管理员身份运行

<img width="20%" src="https://github.com/user-attachments/assets/db054ff2-89a6-48bc-b9e4-1bbf9bcf7a77">

### 4️⃣ 将OpenSpeedy放在没有中文的路径
部分软件会对宽字符版本的注入函数做防御，OpenSpeedy在注入失败后会尝试使用ASCII版本的注入函数，如果此时OpenSpeedy放在包含中文的路径下时，注入就会失败

### 5️⃣ 游戏本身有反作弊机制
如果以上步骤都检查没问题，还是无法加速，说明游戏有反作弊机制，阻止了OpenSpeedy注入，目前无解请寻找其他变速器


## ⚠️2. 杀毒软件报毒 
目前OpenSpeedy暂时没有数字签名，同时由于使用到了CreateRemoteThread + LoadLibrary函数，这些函数在很多木马程序中经常使用，所以很容易被误报识别成病毒。将OpenSpeedy.exe bridge32.exe bridge64.exe加入杀毒软件白名单就行，不过请注意确保自己是从官方渠道获取的OpenSpeedy

<img width="50%" src="https://github.com/user-attachments/assets/3fc5f3db-0cb3-4cca-aa51-4fe13629d28a">


> 好消息：近日已经开始申请signpath的开源签名资格了，如果审批通过，后续误报情况应该会大量减少

## ☹️3. 不支持的游戏名单 

### 1️⃣在线软件 & 在线游戏
- xx网盘

OpenSpeedy不承诺对任何在线软件或者在线游戏变速的有效性，也并不鼓励这种作弊行为。同时，由于对在线软件的变速涉及到法律且容易导致开源项目违规下架，所以我不提供任何在线软件相关feature的支持

### 2️⃣反作弊
- 微信小程序

部分游戏有自己的反作弊注入机制，导致速度补丁无法正常注入。由于作者对反作弊领域的知识并不了解，所以暂时无法提供对应的支持。如果有对应的需求请寻找其他工具

### 3️⃣安卓模拟器