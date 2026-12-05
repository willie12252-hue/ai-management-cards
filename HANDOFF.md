# HANDOFF｜AI 管理心法卡（MONSTER AI ACADEMY 對外版）

網站：https://ai-management-cards.pages.dev（Cloudflare Pages，連這個 repo，輸出資料夾 `site`，推 main 就自動部署）

## 目前完成（2026-12-05）
- 心法卡：網站 `site/index.html`（資料在 `const FREE=[...]`，每張有 n/c/img/t/rule/story/p/how/why/ex）
- 每張都有「實際案例」：網站卡片反面（`.case`）、`prompts/23條AI管理心法_指令範本.md`
- 公開 skill：`skills/`（checkbox-questions、project-workflow、project-deliverables、game-making-workflow、game-promo-and-publish、review-checklist）＋ `skills_zip/`
- 製圖原始檔：`docs/card_source.zip`，解壓即得（card.html 版型 1080×1350、gen_NN.html、cases.py 案例資料、split.py 切插圖、shot.py／t.py Playwright 截圖）
- 插圖：`site/cNN.webp`、`pomu.webp`、`group.webp`、`download.webp`

## 2026-12-05 已上線：文章版＋6 階段
- 網站預設「文章」看法（6 階段、每張可收合、全部展開鈕），可切回「卡片」看法
- 24 條已依 6 階段重新編號 01–24；新卡是第 17 張「清單一律用勾選決定」（插圖 `site/c24.webp`，ChatGPT 生成、Willie 已確認；案例：美好蒔光）
- 階段：①開工前 01–05 ②規劃 06–08 ③製作中 09–13 ④交件前 14–15 ⑤檢討優化 16–20 ⑥收尾累積 21–24
- 產生腳本邏輯：舊編號對照 → ①01,02,03,21,22 ②12,15,16 ③04,05,06,09,13 ④07,08 ⑤17,新卡,18,19,20 ⑥10,11,14,23

## 2026-12-05 指令範本改成完整版
- 24 條的指令範本都換成完整版（依 Willie 的 skill 改寫、去識別化）；01 內含完整預設題目清單（5 輪 20 題）
- `prompts/24條AI管理心法_指令範本.md` 已改成 6 階段、24 條、完整指令；README 已改成 6 階段
- 產生腳本 build_article.py、prompts_full.py、gen_md.py 已放進 `docs/card_source.zip`

## 2026-12-05 GitHub 不放圖卡（Willie 決定）
- 已刪掉 `images/cards`，README 與網站下載區也拿掉「心法卡圖片」；圖卡之後要發社群再另外做
- 完整指令以網站＋`prompts/24條AI管理心法_指令範本.md` 為準

## 還沒做
1. 舊檔 `prompts/23條AI管理心法_指令範本.md` 還在，Willie 還沒決定要不要刪

## 規則
- 回覆繁體中文；有選項一律勾選卡；不加沒選的內容；自己覺得不夠好的不拿出來
- 公開版不放帳號、路徑、公司內部資料、金鑰
