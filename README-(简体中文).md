# wufuc

[![All Releases](https://img.shields.io/github/downloads/hot-YUser/wufuc/total.svg?style=flat-square)](https://github.com/hot-YUser/wufuc/releases/latest)

把 “硬件不支持” 这个消息在 Windows 更新里面屏蔽掉，然后您就可以在最新的 Intel Kaby Lake，AMD Ryzen，以及其他不支持的处理器上接着使用 Windows 7 和 Windows 8.1，并且还能继续安装更新。

## 下载

**[最新稳定版本](https://github.com/hot-YUser/wufuc/releases/latest) - 大多数人都会选择这个的。**

## 捐助

[**单击此处了解如何捐助作者~**](https://github.com/hot-YUser/wufuc/blob/micro/DONATE.md)

## 前言

从前，有一天，微软发布了两个更新 KB4012218 和 KB4012219，然后一言不合，向我们抛出了这样一句话：

> 当计算机试图通过 Windows 更新获取更新时，对处理器世代和硬件版本进行识别与检测。

这些更新意味着之前一段时间微软宣布的一次[政策改变](https://blogs.windows.com/windowsexperience/2016/01/15/windows-10-embracing-silicon-innovation/)正式被实现，就是说微软将不会在下代 Intel, AMD, Qualcomm 处理器上提供对 Windows 7 和 Windows 8.1 的支持。 要是谁不打算把自己的电脑升级到 Windows 10 那一大摊还冒着热气的 :shit: 的话，他肯定要直直地竖起他高贵的中指——尤其是当 Windows 7 和 Windows 8.1 的延长更新分别到 2020 年 1 月 4 日和 2023 年 1 月 10 日才结束。

## 有些用旧版 Intel 和 AMD 处理器的人也受影响了！

我收到一些用户报告说，以下 CPU 同样无法收到更新：

- Intel Atom Z530
- Intel Atom D525
- Intel Core i5-M 560
- Intel Core i5-4300M
- Intel Pentium B940
- AMD FX-8350
- AMD Turion 64 Mobile Technology ML-34

## 微软有毒！

如果您感兴趣，您可以看看我原来写的[初探 CPU 检测器机制](https://github.com/hot-YUser/wufuc/tree/old-kb4012218-19)。

## 特性

- 在安有不被支持的处理器的计算机上启用 Windows 更新。
- 用 C 编写，因为 C 是世界上最好的语言。 :sunglasses:
- 完全自由的软件。
- 并不更改任何系统文件。
- 补丁采用逐字节的比对，这意味着就算新的更新出来了您依然可以继续使用这个补丁。
- 不依赖任何链接库。

## 如何工作

简而言之，系统文件 `wuaueng.dll` 里有两个函数与 CPU 检测的机能有关： `IsDeviceServiceable(void)` 和 `IsCPUSupported(void)`。 `IsDeviceServiceable` 只会调用 `IsCPUSupported` 一次，然后就把这个结果用在以后的调用上。 我的补丁利用了这个性质，然后给改了几个布尔值，欺骗了 Windows 更新，假装已经检查了处理器，然后又觉得好像这个处理器是被支持的型号。

- 安装包在系统启动和用户登陆时设定一个计划的任务，自动启动 wufuc。
- 取决于 Windows 更新服务如何运行，wufuc 会：

  -  **自有进程**：等待 Windows 更新服务启动然后注入进去。

- 之后，wufuc 会添加一些 API 挂钩，如果合适的话：

  -  `RegQueryValueExW` 是为了提供对 UpdatePack7R2 的兼容性。当 `wuauserv` 在自己的进程里运行时这个挂钩不会启用。

## 常见问题

### 如何通过组策略部署 wufuc

[在 Advanced Installer 的官网上有一个教程告诉您如何操作](http://www.advancedinstaller.com/user-guide/tutorial-gpo.html)。

### 如何在批处理安装脚本中启用无人值守模式

`install_wufuc.bat` 和 `uninstall_wufuc.bat` 两个脚本都支持两个可以独立使用的命令行参数。您可以分别使用，或者组合使用，以更改脚本的行为。

-  `/NORESTART` - 安装完成后不重新启动。
-  `/UNATTENDED` - 跳过所有要求用户介入的提示，并且重新启动——除非 `/NORESTART` 也存在于命令行参数中。

这些脚本都必须通过一个有管理员权限的命令行使用。

### 如果 wufuc v0.8.0.x 无法正常卸载，如何手动卸载

这一段文字只针对 wufuc 的 0.8.0.x 版本。该版本只开放下载了一小段时间，其他版本并没有这类问题。

当时在这个版本里我用的方法有一个很严重的问题，会导致系统极度不稳定，例如用户账户管理 (UAC) 会崩坏、启动时或登出后屏幕全黑就剩一个小光标，抑或是一坨一坨服务崩溃导致系统整体性能超低——然后**蓝屏**。这一堆问题（不幸地）可能令您近乎无法卸载 wufuc。我对这些版本对您造成的潜在不便致以深刻的歉意。

#### 如何手动卸载 wufuc v0.8.0.x：

1.  [以带命令行的安全模式启动计算机](https://support.microsoft.com/zh-cn/help/17419/windows-7-advanced-startup-options-safe-mode)。
2. 在命令行里输入 `regedit` 然后回车。
3. 定位到键值 `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options`。
4. 展开子树 `Image File Execution Options`。
5. 找到 `svchost.exe` 键值，右键之，然后**删除**。
6. 重启后，您应该可以正常登陆了。
7. 打开 “添加或删除程序”，找到 wufuc 卸载器然后按照正常流程删除即可。

## 赞助者

### [Advanced Installer](http://www.advancedinstaller.com/)

安装包都是用 Advanced Installer 在[开源许可](http://www.advancedinstaller.com/free-license.html)下生成的。

Advanced Installer 直观友好的界面使得我能够以最小的代价快速创建一个功能完整的安装包。[还不快来看看！](http://www.advancedinstaller.com/)

## 特别鸣谢

- Wen Jia Liu ([@wj32](https://github.com/wj32)) 的超强的程序 [Process Hacker](https://github.com/processhacker2/processhacker) 在我开发 wufuc 的时候起到了至关重要的作用，还有他的 [`phnt`](https://github.com/processhacker2/processhacker/tree/master/phnt) 头文件也很强的。
- Duncan Ogilvie ([@mrexodia](https://github.com/mrexodia)) 的 [`patternfind.cpp`](https://github.com/x64dbg/x64dbg/blob/development/src/dbg/patternfind.cpp) 算法，来自 [x64dbg](https://github.com/x64dbg/x64dbg)。
