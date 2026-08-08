---
name: antigravity-workflow
description: AntiGravity 開工/收工/新專案初始化流程。說「開工」「收工」「初始化專案」時載入。
---

# 開工 / 收工 / 新專案初始化

## 開工
1. 讀取 `ANTIGRAVITY.md`
2. 讀取專案筆記重點
3. `git status` 與最近 commit 檢查
4. 回報目前狀態與建議下一步
5. 不自動 pull、commit 或 push

## 收工
1. 檢查是否有敏感資料（API key、token、憑證、學生真名等）
2. 更新專案筆記（完成事項、下一步、踩坑）
3. 只在規則改變時更新 `ANTIGRAVITY.md`
4. 執行 `git status` 與 diff 檢查
5. 只 stage 本次相關檔案（不使用無差別 `git add .`）
6. 產生 commit message，確認後 commit / push

## 新專案初始化
1. 先向使用者詢問：
   - 專案名稱、用途與工作資料夾
   - 是否建立 GitHub repo (公開或私有)
   - 是否需要 GitHub Pages / Firebase / 其他部署
   - Obsidian vault 與專案駕駛艙位置
2. 建立或補齊以下檔案/環境：
   - `ANTIGRAVITY.md`
   - `README.md`
   - `.gitignore`
   - 初始化 Git repo
   - 建立 GitHub repo（使用者需要時）
   - 建立 Obsidian 專案駕駛艙
3. 若為既有專案，先盤點「已存在/缺少」清單，只補缺口，不覆蓋既有設定。
