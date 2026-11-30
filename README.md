# 待辦清單 — Abasthan 免費版示範

一個單檔靜態待辦清單（繁體中文），無後端、無需資料庫，適合直接上 Abasthan 免費版玩。

功能：新增 / 高中低優先級 / 勾選完成 / 篩選（全部、未完成、已完成）/ 編輯 / 刪除 / 清除已完成 / 進度條 / 快速加入範例。資料存在瀏覽器 localStorage，關掉再開還在。

## 部署到 Abasthan（免費版）

1. 把這個資料夾推到 GitHub / GitLab / Bitbucket（公開或私人倉庫都可以），或用公開倉庫 URL。
2. 登入 Abasthan Dashboard，點右上角 **+ Create App**，選 **Static Site**。
3. 選倉庫和分支（例如 `main`）。
4. Build 設定：這是純靜態單檔，不需要 build 指令；若平台要求填，留空或填 `echo ok` 即可，輸出目錄就是倉庫根目錄。
5. **Choose an Instance Type 選 Free**：512MB 記憶體、0.1 vCPU、第一個 App 免費、不用綁信用卡。
6. 點 Deploy，等構建完成，上線網址是 `你的應用名.abasthan.app`，自帶 SSL。
7. 在 App 設定開 **Auto-Deploy**，以後每次 git push 都會自動重新部署。

## 注意事項

- 只有第一個 App 免費，第二個 App 和託管資料庫要付費。
- 免費 App 90 分鐘沒流量會休眠，下次訪問會自動喚醒，第一次訪問會看到載入頁。
- 自訂域名在 App 的 Settings > Custom Domains 加入；根域名用 A 記錄指到 Shell 頁顯示的 IP，子域名用 CNAME 指到 `你的應用名.abasthan.app`。若用 Cloudflare，改用 A 記錄、保持代理開啟，否則會報 Error 1014；自訂域名的 HTTPS 由 Cloudflare 等 CDN 供應商提供。
- SSH / SFTP：先在 Dashboard 的 Account > SSH Keys 加公鑰，連線格式為 `ssh -p 22021 <app-id>@connect.abasthan.com`，SFTP 主機同樣是 `connect.abasthan.com:22021`、使用者名稱為 app-id，目錄 `/home/abasthan/app`，不支援密碼登入。

## 本機預覽

```bash
python3 -m http.server 8000
# 瀏覽器開 http://localhost:8000/
```
