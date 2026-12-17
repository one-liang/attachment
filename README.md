# attachment

## Chrome 擴充功能

`chrome-extensions/` 裡是從 Chrome 或 Chrome 線上應用程式商店取得的擴充功能，已移除 `_metadata`，解壓縮後就能直接載入。

| 檔案 | 擴充功能 | 版本 |
| --- | --- | --- |
| `wappalyzer-6.12.9.zip` | Wappalyzer - Technology profiler | 6.12.9 |
| `vue-devtools-8.2.1.zip` | Vue.js devtools（只支援 Vue 3，Vue 3 專案建議用這版） | 8.2.1 |
| `vue-devtools-6.6.4.zip` | Vue.js devtools（支援 Vue 2 和 Vue 3，備用） | 6.6.4 |
| `google-translate-2.0.18.zip` | Google Translate | 2.0.18 |
| `detailed-seo-extension-2.2.8.zip` | Detailed SEO Extension | 2.2.8 |
| `tampermonkey-5.5.1.zip` | 篡改猴（Tampermonkey） | 5.5.1 |
| `google-analytics-event-tracker-1.0.zip` | Google Analytics Event Tracker（測試 GA 事件） | 1.0 |
| `omnibug-2.1.0.zip` | Omnibug（測試 GA 事件） | 2.1.0 |
| `tag-assistant-26.335.2.44.zip` | Tag Assistant（GTM 除錯，Google 官方） | 26.335.2.44 |
| `leomeasure-datalayer-checker-7.0.0.zip` | LeoMeasure - DataLayer Checker & GTM Injector（查看 dataLayer 與代碼觸發） | 7.0.0 |
| `allow-cors-0.2.3.zip` | Allow CORS: Access-Control-Allow-Origin（開發時解除 CORS 限制） | 0.2.3 |
| `cors-unblock-0.5.2.zip` | CORS Unblock（開發時解除 CORS 限制，只影響單一分頁） | 0.5.2 |

### 安裝方式

1. 下載 zip，解壓縮到之後不會移動的位置（例如 `C:\tools\`）。
2. 在 Chrome 打開 `chrome://extensions`，開啟右上角的「開發人員模式」。
3. 按「載入未封裝項目」，選擇解壓縮後有 `manifest.json` 的那個資料夾。

### 注意

- 用這種方式載入的擴充功能不會自動更新，要換新版本得重新匯出。
- 解壓縮後的資料夾不能移動或刪除，Chrome 每次啟動都會從那個路徑讀取。
- Vue.js devtools 兩個版本都在 Vue 3.3.8（搭配 Vuex 4.1.0、Vue Router 4.2.5）和 Vue 3.3.13 上測過可用，請只啟用其中一個，避免互相干擾。Vue 3 專案優先用 8.2.1；遇到問題或要看 Vue 2 專案時再換 6.6.4。
- Vue.js devtools 的面板預設只在開發版（例如 `npm run serve`）出現。以 `NODE_ENV=production` 打包的網站看不到，換 devtools 版本也一樣。
- 篡改猴的腳本沒有執行時，到 `chrome://extensions` 打開它的「詳細資料」，啟用「允許使用者腳本」（Allow User Scripts）。
- Google Analytics Event Tracker 要先在測試的分頁點一下它的圖示，才會開始記錄；換到其他網域後要再點一次。GA4 合併送出的事件會顯示成「Unknown Event」，短時間大量送出時可能漏記。
- Omnibug 要在 DevTools（F12）的「Omnibug」分頁查看。先打開該分頁再操作網頁，就會列出送出的 GA4 事件與參數，合併送出的事件也會列出各自的名稱。
- Tag Assistant 要搭配 GTM 後台的「預覽」或 [tagassistant.google.com](https://tagassistant.google.com/) 使用，輸入網址連線後就能查看代碼觸發狀況與 dataLayer。
- LeoMeasure 點圖示就能在「DataLayer」分頁查看 dataLayer；「Tags Fired」分頁第一次使用要先按「Start monitoring」，頁面會重新整理並開始記錄 GA4、Google Ads、Meta 等代碼。
- 兩個 CORS 套件只用於開發測試，請只啟用其中一個，用完就關掉。它們會放寬瀏覽器的安全限制，而且只影響自己的瀏覽器，正式環境仍要由伺服器設定 CORS。
- Allow CORS 點圖示開啟後會套用到所有網站，直到手動關閉。要送 JSON、使用 PATCH 或帶 cookie 時，到選項頁啟用第 2～4 項並重新整理頁面。
- CORS Unblock 點圖示後在跳出的視窗啟動，只影響該分頁，用完按「Terminate」。0.5.2 版無法處理送 JSON 的請求，這種情況請改用 Allow CORS。
