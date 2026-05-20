# 原物料風險告警

戰爭 / 油價 / 天災 / 貿易戰即時推送 · 影響採購決策

## 目標使用者
採購與供應鏈團隊,需要提前知道原物料與地緣風險

## 使用流程
1. 抓取新聞/價格/事件
2. 分類到原物料
3. 計算風險分數
4. 推送建議

## 驗收標準
- 所有使用者可見文字以繁體中文為主,英文只保留在技術名詞/API/商品縮寫
- 必須提供可 demo 的範例資料或 fallback data,不能空白頁或只有 API
- 必須包含清楚的錯誤處理與設定說明,缺 env var 時要有可理解提示
- 必須有 README 或首頁說明: 目的、使用流程、部署方式、限制
- 核心邏輯不能只是 TODO/stub,至少要有可執行的規則或範例流程
- 至少涵蓋能源、金屬、塑膠、半導體材料、物流
- 每個 high risk 事件要有原因與建議行動
- fallback data 要標明是示範資料
- 處理邊界 case:空輸入 / 缺欄位 / unicode 中文 / 大檔(>10MB)/ 重複資料 · 全部要友善處理
- 捕捉 KeyError / FileNotFoundError / ValueError / UnicodeDecodeError / PermissionError · 全部用繁中提示 · 禁止 except: pass
- sample_data.json 至少涵蓋 4 種 case:正常 / 邊界(空) / 錯誤(格式不對) / 多變化(2 個不同輸入)
- Web UI 必須 Tailwind + 紫色系主色 + 卡片式佈局 + 圓角陰影 + 響應式(md/lg) · 禁止裸 HTML / Bootstrap 預設樣式
- 必須有 `/api/health` 回 `{"status": "ok"}` 200 · 主要 endpoint 至少 1 個能用 GET 直接驗(不需 POST body)
- ASUS POV:我方=ASUS · 競品=ACER/MSI/HP/DELL/Lenovo · 對標產品=ROG/ZenBook/ProArt/TUF · 行動建議從 ASUS 採購視角寫
- UI 所有顯示文字 / 錯誤訊息 / log 給人看的部分 · 全繁中 · 英文僅技術命名(class/function/API path)+ 商品縮寫
- 禁止 hardcode 日期字串(任何 2024-/2025-/2026- 都不行)· 用 new Date() / datetime.utcnow() runtime 生成 · sample_data 時間欄用 '__NOW__' placeholder
