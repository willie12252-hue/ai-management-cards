# HANDOFF｜AI 管理心法卡（MONSTER AI ACADEMY 對外版）

網站：https://ai-management-cards.pages.dev（Cloudflare Pages，連這個 repo，輸出資料夾 `site`，推 main 就自動部署）

## 目前完成（2026-12-05）
- 23 張心法卡：網站 `site/index.html`（資料在 `const FREE=[...]`，每張有 n/c/img/t/rule/story/p/how/why/ex）
- 每張都有「實際案例」：網站卡片反面（`.case`）、`prompts/23條AI管理心法_指令範本.md`、圖卡 `images/cards/cardNN_case.jpg`
- 圖卡：`images/cards/cardNN_front.jpg / _back.jpg / _case.jpg`
- 公開 skill：`skills/`（checkbox-questions、project-workflow、project-deliverables、game-making-workflow、game-promo-and-publish、review-checklist）＋ `skills_zip/`
- 製圖原始檔：`docs/card_source.zip`，解壓即得（card.html 版型 1080×1350、gen_NN.html、cases.py 案例資料、split.py 切插圖、shot.py／t.py Playwright 截圖）
- 插圖：`site/cNN.webp`、`pomu.webp`、`group.webp`、`download.webp`

## 下一步：改成「流程式」教學（Willie 已同意）
1. 新增一張心法「清單一律用勾選決定」（問還有什麼沒做／哪裡優化／哪裡要刪 → 逐條列出 → 勾選卡決定 → 照做），對應 skill `review-checklist`。插圖要先在 ChatGPT（Willie 的 Chrome）畫、給他確認。
2. 全部 24 張依 6 階段重新排序並**重新編號 01–24**：
   - ① 開工前：01 問規格、02 勾選卡、03 技術評估、21 參考範本、22 接真實資料
   - ② 規劃：12 總管 skill、15 GitHub 交接、16 進度表
   - ③ 製作中：04 自己操作、05 金鑰、06 備案、09 一段段給、13 批次部署
   - ④ 交件前：07 不夠好不給、08 自我檢查
   - ⑤ 檢討優化：17 優化／刪除、新卡「清單勾選決定」、18 正反、19 市面案例、20 AI 辯論
   - ⑥ 收尾累積：10 寫成 skill、11 交付清單、14 開新對話、23 複製客製版
3. 網站改成依階段排列，每階段開頭一句說明；分類 chip 改成 6 階段。
4. 重新產生全部圖卡（正面、反面、案例頁）＋指令範本檔＋README 的心法清單，上傳 GitHub。
5. 上線後檢查手機／寬螢幕版面，給 Willie 看。

## 規則
- 回覆繁體中文；有選項一律勾選卡；不加沒選的內容；自己覺得不夠好的不拿出來
- 公開版不放帳號、路徑、公司內部資料、金鑰
