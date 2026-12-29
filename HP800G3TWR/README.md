# HP800G3TWR 安裝說明

## 簡介
+ 主機名稱: HP EliteDesk 800 G3 Tower PC
+ CPU: Intel Core i7-7700 
+ RAM: 8GB
+ SSD: 500GB
+ HDD: 1TB
+ 進入BIOS按F10，選擇開機磁碟按F9。

## 主機清單
### USER
+ 安裝時先把使用者名稱設為「USER」，之後再改名字。
  + 「設定」＞「系統」＞「關於」＞「重新命名此電腦（進階）」，電腦名稱改為「HP800G3」。
  + 「左下角按下右鍵」>「電腦管理」>「本機使用者和群組」>「使用者」，使用者名稱改為「HP800」。
+ 電腦主機Serial Number: 4CE8460LS0
+ 2026-12-29重灌
+ RUSTDESK弄好。
  + 如果遇到不能安裝，運行以下「停用管理員核准模式.bat」:
  ```
  ::**************************************************************************
  ::   Name: 停用管理員核准模式.bat
  ::   Author: HsiupoYeh 
  ::   Version: v20260923a
  ::   Description: 自動修改 Windows 登錄檔以停用 UAC 管理員核准模式。
  ::                1. 自動提升至 Administrator 權限。
  ::                2. 修改 HKLM 系統機碼，將 EnableLUA 設為 0。
  ::                3. 停用後需要手動重新開機才能完整套用變更。
  ::                4. 【放置路徑與注意事項】：
  ::                   本檔案可放置於任意目錄執行，執行後會強制關閉系統管理員核准模式。
  ::**************************************************************************
  @echo off
  :: 自動取得管理員權限
  >nul 2>&1 "%SYSTEMROOT%\system32\cacls.exe" "%SYSTEMROOT%\system32\config\system"
  if '%errorlevel%' NEQ '0' (
      echo 正在要求系統管理員權限...
      goto UACPrompt
  ) else ( goto gotAdmin )
  :UACPrompt
      echo Set UAC = CreateObject^("Shell.Application"^) > "%temp%\getadmin.vbs"
      echo UAC.ShellExecute "%~s0", "", "", "runas", 1 >> "%temp%\getadmin.vbs"
      "%temp%\getadmin.vbs"
      exit /B
  :gotAdmin
      if exist "%temp%\getadmin.vbs" ( del "%temp%\getadmin.vbs" )
      pushd "%~dp0"
  
  :: -----------------------------------------
  :: 核心：修改登錄檔（停用管理員核准模式）
  :: -----------------------------------------
  echo 正在停用「所有系統管理員均以管理員核准模式執行」...
  reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v "EnableLUA" /t REG_DWORD /d 0 /f
  
  echo.
  echo ===================================================
  echo  設定已完成！請【手動重新開機】以套用變更。
  echo ===================================================
  echo.
  pause
  ```  
  + 基本上去改好「RustDesk.toml」等等相關檔案並覆蓋到目錄中，重新啟動就好了。 
  + 修改「設定>一般」:
    + 「啟動時檢查更新」取消勾選。這會修改%AppData%\RustDesk\config\RustDesk_local.toml檔案。會增加一個「enable-check-update = 'N'」的文字。
  + 修改「設定>安全」:
    + 「允許遠端使用者更改設定」勾選，連接埠保持預設不修改。這會修改%AppData%\RustDesk\config\RustDesk2.toml檔案。會增加一個「allow-remote-config-modification = 'Y'」的文字。
    + 「啟用IP直接存取」勾選，連接埠保持預設不修改。這會修改%AppData%\RustDesk\config\RustDesk2.toml檔案。會增加一個「direct-server =14 'Y'」的文字。
  + 修改「設定>網路」:
    + 「ID伺服器」填「140.115.21.20」。這會修改%AppData%\RustDesk\config\RustDesk.toml檔案。這會修改%AppData%\RustDesk\config\RustDesk2.toml檔案。這會修改C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\RustDesk\config\RustDesk2.toml檔案。
+ 安裝「R2MS_Lite遠端資訊伺服器」。
  + 把檔案放到正確資料夾中。
  + 改好「Sync_RustDesk_ID_v20260923a.bat」中的「set "CUSTOM_ID=R2MS_Lite_S006"」。
  + 運行「Install_Sync_RustDesk_ID_Task.bat」，再去工作排程器查詢有沒有出現排程，記得按重新整理。
  + 如果有運行成功可以登入FTP或者從網頁查詢ID。
  + REF: https://github.com/cgrgncu/Windows_Install/blob/main/NUC15CRHC5/R2MS_Lite_Info_Server.md
＋ 都安裝好之後，相關硬體貼上標籤。
  + 主機上方貼上標籤貼紙「HP800G3」。


## 安裝步驟
### 安裝用USB製作
+ 使用工具: rufus-4.5.exe
  + 下載網址 https://rufus.ie/zh_TW/
  + 使用標準版即可，若有詢問是否要檢查線上更新可略過。
+ Wondows ISO: SW_DVD9_Win_Pro_10_22H2.19_64BIT_ChnTrad_Pro_Ent_EDU_N_MLF_X23-74684.ISO
  + Win 10 22H2
  + 使用autounattend.xml
    + REF: https://github.com/memstechtips/UnattendedWinstall
    + REF2: https://schneegans.de/windows/unattend-generator/
+ ASUS驅動包: 
  + 網址: https://www.asus.com/tw/displays-desktops/nucs/nuc-mini-pcs/asus-nuc-15-pro/helpdesk_download?model2Name=ASUS-NUC-15-Pro-Mini-PC-NUC15CRH
    + 安裝檔名稱: NUC15CR_RPL-R_Driver_INF_Pack_ww45-2025.zip
+ INTEL網路卡驅動:
  + 網址: https://www.intel.com.tw/content/www/tw/zh/download/727998/intel-network-adapter-driver-for-microsoft-windows-11.html
    + 安裝檔名稱: Wired_driver_31.2.2_x64.zip
+ INTEL Thunderbolt 驅動:
  + DELL封裝的 Intel-Thunderbolt-Controller-Driver:
    + _TBTC4_WIN_1.41.1335.0_A14_02
    + 來源: https://www.dell.com/support/home/zh-tw/drivers/driversdetails?driverid=tbtc4
    + 檔案名稱: Intel-Thunderbolt-Controller-Driver_TBTC4_WIN_1.41.1335.0_A14_02.exe    

### 離線安裝
+ 安裝專業版
+ 不要連接網路
+ 隱私權關閉

### 停止WINDOWS更新
+ 用REG檔案暫停更新直到2100年

### 安裝驅動
+ 必須使用管理員身分執行BATCH檔。
+ 安裝完重新開機
+ 安裝網路卡驅動。
+ 安裝完重新開機
+ 安裝Thunderbolt驅動
+ 安裝完重新開機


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
+ 安裝「VirtualBox6.1」。(非必要)
+ 安裝「office 2016」。(非必要)

### 設定BIOS
+ 「Power > After Power Failure」 = 「Last State」

### 連接網路後開始部分設定
