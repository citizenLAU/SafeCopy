# SafeCopy · 給攝影師的記憶卡備份工具

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [Español](README.es.md)

**免費，免註冊** · [Mac 正式版](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.2) · [Windows 測試版](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.1-win-beta.1)

## Mac 正式版

僅適用於配備 Apple 晶片的 Mac · 已通過 Apple 公證 · [更新說明](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.2)

| 你的 Mac | 建議版本 | 下載 |
| --- | --- | --- |
| **macOS 26 或以上版本** | **1.1.2（12）** | [**DMG**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.2/SafeCopy-1.1.2-arm64.dmg) · [ZIP](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.2/SafeCopy-1.1.2-arm64.zip) |
| macOS 12–15 | 1.1.0（10） | [**DMG**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.dmg) · [ZIP](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.zip) |

頂端的「拷貝、素材庫、報告」與「依次、並行」選取時都會顯示暖橘色，深色與淺色主題均保留 Mac 原生外觀。

想看清楚長檔名和驗證進度，可以在「顯示」選單中放大畫面。頂端導覽列維持原本的大小，「依次」「並行」和驗證演算法按鈕會跟著內容一起縮放，全程使用 Mac 原生控制項。

## Windows 測試版 · 1.1.1 Beta 1

**Windows 10 / 11 · x64 (Intel / AMD)**

[**安裝版 EXE**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.1-win-beta.1/SafeCopy-1.1.1-win-x64-beta-Setup.exe) · [**免安裝 ZIP**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.1-win-beta.1/SafeCopy-1.1.1-win-x64-beta-portable.zip) · [測試說明](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.1-win-beta.1)

> Windows 版尚未簽署，已在 Wine 環境測試，仍待 Windows 實機驗證。請先用已有備份的素材試用，保留原卡。

<details>
<summary>預覽 Windows 工作區</summary>

![預覽 Windows 工作區](images/windows/1.1.1-beta.1/workspace.png)

</details>

_下方功能截圖來自 Mac 正式版。_

## 這張卡可以格式化了嗎？

收工前，兩顆硬碟裡的檔案看起來都在，大小也一樣。拍了一整天，總不可能把每段影片再看兩遍。那要怎麼確認兩份備份都跟原檔一樣？

這就是我做 SafeCopy 的原因。**看第一列，藍色的拷貝已經到 100%，綠色的驗證才到 58%。這時候，我會先把卡留著。**

![兩張卡各備份到兩顆硬碟，四項任務並行，第一項正在驗證](images/1.1.0/zh-Hant/copy.png)

SafeCopy 會讀取原檔和每一份副本，逐一比對驗證值。圖裡的 A003 還有一份要拷到 SSD。處理原卡前，記得確認每個目的地都已通過驗證。

<details>
<summary><b>展開看每個檔案的進度</b></summary>

A003C0048.MXF 已通過驗證，下一個檔案 0049 還在驗證，0050 則剛拷完。

![同一項任務中，各個檔案的拷貝與驗證進度](images/1.1.0/zh-Hant/verify.png)

</details>

## 左邊選卡，右邊選硬碟，中間自動排好任務

我常用 SD 卡拍攝。單張卡讀得慢，SSD 卻還有餘裕，所以我想讓好幾張卡一起拷，每份副本也都照樣驗證。

| 拍攝需求 | 左邊 | 右邊 | 任務數 |
| --- | --- | --- | --- |
| 三個機位的素材集中存放 | 3 張卡 | 1 顆硬碟 | 3 |
| 一份帶走，一份留底 | 1 張卡 | 2 顆硬碟 | 2 |
| 兩個機位各做雙備份 | 2 張卡 | 2 顆硬碟 | 4 |
| 我自己試過的組合 | 8 張卡 | 2 顆硬碟 | **16** |

讀卡機、連接埠和硬碟還有餘裕，就選「並行」。如果多張卡共用的擴充座或硬碟已經滿載，可以改選「依次」。任務數代表要做幾份拷貝，實際速度取決於設備。

**每項任務都可以分別選擇拷貝內容。** 存檔用的硬碟選「全部檔案」，保留相機目錄和附屬檔案。交給剪輯師的那顆可以只拷影片和音訊。只選部分類型的副本不能當作整卡備份。

## 「上次拍日出的那個鏡頭，放在哪顆硬碟？」

打開「素材庫」，搜尋備註裡的「海岸日出」。下圖的 A002C0001.MXF 存在 **D12**，右邊還能看到另一份在 D11。先把想要的鏡頭加入「待取回」，再接上對應的硬碟，取回原檔並驗證。

![硬碟離線時，素材庫仍會顯示檔案位置和待取回清單](images/1.1.0/zh-Hant/library.png)

舊專案也能用。接上硬碟掃描一次資料夾，或匯入 SafeCopy 的 JSON 報告。之後拔掉硬碟，照樣能用檔名、機型、路徑、硬碟編號或備註搜尋。

## 拷到一半，線鬆了怎麼辦？

接回原卡和原硬碟，點「檢查並恢復」。內容一致的檔案會跳過，沒拷完的檔案會從頭拷，最後再逐一驗證。

SafeCopy 會在續傳時記錄自己建立的暫存檔。萬一恢復途中又強制結束 App，下次繼續任務時就更容易辨認並清理自己留下的空檔案。無法確認來源的檔案會留在原處。

![重新開啟 SafeCopy 後，檢查並恢復中斷的任務](images/1.1.0/zh-Hant/recovery.png)

**過一陣子還能再檢查。** 只要本機報告保留完整的驗證紀錄，接上備份硬碟就能「重新驗證備份」。發現檔案遺失或損壞時，接回原始素材，符合條件的檔案可以「單獨補拷」。損壞的副本會另外保留。

<details>
<summary><b>交接素材時，可以附上什麼？</b></summary>

按日期找到任務，勾選後匯出 HTML 或 JSON 報告，讓接手的人查到備份位置和驗證結果。

![淺色介面中的報告頁面，可按日期挑選任務並匯出](images/1.1.0/zh-Hant/reports.png)

報告可選用 iCloud 同步，素材庫目錄也能另外備份。兩者都不含原始素材。

</details>

## 驗證演算法怎麼選？

第一次用或長期存檔，保留預設的 **SHA-256** 就好。舊專案用 **XXH64**，沿用它就能跟之前的紀錄比對。新專案也可以試試較新的 **XXH3-64**。兩種 xxHash 的驗證值不能混用，速度也會受讀卡機和硬碟影響。

在「拷貝」頁點一下演算法名稱，新任務會記住你的選擇。重新驗證舊任務時，仍沿用當時的演算法。

## 手邊沒卡，也能先試一遍

1. **Mac** 打開對應的 DMG，將 SafeCopy 拖到「應用程式」。**Windows** 執行安裝程式，或完整解壓縮 ZIP 後開啟 SafeCopy.exe。
2. 點「拷貝引導」，用範例素材練習拷貝和驗證。練習不會讀寫你的素材。
3. 到「素材庫」找一個鏡頭，再到「報告」看看當時拷到了哪裡。

**在 Mac 上更新** 等拷貝和驗證完成後，結束 SafeCopy，再用適合系統的 DMG 取代原本的 App。使用 macOS 12–15 的朋友可以繼續用 1.1.0（10）。從 [Mac App Store](https://apps.apple.com/app/id6834344181) 安裝的使用者請透過商店更新，兩種版本的本機紀錄可能分開存放。

[使用說明](https://citizenlau.github.io/safecopy-support/support/) · [回報問題](https://github.com/citizenLAU/safecopy-support/issues) · [隱私權政策](https://citizenlau.github.io/safecopy-support/privacy/)

畫面採用範例素材，圖中速度僅供示範。這個儲存庫用來發布安裝檔和更新說明。想收到新版通知，可以選 **Watch → Custom → Releases**。
