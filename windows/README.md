# Louisa Wi-Fi for Windows（開發中）

Mac 版 [Louisa Wi-Fi](../README.md) 的 Windows 移植：走進路易莎，Windows 筆電自動連上 Wi-Fi。門市資料與 Mac 版共用 [`data/stores.json`](../data/stores.json)，程式在 [`src/`](src/)，測試在 [`tests/`](tests/)。

需要 Windows 10 2004（build 19041）或更新版本。

## 功能

與 Mac 版相近：自動連線、附近門市與依城市選店、搜尋門市、輸入店內公告的密碼、連線統計、登入時開啟、命令列與自動更新。

- **系統匣圖示**：左鍵或右鍵都會開啟選單。圖示為彩色表示已連上路易莎，有橘點表示連線中，灰色表示未連上。要隱藏圖示，可把它拖進工作列的 ^ 溢位區，程式仍會在背景自動連線。
- **選單**：有定位時列出附近 6 家門市，並可「用密碼連線」最近一家；沒有定位時可「連線到最近的門市」。另有「所有門市」（依城市分組）、「搜尋門市…」、「連線統計…」，以及「自動連線」、「用定位找新門市」、「只顯示連過的門市」、「登入時開啟」四個開關。
- **搜尋門市**：開啟後可直接打字，↑／↓ 選擇，Enter 自動嘗試，Esc 關閉。搜尋框空白時，先列出附近 5 家門市，再列出連過的門市（由近到遠）。
- **沒有密碼資料的門市**：官網沒有電話的門市沒有候選密碼；沒連過時，點它會直接開啟「輸入密碼…」，與 Mac 版相同。
- **連線統計**：每日方格圖，點格子（或用方向鍵：↑↓ 一天、←→ 一週）可看當天的門市與時數，再點一次取消；滑鼠移過格子會顯示當天時數。下方可切換門市、月份（直條圖）、年份。按 Esc 關閉。
- **Wi-Fi 名稱**：自動連 `LouisaCoffee`、`Louisa`、`Louisa Coffee` 與連過的基地台；名稱像路易莎的（如 `LouisaCoffee879`）先通知再嘗試。詳見下方「自動連線怎麼運作」。

## 安裝

從 [Releases](https://github.com/LIAN26880912/projLouisaWIFI/releases/latest) 下載 `LouisaWiFi-windows-x64.zip`（ARM 電腦請用 `-arm64`）。解壓縮到例如 `%LOCALAPPDATA%\Programs\LouisaWiFi\`，再執行 `LouisaWiFi.exe`，不需另外安裝 .NET。

目前沒有程式碼簽章。第一次執行若出現 SmartScreen，請按「其他資訊」→「仍要執行」。

### 從原始碼安裝或更新

需要 .NET 10 SDK。在 repo 根目錄執行；已在執行時，先從系統匣 ☕ 選「結束」：

```powershell
$env:ARCHS = "x64"   # ARM 電腦改成 arm64
powershell -ExecutionPolicy Bypass -File windows\build.ps1
$dir = "$env:LOCALAPPDATA\Programs\LouisaWiFi"
New-Item -ItemType Directory -Force $dir | Out-Null
if (Test-Path "$dir\LouisaWiFi.exe") { Copy-Item "$dir\LouisaWiFi.exe" "$dir\LouisaWiFi.old.exe" -Force }
Copy-Item "windows\build\$env:ARCHS\LouisaWiFi.exe" $dir -Force
Start-Process "$dir\LouisaWiFi.exe"
```

設定與連線紀錄在 `%LOCALAPPDATA%\LouisaWiFi\`，替換 exe 不會影響。請固定使用同一個位置，否則「登入時開啟」會失效。新版有問題時，先選「結束」，再把 `LouisaWiFi.old.exe` 複製回 `LouisaWiFi.exe`。

## 自動連線怎麼運作

「自動連線」預設開啟，可從選單關閉，設定會保留。這是 App 自己的功能，只有 App 在執行時才會運作，與 Windows「已知網路」中的「在範圍內時自動連線」無關。

先決定連哪個網路（由上往下，找到就停）：

- **常見名稱**：`LouisaCoffee`、`Louisa`、`Louisa Coffee`，自動嘗試訊號最強的一個。
- **連過的基地台**：門市自己取名的 Wi-Fi（例如 `Suipingyuan`），只要成功連過一次就會記住，之後自動嘗試，只用該門市的密碼。
- **名稱像路易莎**：例如 `LouisaCoffee879`、`Louisa-Guest` 或含「路易莎」的名稱。自動連線只會通知一次，點通知才嘗試。
- **都沒有**：每次離線只通知一次，點通知可搜尋門市；背景仍每 15 秒重新檢查。

再決定試哪些密碼：

1. 優先辨識已連過的基地台。
2. 要找新門市時，依「用定位找新門市」開關（預設關閉）：
   - **關閉**：不使用 Windows 定位。
   - **開啟**：只採用最近 5 分鐘內、誤差小於 500 公尺的位置（手機熱點常讓 Windows 回報剛好 500 公尺、位置錯誤的結果，會被排除），先依序嘗試 5 公里內最近的 3 家門市。
   - 不論開關，接著都會嘗試連線統計中最近去過的 3 家與累計時間最長的 3 家門市（重複的只試一次）。
3. 都失敗，或根本沒有可嘗試的門市時，會跳出通知請你手動選店，並對同一基地台暫停自動連線 10 分鐘，與 Mac 版相同。點通知會開啟「搜尋門市」；從選單選門市或「連線到最近的門市」也會忽略暫停。手動選店失敗時，點通知同樣會開啟「搜尋門市」。

門市的 Wi-Fi 名稱不常見時，可在「搜尋門市」視窗下方填入「Wi-Fi 名稱（選填）」，連上後就會記住該基地台。

App 開啟前已手動連上路易莎、但這個基地台還沒學過時，會顯示「尚未辨識門市」並通知一次。點通知、點選單最上方的「尚未辨識門市」狀態列，或從選單／搜尋門市選店，即可指定所在門市：不會重新連線，只把目前的基地台記成該店，之後會自動辨識；因為不知道當時用的密碼，下次自動連線會依序嘗試該店的所有密碼。選錯店時，之後用正確門市的密碼成功連線就會自動更正。「連線到最近的門市」在附近找不到路易莎 Wi-Fi 時，會直接開啟「搜尋門市」。

自動連線不會切換正在使用的 Wi-Fi，也不會切換已可上網的連線。若 Windows 正在連線其他網路（例如手機熱點），App 不會擅自中斷，也不會在這時掃描。如果連線超過約 10 秒仍未完成，App 會跳出通知；點通知才會中斷它（或換掉剛連上的那個網路），改連路易莎。Windows 在連線初期不提供網路名稱，這時通知會顯示「Wi-Fi 網路」。手動選店則與 Mac 版相同：會換掉目前的其他 Wi-Fi（包括正在連線中的），只有透過有線網路等非 Wi-Fi 連線上網時才會保留。「連線到最近的門市」不論開關都會使用定位。

本程式會改寫 Windows 中路易莎 Wi-Fi（例如 `LouisaCoffee`）的設定檔，寫入要嘗試的門市密碼；連線失敗時會還原原本的設定。程式不會變更 Windows 的「在範圍內時自動連線」：既有設定檔維持原本的選擇，新建立的設定檔則不勾選。因此 App 未執行時，Windows 預設不會自行連上路易莎；若你想讓 Windows 自動連線，請在 Windows 設定中自行勾選。

請只在你有權使用的網路上測試。

## 定位權限

較新的 Windows 在定位未獲授權時，會同時禁止掃描與讀取 Wi-Fi 基地台，自動連線因此找不到路易莎 Wi-Fi。

App 平常只讀取 Windows 的隱私設定，不會主動向 Windows 要求定位；只有在需要位置時才會要求：開啟「用定位找新門市」時的自動連線、「連線到最近的門市」（含命令列 `nearest`），以及點「Windows 正在連線其他網路」的通知。

Windows 會把讀取 Wi-Fi 基地台（BSSID）也記成一次位置存取，所以設定中「最近的活動」會出現本程式。已連上並辨識出門市，或連著其他 Wi-Fi（例如家裡或手機熱點）時，App 不再定期讀取，只在 Windows 通知網路變動、睡眠或喚醒，或你操作選單時才重新確認；未連上 Wi-Fi、正在連線或尚未辨識門市時，仍每 15 秒檢查一次。

權限不足時，每次開啟只通知一次，點通知可開啟權限設定；選單中需要掃描 Wi-Fi 的項目（「連線到最近的門市」、門市清單、「搜尋門市…」）會變成灰色，點了會再通知一次，不會開始連線。也可以隨時從選單「定位權限設定…」調整。

- **已授權，但離線或暫時無法定位**：仍可使用已學習的基地台。
- **未授權**：手動選店時會嘗試不指定基地台連線。能否成功取決於 Windows 與網卡，而且無法記住基地台。

Windows 筆電大多沒有 GPS，離線時的位置主要靠附近的 Wi-Fi 推算，在陌生地點可能不準（例如連著手機熱點時被定位到別處）。因此第一次去某家店，偶爾需要手動選一次；選過之後就會記住。

## 命令列

同一使用者只會執行一個實例。再次執行時，指令會轉交給已在執行的程式，結果以系統通知顯示：

```powershell
LouisaWiFi.exe --nearest            # 連線到最近的門市（忽略自動連線的暫停）
LouisaWiFi.exe --connect 金城延和   # 連線到指定門市，可省略「門市」
LouisaWiFi.exe --stats              # 開啟連線統計
LouisaWiFi.exe --update             # 檢查更新；已知有新版時直接更新
LouisaWiFi.exe --show               # 顯示目前狀態
```

「登入時開啟」只在直接執行 `LouisaWiFi.exe` 時可用（會寫入目前使用者的「啟動」項目）。移動 exe 之後，請重新勾選。

## 自動更新

發佈版會在啟動 30 秒後檢查一次最新的 release，之後每 6 小時再檢查一次。有新版時會通知你，從選單最上方選「更新到 X」即可；也可以選「檢查更新」手動檢查。

下載的檔案會以 GitHub 提供的 SHA-256 驗證，並確認版本，替換後自動重新啟動。新版若無法啟動，會還原為原本的版本。

- 程式放在無法寫入的位置（例如 Program Files）時，只會開啟下載頁，不會要求系統管理員權限。
- 開發中的建置只在手動選「檢查更新」時檢查，也不會替換自己。

## 資料與記錄

設定與資料都放在 `%LOCALAPPDATA%\LouisaWiFi\`：

| 檔案 | 內容 |
|---|---|
| `learned.json` | 已學習的基地台 |
| `usage.json` | 連線統計，格式與 Mac 版相同（連上路易莎 Wi-Fi 時每分鐘累計） |
| `LouisaWiFi.log` | 程式記錄：狀態變化、嘗試了哪些門市與結果 |

- 手動輸入的密碼以 Windows DPAPI 保護。
- `LouisaWiFi.log` 不含密碼、基地台或座標。
- 設定或資料檔損毀時，程式會把它改名為 `*.bad` 保留，改用預設值繼續執行，並顯示通知。

## 與 Mac 版的差異

刻意不同：

- **定位**：自動連線預設不用定位找新門市，改試去過的門市（最近、最常去）；開啟時只採用 5 分鐘內、誤差小於 500 公尺的位置（Mac 版不篩選），避免手機熱點造成錯誤定位。
- **Windows 的自動連線設定**：App 不會勾選或取消 Windows 的「在範圍內時自動連線」，自動連線只在 App 執行時運作。
- **密碼**：`learned.json` 只記錄密碼在門市清單中的序號；手動輸入的密碼以 DPAPI 保護（Mac 版存明文）。
- **Wi-Fi 名稱**：多認得 `Louisa`、`Louisa Coffee`、門市自訂名稱（連過後記住），名稱像路易莎的則先詢問。
- **新增**：「搜尋門市…」、命令列指令、更新檔的 SHA-256 驗證與失敗還原。

尚未提供：

- **`louisawifi://` 網址、Raycast 腳本、`status.json`**：請改用上面的命令列。Raycast 腳本只能在 Mac 上使用；若要註冊網址，因為沒有解除安裝程式，刪除資料夾後登錄項目會留下，需要另外設計。
- **程式碼簽章**：發佈檔由 release workflow 建置，簽章需要專案維護者的憑證，因此留給維護者決定。未簽章時 SmartScreen 會提示，見〈安裝〉。
- **深色模式**：WinForms 的深色模式（`Application.SetColorMode`）在 .NET 10 仍是實驗功能，且只支援 Windows 11，因此統計視窗固定使用淺色。
- **「不在選單列顯示」**：請把圖示拖進工作列的 ^ 溢位區。

## 開發

需要 .NET 10 SDK：

```powershell
dotnet test windows\LouisaWiFi.Windows.slnx
dotnet run --project windows\src\LouisaWiFi.Windows\LouisaWiFi.Windows.csproj
```

打包發佈用的 exe 與 zip（對應 Mac 的 `./build.sh`，x64 與 arm64 一起產生在 `windows\build\`）：

```powershell
powershell -ExecutionPolicy Bypass -File windows\build.ps1
```

可用 `$env:ARCHS="x64"` 只打包一種架構，`$env:VERSION="1.2.3"` 指定版號（發佈時由 tag 帶入）。

也可以直接雙擊 `windows\louisawifi.cmd`。它會建置 Release 版，再啟動 `LouisaWiFi.exe`；若程式已在執行，只會顯示目前狀態。

## 版本與發佈（維護者）

- Windows 與 Mac 共用同一個 tag。`release.yml` 會在同一個 release 附上兩種 Windows zip。
- 只有 fork 的 Windows 修正使用第 4 碼（例如 `v0.1.6.1`）。
- fork 上的 `sync-upstream.yml` 每週一 12:00（台灣時間）檢查上游的新 tag，合併後打同名 tag 並發佈。
- 門市資料隨上游更新，`refresh-stores.yml` 只在上游執行。
- fork 需先在 GitHub 的 Actions 頁面啟用 workflow，才會排程執行。
