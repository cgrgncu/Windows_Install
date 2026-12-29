# Win10_64_CHT_START 安裝說明
+ 虛擬機中的安裝
+ 更新日期: 2026-12-29

## 簡介
+ 虛擬機軟體: Oracle VM VirtualBox v6.1.38
+ 新增:
  + 名稱: Win10_64_CHT_START
  + 機器資料夾: (用預設)
  + 類型: MicroSoft Windows
  + 版本: Windows 10(64-bit)
  + 記憶體大小: 4096[MB]
  + 立即建立虛擬硬碟，選VDI，選動態分配，選100[GB]。
+ 設定:
  + 系統>處理器>數量: 2

## 安裝步驟
### 離線安裝
+ 安裝企業版:
  + 啟動後選擇ISO檔案: SW_DVD9_Win_Pro_10_22H2.19_64BIT_ChnTrad_Pro_Ent_EDU_N_MLF_X23-74684_for_VM.iso
  + 使用者名稱: USER
  + 無密碼
+ 不要連接網路
+ 隱私權關閉

### 停止WINDOWS更新
+ 用REG檔案暫停更新直到2100年

### 安裝Guest Additions
+ 安裝好要重開機。
+ 重開機後設定:
  + 共用剪貼簿: 雙向
  + 拖放: 雙向

### 手動優化WINDOWS
+ 確認暫停更新
+ 確認時間同步(如果失敗就改伺服器)
+ 設定>裝置>自動播放>關閉
+ 設定>系統>電源與睡眠>永不
+ 工作列>右鍵>關閉新聞等不要的功能
  + Microsoft Store取消釘選
+ 資料夾>資料夾選項>關閉隱私
+ 資料夾>資料夾選項>顯示副檔名
+ Edge>設定>隱私權>網址列與搜尋>GoogleTW(google.com.tw)(https://www.google.com.tw/search?q=%s)
+ 安裝「Chrome」。釘選到工作列。有網路再裝。
+ 安裝「Notepad++」。釘選到工作列。關閉自動更新。
+ 小畫家釘選到工作列。
+ 小算盤釘選到工作列。
+ 工作排程器釘選到工作列。
+ 安裝snippingtool，並釘選到工作列。
+ 家用版開啟gpedit功能。用管理員身分執行。
+ 啟用舊版Windows相片檢視器。

### 匯出一個初始但未完成的版本
+ 匯出前記得把ISO掛載移除。
+ 匯出格式: OVF 1.0
+ MAC位址原則: 刪除
+ 輸出檔名: Win10_64_CHT_START.ova

