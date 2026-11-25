# wufuc

[![All Releases](https://img.shields.io/github/downloads/hot-YUser/wufuc/total.svg?style=flat-square)](https://github.com/hot-YUser/wufuc/releases/latest)

把 “硬件不支持” 這個消息在 Windows 更新里面屏蔽掉，然後您可以在最新的 Intel Kaby Lake，AMD Ryzen，以及其他不支持的處理器上接著使用 Windows 7 和 Windows 8.1，並且還能繼續安裝更新。

## 下載

**[最新穩定版本](https://github.com/hot-YUser/wufuc/releases/latest) - 大多數人都會選擇這個的。**

## 捐助

[**單擊此處了解如何捐助作者〜**](https://github.com/hot-YUser/wufuc/blob/micro/DONATE.md)

## 前言

從前，有一天，微軟發布了兩個更新 KB4012218 和 KB4012219，然後一言不合，向我們拋出了這樣一句話：

> 當計算機試圖通過 Windows 更新獲取更新時，對處理器世代和硬件版本進行識別與檢測。

這些更新意味著之前一段時間微軟宣布的一次[政策改變](https://blogs.windows.com/windowsexperience/2016/01/15/windows-10-embracing-silicon-innovation/)正式被實現，就是說微軟將不會在下代 Intel，AMD，Qualcomm 處理器上提供 Windows 7 和 Windows 8.1 的支持。 要是誰不打算把自己的電腦升級到 Windows 10 那一大攤還冒著熱氣的 :shit: 的話，他肯定要直直豎起他高貴的中指 - 尤其是 Windows 7 和 Windows 8.1 的延長更新分別到 2020 年 1 月 4 日和 2023 年 1 月 10 日才結束。

## 有些用舊版 Intel 和 AMD 處理器的人也受影響了！

我收到一些用戶報告說，以下CPU同樣無法收到更新：

- Intel Atom Z530
- Intel Atom D525
- Intel Core i5-M 560
- Intel Core i5-4300M
- Intel Pentium B940
- AMD FX-8350
- AMD Turion 64 Mobile Technology ML-34

## 微軟有毒！

如果您感興趣，您可以看看我原來寫的[初探 CPU 檢測器機制](https://github.com/hot-YUser/wufuc/tree/old-kb4012218-19)。

## 特性

- 在安有不被支持的處理器的計算機上啟用 Windows 更新。
- 用 C 編寫，因為 C 是世界上最好的語言。:sunglasses:
- 完全自由的軟件。
- 並不更改任何系統文件。
- 補丁採用逐字節的比對，這意味著就算新的更新出來了您依然可以繼續使用這個補丁。
- 不依賴任何鏈接庫。

## 如何工作

簡而言之，系統文件 `wuaueng.dll` 裡有兩個函數與 CPU 檢測的機能有關：`IsDeviceServiceable(void)`和`IsCPUSupported(void)`。 `IsDeviceServiceable` 只會調用 `IsCPUSupported` 一次，然後就把這個結果用在以後的調用上。 我的補丁利用了這個性質，然後給改了幾個布爾值，欺騙了 Windows 更新，假裝已經檢查了處理器，然後又覺得好像這個處理器是被支持的型號。

- 安裝包在系統啟動和用戶登陸時設定一個計劃的任務，自動啟動 wufuc。
- 取決於 Windows 更新服務如何運行，wufuc 會：

  -  **自有進程**：等待 Windows 更新服務啟動然後注入進去。

- 之後，wufuc 會添加一些 API 掛鉤，如果合適的話：

  -  `RegQueryValueExW`是為了提供對 UpdatePack7R2 的兼容性。當 `wuauserv` 在自己的進程裡運行時這個掛鉤不會啟用。

## 常見問題

### 如何通過組策略部署 wufuc

[在 Advanced Installer 的官網上有一個教程告訴您如何操作](http://www.advancedinstaller.com/user-guide/tutorial-gpo.html)。

### 如何在批處理安裝腳本中啟用無人值守模式

`install_wufuc.bat` 和 `uninstall_wufuc.bat` 兩個腳本都支持兩個可以獨立使用的命令行參數。您可以分別使用，或者組合使用，以更改腳本的行為。

-  `/NORESTART` - 安裝完成後不重新啟動。
-  `/UNATTENDED` - 跳過所有要求用戶介入的提示，並且重新啟動 - 除非 `/NORESTART` 也存在於命令行參數中。

這些腳本都必須通過一個有管理員權限的命令行使用。

### 如果 wufuc v0.8.0.x 無法正常卸載，如何手動卸載

這一段文字只針對 wufuc 的 0.8.0.x 版本。該版本只開放下載了一小段時間，其他版本並沒有這個問題。

當時在這個版本里我用的方法有一個很嚴重的問題，會導致系統極度不穩定，例如用戶賬戶管理 (UAC) 會崩潰，啟動時或登出後屏幕全黑就剩一個小光標，是一駝一坨服務崩潰導致系統整體性能超低 - 然後**藍屏**。這一堆問題 (不幸地) 可能令您近乎無法卸載 wufuc。我對這些版本對您造成的潛在不便致以深刻的歉意。

#### 如何手動卸載wufuc v0.8.0.x：

1.  [以帶命令行的安全模式啟動計算機](https://support.microsoft.com/zh-cn/help/17419/windows-7-advanced-startup-options-safe-mode)。
2. 在命令行里輸入 `regedit` 然後回車。
3. 定位到鍵值 `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options`。
4. 展開子樹 `Image File Execution Options`。
5. 找到 `svchost.exe` 鍵值，右鍵之後然後**刪除**。
6. 重啟後，您應該可以正常登陸了。
7. 打開 “添加或刪除程序”，找到 wufuc 卸載器然後按照正常流程刪除即可。

## 贊助者

### [Advanced Installer](http://www.advancedinstaller.com/)

安裝包都是用 Advanced Installer 在[開源許可](http://www.advancedinstaller.com/free-license.html)下生成的。

Advanced Installer 直觀友好的界面使我能夠以最小的代價快速創建一個功能完整的安裝包。[還不快看看！](http://www.advancedinstaller.com/)

## 特別鳴謝

- Wen Jia Liu ([@wj32](https://github.com/wj32)) 的超強程序 [Process Hacker](https://github.com/processhacker2/processhacker) 在我開發 wufuc 的時候起到了至關重要的作用，還有他的 [`phnt`](https://github.com/processhacker2/processhacker/tree/master/phnt) 頭文件也很強的。
- Duncan Ogilvie ([@mrexodia](https://github.com/mrexodia)) 的 [`patternfind.cpp`](https://github.com/x64dbg/x64dbg/blob/development/src/dbg/patternfind.cpp) 算法，来自 [x64dbg](https://github.com/x64dbg/x64dbg)。
