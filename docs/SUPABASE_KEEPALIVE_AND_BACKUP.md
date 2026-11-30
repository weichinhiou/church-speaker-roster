# Supabase 暫停、保活與備份紀錄

## 2026-11-20：專案被暫停後還原

- 專案 `community-facility-manager`（ref `liqvunlcqlxkvyzggyxe`）因閒置被暫停，還原時狀態為 `RESTORING`，比以往慢；成因未確認（暫停時間長短無法從 API 看到）。
- 還原完成後唯讀檢查（已驗證）：`church_speaker_roster` 共 21 筆、日期 2026-12-06 ～ 2027-11-14、最後更新 2026-11-12；SELECT／INSERT／UPDATE／DELETE 四個 anon policy 都在。
- 沒驗證：暫停前的筆數（沒有基準可比對），所以無法證明沒有遺失資料。

## 決定：保活與備份分開做（Jean 決定，2026-11-20）

| 項目 | 做法 | 為什麼 |
| :-- | :-- | :-- |
| 保活 | GitHub Actions `.github/workflows/keepalive.yml`，每 3 天用公開 anon key 查一次資料表 | 電腦不用開機 |
| 備份 | 本機工作排程器 `church-speaker-roster-backup`，每週一 12:00 執行 repo 外的 `backup.ps1`，保留最近 12 份 | 備份含人名與經歷，repo 是公開的，不能放進 repo |

沒選的做法：只用 Actions（無法安全存備份）、只用本機排程（電腦沒開機就不跑）。

## 已知限制

- 公開 repo 若 60 天沒有活動，GitHub 會自動停用排程 workflow，需到 Actions 頁面手動重新啟用。
  - 2026-11-20 決定（Jean 同意）：workflow 每次執行最後會呼叫 GitHub API 重新啟用自己（需 `actions: write` 權限，不產生 commit），當作額外保險。沒選的做法：定期假 commit（污染歷史）、改私有 repo（GitHub Pages 需付費方案）。
  - 沒驗證：這個做法是否真的會重置 60 天計時，要等 60 天後才能確認；最後防線是本機每週備份（也會查資料表）與 GitHub 的停用通知信。
- 本機排程只在這台電腦開機時跑；設了「錯過就補跑」。
- 備份存放在 `D:\Git\church-speaker-roster-backups\`（不在 repo 內，不可 commit）。
- 這台電腦的網路回應標頭格式不標準（`curl` 回傳 exit 8、PowerShell 預設解析失敗），備份腳本因此啟用寬鬆標頭解析；成因未確認。
- Actions 排程已實際跑過（見下方 2026-11-30 紀錄）；本機備份腳本已手動測試成功（21 筆）。

## 2026-11-30：保活有跑，專案仍被暫停

### 時間線（已驗證：GitHub Actions 紀錄、Supabase 來信、Supabase logs）

| 時間（台灣） | 事件 |
| :-- | :-- |
| 11/20、11/22、11/25 | `keepalive.yml` 皆成功（HTTP 200，每次讀 1 筆 `id`） |
| 11/26 12:33 | Supabase 來信：專案「超過 7 天沒有足夠活動（sufficient activity）」，即將暫停 |
| 11/28 17:40 | `keepalive.yml` 失敗，curl exit 6（網址解析不到）＝專案已下線；GitHub 寄出失敗通知 |
| 11/30 22:25 | Jean 在 Dashboard 按還原；22:45 仍為 `COMING_UP`，Postgres 無任何 log，Realtime 連資料庫逾時、網址仍解析不到 |

### 結論

- **保活 workflow 不是暫停的原因**：它只用 anon key 讀資料，沒有能力暫停專案；11/28 失敗是「專案已下線」的結果。
- **每 3 天用 anon key 讀 1 筆資料，Supabase 不算「足夠活動」**。Supabase 的判定標準沒有公開，成因細節未確認。
- 排班表的資料表放在 `community-facility-manager` 專案（KSVGH 組織）裡，不是專屬專案；若該專案內沒有其他東西在使用，活動量主要只剩排班表。
- 還原後 Postgres 版本為 17.11（另一專案為 17.6），還原是否因版本升級而變慢：未確認。

### 處理：開 Supabase 支援單（2026-11-30 22:57，Jean 同意送出）

- 網路案例（[supabase discussions #46522](https://github.com/orgs/supabase/discussions/46522)）：還原後卡 `Coming up` 不少見，等待從數小時到 3～5 天不等；免費方案沒有 SLA，自己沒有可操作的修法，只能等或開支援單。建議不要重複按 Restart／Pause。
- 支援單內容：類型 `Database unresponsive`、嚴重度 `High`、標題 `Pause/Restore stuck: project stuck on "Coming up" after unpause`，內文附專案 ref、時間線、Postgres 無 log、Realtime 逾時、網址解析不到、版本 17.11、已試過只等待未重按。
- **保留**「Allow support access to your project」（Jean 決定）：支援人員與 AI 診斷可進專案查問題，也看得到排班表人名；沒選關閉，因為會讓他們能查的東西變少、修復可能更慢。
- 已驗證：頁面顯示「Support request sent」，回覆寄到 Supabase 帳號登記的信箱。沒驗證：工單編號（頁面未顯示），以及回覆時間。

### 結果：送單後幾分鐘內恢復（2026-11-30 23:03 確認）

- 已驗證：專案狀態 `ACTIVE_HEALTHY`；公開 REST API（anon key）回 HTTP 200；`church_speaker_roster` 共 21 筆、日期 2026-12-06 ～ 2027-11-14、最後更新 2026-11-12，SELECT／INSERT／UPDATE／DELETE 四個 policy 都在——與 11/20 還原後的紀錄完全一致，看不出資料遺失。
- 未確認：是支援單觸發恢復，還是剛好還原跑完（從開始還原到恢復約 35～40 分鐘）。下次遇到可先等約 30 分鐘，沒好就直接開單。
- 做法心得：支援單由 JJ 用 Claude App 內建瀏覽器代填（Jean 只負責登入與確認內容），JJ 能直接引用 logs 與 API 查到的細節寫內文。之後這類網頁表單操作優先交給 JJ 代做，送出前仍由 Jean 確認。

### 沒驗證／待辦

- 資料與最近一次本機備份的逐筆比對（筆數已與 11/20 一致，逐筆內容未比對）。
- 本機備份在 11/20 那台電腦上；2026-11-30 檢查的這台電腦沒有 `church-speaker-roster-backups\` 資料夾，也沒有備份排程，最近一份備份日期尚未確認。
- 保活要怎麼改，待還原後決定。候選做法：
  1. 改成每天跑，並加入寫入（更新一列心跳資料）——免費，但效果要試了才知道。
  2. 升級 Pro（每月 25 美元）——不會被暫停。
  3. 搬到常用的專案（如 `ksvgh-anywhere-door`）——不建議，教會人名資料會與醫院專案混在一起。
