# Ambientype 境流輸入法

<p align="center">
  <br>
  <i>會看整句話選字的注音輸入法，有 Windows 版和 Mac 版。</i>
  <br>
  <br>
  <a href="https://ambientype.com">
    <img src="https://img.shields.io/badge/Website-ambientype.com-black?style=for-the-badge&logo=google-chrome" alt="官方網站">
  </a>
  <a href="https://dl.ambientype.com/ambientype_0.5.0_x64-setup.exe">
    <img src="https://img.shields.io/badge/Windows-v0.5.0_beta-0078D4?style=for-the-badge&logo=windows" alt="下載 Windows 版 0.5.0">
  </a>
  <a href="https://dl.ambientype.com/Ambientype-0.5.0.pkg">
    <img src="https://img.shields.io/badge/Mac-v0.5.0_beta-555555?style=for-the-badge&logo=apple" alt="下載 Mac 版 0.5.0">
  </a>
</p>

這裡是境流輸入法的官方社群，用來發佈新版本、回報問題和討論。

> **注意：** 境流是閉源專案，這裡不會有原始碼。

## 特色

* **看整句選字**：把整句打完再送出，前面選錯的字，有機會在打到後面時自動改過來。你自己選的字不會再被改掉。
* **輸入建議**：還沒打完就會列出可能的詞。按 Tab 再選，不想用就繼續打字。
* **支援 Dvorak**：系統鍵盤是 Dvorak 也能直接打注音，不用切回 QWERTY。
* **標點好打**：頓號「、」和引號「」各有一個鍵；按住 Shift 打標點後，可以換成同類的標點；其他符號按 `` ` `` 先選分類，再從清單選。
* **照習慣調整**：清單可以直排或橫排，也能改大小和顏色；可以選預設中文或英文、用哪一邊的 Shift 切換。
* **在你的電腦上運算**：語言模型和詞庫都裝在電腦裡，沒有網路也能用，不需要帳號。

## 下載與安裝

### Windows

系統需求：Windows 11，64 位元。

1. [下載 0.5.0 安裝檔](https://dl.ambientype.com/ambientype_0.5.0_x64-setup.exe)（86 MB），執行後照畫面安裝。
2. 把要打字的程式關掉重開。
3. 按 `Win` + `Space` 切換到境流。

從舊版升級時直接安裝即可，設定和個人詞都會保留。

安裝檔目前沒有數位簽章，Windows 會跳出警告。如果電腦開了「智慧型應用程式控制」，安裝檔會直接被擋下來。

### Mac

系統需求：macOS 14 以上，Apple 晶片（M1 或更新）。

1. [下載 0.5.0 安裝檔](https://dl.ambientype.com/Ambientype-0.5.0.pkg)（112 MB）並打開。安裝檔目前沒有數位簽章，第一次會被 macOS 擋下來：到「系統設定」的「隱私權與安全性」，往下捲，按「強制打開」。
2. 照畫面安裝，不需要管理員密碼。
3. 到「系統設定」的「鍵盤」，在「輸入方式」按「編輯…」，再按左下角的「＋」，從「繁體中文」加入「境流輸入法」。清單裡看不到的話，先登出再登入。
4. 鍵盤配置預設是 Dvorak。如果你用 QWERTY，切換到境流後，從選單列的輸入法選單打開「設定…」來改。

要移除時，先在「輸入方式」刪掉境流，再到 Finder 按 `Shift` + `⌘` + `G`，前往 `~/Library/Input Methods`，刪除 `Ambientype.app`。設定和個人詞會留在 `~/Library/Application Support/ambientype`。

### 核對檔案

每一版的 SHA-256 都列在 [Releases](../../releases)，可以用來核對檔案。

## 連結

* [官方網站](https://ambientype.com)
* [更新日誌](https://ambientype.com/changelog)
* [所有版本](../../releases)

## 回報與討論

* **遇到問題**：先看看[現有的 Issues](../../issues)，沒有的話再[開一個新的](../../issues/new)。請附上境流的版本、Windows 或 macOS 的版本，以及發生問題的程式名稱。
* **想要新功能**：到[討論區](../../discussions/categories/ideas)告訴我們。
* **使用上的疑問或閒聊**：也歡迎到 [Discussions](../../discussions)。

## 隱私

你打的字只在你的電腦上處理，不會上傳。輸入法會在這台電腦上記住你修正過的選字，你可以查看、刪除，或設定成不要記。詳細說明請看[隱私權政策](https://ambientype.com/privacy)。

---

<p align="center">
  <sub>© 2026 Ambientype Project. All rights reserved.</sub><br>
  <sub>語言模型與詞庫來自<a href="https://github.com/Nanako0129/BopoMola">善解（BopoMola）</a></sub>
</p>
