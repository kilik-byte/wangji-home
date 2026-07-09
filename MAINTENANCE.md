# 望際回家官網 · 維護說明

這份文件記錄網站的上線架構與日常維護方式，方便日後回頭參考。

---

## 一、網站在哪裡

| 項目 | 內容 |
|---|---|
| 正式網址 | https://www.shihome1639.com.tw/ |
| 不含 www 也可連 | https://shihome1639.com.tw/ |
| 三種風格頁 | `/`（主視覺）、`/style-hoshino.html`（日系）、`/style-kinfolk.html`（北歐）|
| 原始碼倉庫 | https://github.com/kilik-byte/wangji-home |
| 本機資料夾 | `C:\Users\kilik\Desktop\wangji-home\website` |
| 主機服務 | GitHub Pages（免費，靜態網站）|
| HTTPS | 由 GitHub 自動配發憑證，已強制啟用 |

---

## 二、如何更新網站內容

網站是純靜態 HTML，改完檔案後在 `website/` 資料夾執行三個指令即可上線：

```bash
git add -A
git commit -m "這次改了什麼的說明"
git push
```

推送後 **GitHub Pages 會自動重新建置**，約 1～2 分鐘後正式網址就會更新。

> 本機預覽：在 `website/` 執行 `npx serve . -p 3000`，開 http://localhost:3000

---

## 三、DNS 設定（中華電信 HiNet Pro DNS）

網域 `shihome1639.com.tw` 的 DNS 由 HiNet 代管，管理入口是 **HiNet Pro DNS**（用 HN 帳號登入）。目前記錄如下，**請勿任意刪除**：

| 主機名稱 | 類型 | 值 | 用途 |
|---|---|---|---|
| www | CNAME | kilik-byte.github.io | 指向 GitHub Pages |
| （根網域）| A | 185.199.108.153 | GitHub Pages IP |
| （根網域）| A | 185.199.109.153 | GitHub Pages IP |
| （根網域）| A | 185.199.110.153 | GitHub Pages IP |
| （根網域）| A | 185.199.111.153 | GitHub Pages IP |
| （根網域）| TXT | `"google-site-verification=..."` | Google 驗證，**刪掉會失效** |

---

## 四、SEO / Google 收錄

- 已在 **Google Search Console** 用「網域」方式驗證擁有權（透過上表的 TXT 記錄）
- 已提交 sitemap：`https://www.shihome1639.com.tw/sitemap.xml`
- 網站已內建：`sitemap.xml`、`robots.txt`、各頁 SEO meta、Open Graph（分享縮圖）、結構化資料（JSON-LD 民宿資訊）
- 新網站被 Google 完整收錄通常需要數天～數週，可在 Search Console 追蹤成效
- 若日後改網域或大改內容，記得更新 `sitemap.xml` 內的日期與 `<link rel="canonical">`

---

## 五、影片素材說明

- 網頁用的影片放在 `images/video/`（已壓縮的 MP4，檔案小、可循環播放）
- 可分享用的 GIF 放在 `images/gif/`（傳 LINE／FB 用）
- **原始大型影片（`.MOV` 及 `風景/` 內的原始 `.mp4`）不納入版控**（見 `.gitignore`），只在本機保留

若要新增影片到輪播，流程是：用 ffmpeg 壓成網頁 MP4 → 放進 `images/video/` → 在三頁的影片輪播區各加一段 `<div class="vslide">`。轉檔指令範例：

```bash
# 壓成網頁用 MP4（1280 寬、靜音、取 15 秒）
ffmpeg -y -ss 2 -t 15 -i 來源.mp4 -an -vf "scale=1280:-2,format=yuv420p" -c:v libx264 -crf 24 -preset medium -movflags +faststart 輸出.mp4
# 產生首幀 poster
ffmpeg -y -i 輸出.mp4 -frames:v 1 -q:v 3 輸出-poster.jpg
```

---

## 六、鄰近景點照片來源

`images/nearby/` 的四張景點照為政府開放資料（南投縣政府觀光處／交通部觀光署），可商用；頁尾已標註來源。
