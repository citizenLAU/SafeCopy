# SafeCopy · 给摄影师的拷卡工具

**简体中文** · [繁體中文](README.zh-Hant.md) · [English](README.en.md) · [Español](README.es.md)

**免费，无需注册** · [Mac 正式版](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.2) · [Windows 测试版](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.1-win-beta.1)

## Mac 正式版

仅适用于 Apple 芯片 Mac · 已通过 Apple 公证 · [更新说明](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.2)

| 你的 Mac | 推荐版本 | 下载 |
| --- | --- | --- |
| **macOS 26 及以上** | **1.1.2（12）** | [**DMG**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.2/SafeCopy-1.1.2-arm64.dmg) · [ZIP](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.2/SafeCopy-1.1.2-arm64.zip) |
| macOS 12–15 | 1.1.0（10） | [**DMG**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.dmg) · [ZIP](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.zip) |

顶部「拷卡、素材库、报告」和「依次、并行」的选中项统一为暖橙色，深色和浅色主题都保留 Mac 原生外观。

想看清长文件名或校验进度，在「显示」里放大就行。顶部导航保持原来的大小，「依次」「并行」和校验算法按钮会跟着内容一起缩放，始终保持 Mac 原生样式。

## Windows 测试版 · 1.1.1 Beta 1

**Windows 10 / 11 · x64 (Intel / AMD)**

[**安装版 EXE**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.1-win-beta.1/SafeCopy-1.1.1-win-x64-beta-Setup.exe) · [**免安装 ZIP**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.1-win-beta.1/SafeCopy-1.1.1-win-x64-beta-portable.zip) · [测试说明](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.1-win-beta.1)

> Windows 版尚未签名，已在 Wine 环境测试，仍待 Windows 真机验证。请先用已有备份的素材试用，保留原卡。

<details>
<summary>预览 Windows 工作区</summary>

![预览 Windows 工作区](images/windows/1.1.1-beta.1/workspace.png)

</details>

_下方功能截图来自 Mac 正式版。_

## 这张卡可以格了吗？

收工的时候，最难回答的就是这句话。尤其是电脑上明明已经显示「拷贝完成」了。

我之前做测试时，特意把副本里的一个字节改掉。文件名没变，大小也没变。光看 Finder，我根本看不出来。拍了一整天，我也不可能把每条片子再看两遍。

这就是我做 SafeCopy 的原因。**看下面第一行。蓝色的拷贝到了 100%，绿色的校验才到 58%。这时候，我会把卡留着。**

![SafeCopy 两卡双备份，四项任务并行。第一项已拷贝 100%，校验进行到 58%。](images/1.1.0/zh-Hans/copy.png)

SafeCopy 会读回备份里的文件，逐个跟源文件的校验值比对。刚才改过一个字节的副本，三种算法复查时都发现了差异。

图里同一张 A003 卡，第一份写进了 RAID，第三行还有一份在往 SSD 里拷。收卡前，我会等两份都校验通过。

<details>
<summary><b>展开看单个文件的进度</b>　哪条已经验过，哪条还在等？</summary>

图里的 A003C0048.MXF 已经校验通过，下一条 0049 正在校验，0050 刚刚拷完。点开任务就能看到，不用对着两个 Finder 窗口猜。

![同一任务中文件逐个从已拷贝变成已校验](images/1.1.0/zh-Hans/verify.png)

</details>

## 我不想守着八张卡，一张拷完再换下一张

我做自媒体，拍完经常带回来一堆 SD 卡。单张卡读得慢，接到一块快很多的固态硬盘上，盘还有余力，人却得坐在那儿等。

所以我把操作做得很简单。**左边放卡，右边放盘，中间自动排好任务。** 不用找「多拷多」的开关。

| 今天怎么拍的 | 左边放什么 | 右边放什么 | 中间会出现 |
| --- | --- | --- | --- |
| 三个机位，素材汇到一起 | 3 张卡 | 1 块盘 | 3 项任务 |
| 一份带走，一份留底 | 1 张卡 | 2 块盘 | 2 项任务 |
| 两个机位都要双备份 | 2 张卡 | 2 块盘 | 4 项任务 |
| 我自己试过的一次 | 8 张卡 | 2 块盘 | **16 项任务** |

读卡器、接口和目标盘还有余量时，可以选「并行」。如果几张卡共用一个扩展坞，或者目标盘已经写满带宽，选「依次」也很合适。任务数表示要做几份拷贝，实际速度取决于设备。

**每项任务都可以单独选「拷贝范围」。** 我的存档盘选「全部文件」，保留相机目录和附属文件。另一块盘给剪辑师，按需要选视频和音频。只拷了选中的类型，就别把这份当作整卡备份。

遇到能识别出机型的卡，可以按机型看照片和视频数量，也可以用机型给备份文件夹命名。认不出机型也照常拷贝和校验。

## 「上次拍日出那个镜头，还能找出来吗？」

最怕剪辑问完这句，面前刚好摆着十几块长得一样的硬盘。

现在我会先打开 **素材库**，搜备注里的「海岸日出」。下面这条 A002C0001.MXF 存在 **D12**，右边还能看到另一份在 D11。挑好要用的镜头，加入「待取回」，再去拿对应的盘。

![离线素材库显示 D12 上的海岸日出素材、另一份副本和三条待取回记录](images/1.1.0/zh-Hans/library.png)

旧项目也能用。接上硬盘扫描一次已有文件夹，或导入 SafeCopy 的 JSON 报告。之后拔掉硬盘，照样能按文件名、机型、路径、盘号或备注查位置。取回原片时再接盘，拷回后还会校验。

## 线松了，拷到一半怎么办？

接回原卡和原盘，点「检查并恢复」。已经拷完、内容一致的文件会跳过，没拷完的单个文件从头拷，最后再校验。整批任务不用从第一条重新来。

续传时，SafeCopy 会记录自己创建的临时文件。哪怕中途又强退了一次，继续任务时也更容易认出并清理自己留下的空文件。无法确认归属的文件，SafeCopy 会留在原处。

![重新打开 SafeCopy 后，可检查上次意外中断的四项任务并恢复](images/1.1.0/zh-Hans/recovery.png)

**交完盘，过一阵子想再检查一次也可以。** 如果本地报告保留了完整校验记录，只接备份盘就能「重新验证备份」。发现文件缺失或内容不一致，接回原素材，符合条件的文件可以单独补拷。已有的异常副本会保留。

<details>
<summary><b>展开看报告</b>　交盘的时候能给对方什么？</summary>

按日期找到任务，勾选后导出 HTML 或 JSON。交接的人可以查到备份路径和校验结果。下图是浅色界面。

![浅色报告页，按日期查看任务和导出报告](images/1.1.0/zh-Hans/reports.png)

报告可选用 iCloud 同步，素材库目录也可以单独备份。这两项都不含原片。

</details>

## 校验算法怎么选？

| 你在做什么 | 我会选 | 原因 |
| --- | --- | --- |
| 第一次用，或想把校验值交给别人复核 | **SHA-256** | 默认选项，Mac 自带的工具也能复核 |
| 之前的项目一直用 XXH64 | **XXH64** | 能和之前留存的 XXH64 校验值逐项比对 |
| 新项目，想降低校验计算的开销 | **XXH3-64** | 新一代 xxHash，适合快速检查文件拷贝是否一致 |

在「拷卡」页点当前算法，选一次，新任务就沿用这项设置。复查旧任务时，SafeCopy 仍用当时的算法。两种 xxHash 的校验值不能混用。如果速度卡在读卡器或硬盘上，换算法也未必会更快。

## 手边没卡，也可以先试一遍

1. **Mac** 打开对应的 DMG，把 SafeCopy 拖到「应用程序」。**Windows** 运行安装版，或完整解压 ZIP 后打开 SafeCopy.exe。
2. 点「拷卡引导」，拿示例素材试一次两卡双备份。练习不会改动你的真卡。
3. 去「素材库」找回一条镜头，再到「报告」看它当时拷去了哪块盘。

**在 Mac 上更新** 等拷贝和校验都结束，退出 SafeCopy，再用对应的 DMG 替换原应用。用 macOS 12–15 的朋友，已经装了 1.1.0（10）就可以继续用。通过 [Mac App Store](https://apps.apple.com/app/id6834344181) 安装的用户请在商店更新，两种渠道的本地记录可能分开存放。

[使用帮助](https://citizenlau.github.io/safecopy-support/support/) · [反馈问题](https://github.com/citizenLAU/safecopy-support/issues) · [隐私政策](https://citizenlau.github.io/safecopy-support/privacy/)

截图使用示例素材，图中速度仅用于演示。这个仓库用来发布安装包和更新说明。想收到新版通知，可以点 **Watch → Custom → Releases**。
