# 防詐冷靜鎖 ScamShield TW

貼上可疑訊息即時快篩詐騙紅旗，高風險啟用 24 小時冷靜鎖。

## 📱 手機測試
https://t1ina2003.github.io/261212_ScamShield_TW/

## 趨勢與稀缺證據
2026 年 11 月全國電信網路詐欺受理 10,955 件、財損約 54.9 億元，假投資與假冒機構為主，詐團常以 Facebook/Threads/IG 假廣告導流 LINE（來源：https://www.mnews.tw/external/tyenews_1439516 ）。Dcard 反詐騙板聲量曾成長 6 倍（https://about.dcard.tw/news/26 ）。稀缺：官方查證需打 165 或爬文，缺「貼上訊息馬上看懂紅旗＋傳給家人」的輕量工具。

## 功能
純前端 MVP（HTML/CSS/JS 單檔），手機優先，資料存 localStorage，不需註冊、無後端、無 API key。打開上方連結即可互動測試，含範例資料。

## 三個 AI 分工
Claude Code 主導設計（提出冷靜鎖）；Codex、Antigravity 交叉評選（Codex 建議關鍵字風險提示＋165 查證清單；Antigravity 建議警示圖卡轉長輩，本版以複製警示文字實現）。
協調者（Muse）先做 Threads/Facebook/Dcard 與新聞趨勢研究，整理同一份 brief，以非互動模式呼叫 Claude Code（`claude -p`）、Codex CLI（`codex exec`）、Antigravity（`agy -p`），要求回傳：三方向核心功能、最推薦方向、差異化點子；再收斂實作。

## Gitflow
- `main`：穩定版，GitHub Pages 從此發布
- `develop`：整合分支
- `feature/mvp`：主要功能開發，完成後 merge 回 `develop`，再 merge 到 `main`

## 後續可發展
帳號與多人同步、即時資料串接、分享連結、推播提醒、變現模式驗證（訂閱／媒合／抽成）。
