# CHANGELOG

## 商品影子關閉狀態於 Transform 後持續同步修正 - 2026-12-06

Status：**Code Completed；Jamie Manual Validation PASS；Docs Commit：Pending**
Code Commit：`086e6009f8a6f1fd61a148408a8362a78002f120`（`086e600`）
Commit subject：`fix: preserve disabled product shadow during transforms`
Parent：`76c36d78890a5bc4da2c231c5ddcb20657b11f3e`
Scope：`M js/layout-runtime.js`
Stat：`1 file changed, 2 insertions(+)`

### Bug / Root Cause

- 右側欄關閉商品影子後，移動商品會使影子再次顯現。
- Job state 的 `productShadowEnabled` 正確維持關閉，但 Canvas shadow settings handler 未同步商品 box 的 `dataset.shadowEnabled`；後續 transform、reset 或 redraw 讀取舊狀態並重新繪製影子。

### Fix / Scope

- 於 `js/layout-runtime.js` 的三商品與 Single Product shadow settings handler，在既有 `BNProductShadowAdapter.update()` 前同步 `dataset.shadowEnabled`；關閉為 `'0'`，開啟為 `'1'`。
- 商品影子關閉後，後續商品 transform、reset 及 redraw 維持關閉，直到使用者再次手動開啟。
- Affected Scope：三商品版型及 1 人＋1 品 Single Product，涵蓋 `984×309`、`1080×1920`、`1599×1080`、`3189×3992` 四個正式尺寸。
- 保留既有 Job state、右側欄開關與 label、個別商品 shadow settings、`light: off`、商品 transform、layout state 及 shadow renderer。

### Validation

- Codex 靜態檢查 PASS；Jamie Manual Validation PASS。
- 未將未明確回報的個別尺寸、操作項目或瀏覽器測試另行標記為 PASS。

## 一鍵關閉商品影子回歸修正 - 2026-11-09

Status：**Code Completed；Jamie Chrome Manual Validation PASS；Docs Commit：Pending**
Code Commit：`abcb7f85c8d6f7867be84271c2a400278d1d1a19`（`abcb7f8`）
Commit subject：`fix: restore global product shadow toggle`
Parent：`c80a21bd660d01d6e3ff585917bb74f4eb9e49cc`

### Root Cause

- 右側欄「一鍵關閉商品影子」按鈕的 UI 狀態可以切換，但 Main Canvas 影子未消失。`src/app.js` 的 `updateMainCanvasImageSourcesForJob()` 重建商品 payload 時產生暫時商品 ID，與 Main Canvas 現有商品 box 的 runtime ID 不一致；`bn-product-shadow-settings` 因而無法定位既有商品，未能更新 shadow layer。

### Fix / Scope

- 修正為 `id: box.dataset.id || product.id`，優先沿用畫布既有商品 ID。全域 `productShadowEnabled` 關閉時立即移除商品影子，重新開啟時恢復原有影子；個別商品影子設定與既有 `light=off` 語意不變。
- 本修正只涉及三商品與 1 人＋1 品商品的既有全域影子開關狀態同步，不修改 Iona shadow core／adapter、個別參數、背景自動取色、手動選色、Project State v5、四尺寸或 Preview／Thumbnail／Batch／PNG Export 的既有語意。

### Validation

- Jamie Chrome Manual Validation PASS：全域關閉後 Main Canvas 影子立即消失，重新開啟後影子恢復。未將本次一行 ID 對應修正延伸宣稱為其他未單獨驗證項目的 PASS。

## Iona_shadow_v3 商品影子整合完成 - 2026-10-29

Status：**Code Completed；Jamie Chrome Manual Validation PASS；Docs Commit：Pending**
Code Commit：`f4bae23250ccd73708c18eade8e37cd85697addb`（`f4bae23`）
Commit subject：`feat: integrate Iona product shadow rendering`
Parent：`c2e5ec839e95d4ce895bfc07b0755c69cc98aa97`

### Changed Behavior

- 三商品版型的各商品，以及 1 人＋1 品版型的 Single Product，改由 `js/product-shadow-core.js` 使用 Iona_shadow_v3 的商品 alpha 輪廓繪製接觸影子與主影子；不再由原本固定橢圓影子或 payload 烘焙影子取代。人物、雙人、Logo 與其他模式不適用。
- 商品清單在「移除」左側新增「影子調整」；設定於該商品下方展開，同時最多展開一張。每張商品獨立保存 `productShadowSettings`，控制項、選項、範圍、step 與預設值以 `js/bn-editor-plugin.js` 為準：`colorMode`（`auto`／`manual`）、`manualColor`（預設 `#53000b`）、`light`（`off`／`left`／`top`／`right`／`custom`）、`angle`（-60～60，step 1，預設 35）、`offsetXRatio`／`offsetYRatio`（-0.3～0.3，step 0.01，預設 0）、`scaleX`／`scaleY`（0.5～1.5，step 0.01，預設 1）、`darken`（0～1，step 0.01，預設 0.6），以及進階 `softPct`（0～6，0.1，1.5）、`fade`（20～140，1，82）、`squash`（0.1～1，0.01，0.41）、`shearFactor`（0.2～1，0.01，0.55）、`tailMid`（0.05～0.95，0.01，0.34）、`tailMidAlpha`（0～1，0.01，0.68）、`tailBlurPct`（0～15，0.1，6.5）、`tailBlurStart`（0～0.9，0.01，0.27）、`tailBlurSpan`（0.05～1，0.01，0.36）、`contactUpPct`（0～5，0.1，1.5）、`contactDownPct`（0～4，0.1，0.8）、`contactAlpha`（0～1，0.01，0.7）、`contactBlurXPct`（0～8，0.1，2）、`clipBelowPx`（0～20，1，5）。Iona Demo 的商品旋轉滑桿不重複導入，商品旋轉沿用 SPX AD 既有操作。
- `auto` 模式由 `js/product-shadow-adapter.js` 依目前 `#底圖` 實際圖片、`object-fit`／`object-position` 與商品位置建立背景取樣 canvas，沿用 Iona `resolveColor()` 的 HSL darken；樣式背景切換後同步重繪。`manual` 模式仍使用手動指定顏色。
- 商品初始匯入、整組重新排版、換圖、Reset、拖曳、縮放、旋轉及背景變更會依最終 geometry 同步重繪影子；初始位置不依賴固定延遲。兩項已修正問題的根因為：新增後重新排版只重繪當次商品，以及樣式切換只更新 `#底圖.src` 未通知 shadow redraw。
- 保留全域 `productShadowEnabled`、個別商品影子設定與「恢復影子預設值」行為；Project State v5 只新增 additive `productShadowSettings`，`layoutStates` 結構與舊案相容語意不變，舊案缺欄位使用 Iona 預設值。
- Main Canvas、Thumbnail、Batch 與單張 PNG Export 共用同一 shadow renderer、settings 與 render-ready 等待；既有四尺寸、4MB PNG 無損最佳化與備援流程維持不變。

### Validation / Scope Boundary

- Jamie Chrome Manual Validation PASS：三商品、1 人＋1 品、四正式尺寸、初始位置、背景自動取色、手動選色、影子調整、拖曳／縮放／旋轉、全域開關、Thumbnail、Batch、單張 PNG Export 與既有輸出流程。
- 未宣稱未執行的自動化、Node.js 或跨瀏覽器驗證。未修改 `docs/DOCUMENTATION.md`、Template／Registry、人物、雙人、Logo、其他影像功能或輸出邏輯。

## 雙人編輯器控制與可見範圍完成 - 2026-10-29

Status：**Completed — Codex Code Final Integrity Review PASS；`git diff --check` PASS；隔離頁面載入 PASS；Jamie Chrome Manual Validation PASS；Safari、ZIP／批次輸出及其他未執行回歸未宣稱**
Code Commit：`b3fec6a1a5113bdb033e6dd2aa4bf1c2ee77e67c`（`b3fec6a`）
Commit subject：`feat: complete two-person editor controls and visibility bounds`
Docs Commit：Pending

### Changed Behavior

- `two_persons` 新增獨立右側 Accordion，最多兩張人物，支援左右人物上傳、精確同檔名置換、個別移除、縮圖清單、上下排序與整組「恢復預設位置」；排序只改 front／z-index，不交換 left/right slot、filename、位置或縮放。單張使用共同 `operationRect`，雙張使用左右 slot rect；Info／QRCode 固定位於人物上層。
- 左右人物可獨立拖曳與 wheel 等比縮放，允許跨中線、重疊與合法部分裁切。Reset 依當下存在人物重算初始幾何，不移除素材、不改變 front。四尺寸既有定位框、共同 operationRect 與 default front 維持不變：`1080x1920` 左 `(6,720,530,1200)`、右 `(544,720,530,1200)`、共同 `(6,720,1068,1200)`、左前；`3189x3992` 左 `(145,1669,1430,2323)`、右 `(1616,1669,1430,2323)`、共同 `(145,1669,2901,2323)`、右前；`1599x1080` 左 `(771,100,395,980)`、右 `(1176,100,395,980)`、共同 `(771,100,800,980)`、左前；`984x309` 左 `(488,24,180,285)`、右 `(678,24,180,285)`、共同 `(488,24,370,285)`、右前。
- 雙人專用 alpha>=2 有效外接矩形同時用於初始 width-first 縮放、可見頂部對齊及拖曳／wheel 邊界驗證，排除 alpha=1 極低透明度殘留。每張人物的有效範圍與 Canvas 交集寬、高各須至少 `80` 原始 Canvas 像素，恰好 80 允許，低於 80 拒絕；與 operationRect 仍須正面積交集。80px 不套用 operationRect、其他版型或 CSS 顯示像素。alpha>=2 為外接矩形，不宣稱能對所有透明洞提供逐像素數學保證。
- 同一 Job 跨版位切換時，Layout State restore 使用目前 activePlacement／current render layout key，不再以原始 job.placementId 套用錯誤 transform；Project State／JSON schema 維持相容。

## 四尺寸獨立 2 人版型與自動去背整合 - 2026-10-23（歷史 baseline）

Status：**Completed — Codex 靜態／針對性測試 PASS；Jamie Chrome 匯入與自動去背 PASS；Safari、Photoshop 外部流程及完整瀏覽器回歸未宣稱**
Code Commit：`b5037037101b6116e7a40c73a490f192f9d65418`
Commit subject：`feat: add two-person layouts with background removal`
Docs Commit：Pending

### Changed Behavior

- 四尺寸新增獨立 `two_persons` 模式；只有完整且唯一的 `_PRODUCT_01_左配品(人)`（left）與 `_PRODUCT_02_右配品(人)`（right）pair 進入此模式，缺漏、重複或檔名不完整時拒絕，不靜默降級。與既有 `three_products`、`person_product` 的分類、Transform、圖層、狀態及輸出規則隔離。
- Alpha visible bounds 在此歷史 baseline 僅採 `alpha > 0`；目前雙人專用 alpha>=2 與 80px Canvas 交集規則以本文件上方 2026-10-29 條目為準。初始置入仍以可見寬度對齊、水平置中、最高可見點頂部對齊，不使用 contain 或因高度超出而自動縮小。
- 左右人物各自獨立 Transform，可自由等比例拖曳／縮放、跨中線、重疊及部分畫布裁切；Alpha 可見範圍與共同操作矩形及 Canvas 均須有正面積交集。layout state 依 Job／尺寸／Template 保存與還原，Preview／Thumbnail／Export 共用一致來源與狀態。

### Geometry / Layer Defaults

| 尺寸 | left | right | 共同操作矩形 | 預設前方 |
|---|---|---|---|---|
| `1080x1920` | `(6,720,530,1200)` | `(544,720,530,1200)` | `(6,720,1068,1200)` | left |
| `1599x1080` | `(771,100,395,980)` | `(1176,100,395,980)` | `(771,100,800,980)` | left |
| `984x309` | `(488,24,180,285)` | `(678,24,180,285)` | `(488,24,370,285)` | right |
| `3189x3992` | `(145,1669,1430,2323)` | `(1616,1669,1430,2323)` | `(145,1669,2901,2323)` | right |

### Background Removal / Boundary

- 左右各建立一筆既有 `person` role、`mode: two_persons`、`slot: left/right` Pipeline record；Manifest 兩筆均 `removeBackground=true`。Resolver 依 Job／role／slot／filename 對應 processed PNG；approved 優先使用 processed，pending／未核准／缺失時依既有契約 fallback 原圖。
- 此歷史 baseline 尚未包含右側欄控制、手動換圖與雙人 Reset；目前 UI 與控制狀態以本文件上方 2026-10-29 條目為準。未新增臨時控制、Placement 或 Template 選項；Info／QRCode 固定圖層優先。

### Validation

- Codex 靜態與針對性自動測試：PASS。
- Jamie Chrome：雙人正常匯入與自動去背 PASS。
- Safari、Photoshop 外部流程、四尺寸完整視覺對位及完整 Preview／Thumbnail／Export 瀏覽器回歸：未完整驗證，未宣稱 PASS。

## PNG 4 MB 無損最佳化與超標備援 - 2026-10-21

Status：**Completed — Codex 自動化測試與 Diff Review PASS；Jamie Manual Validation PASS；Safari／Chrome 個別瀏覽器結果未宣稱**
Code Commit：`ee24029cf41636a3ad63ab0afe4d9949f17d867a`
Commit subject：`feat: add lossless PNG optimization with 4MB fallback`
Docs Commit：Pending

### Changed Behavior

- 僅四個正式尺寸 `1080×1920`、`3189×3992`、`1599×1080`、`984×309` 的單張最終 PNG 下載與 Batch ZIP 內最終 PNG 受每張 `4,000,000 bytes` 上限約束；不套用至 Project ZIP、`exportProjectZip()`、processed assets、Photoshop Automation、SPX Helper、Preview 或編輯中的 Canvas。
- 原始 PNG 已不超過上限時直接保留原始 PNG bytes，不重新編碼。超標時沿用既有 PNG Capture data URL，解碼為暫時 RGBA，使用 `UPNG.encode([rgba.buffer], width, height, 0, undefined, true)` 做非 palette、非量化的真正無損最佳化。
- 最佳化結果必須通過 PNG magic bytes、IHDR 尺寸、RGBA／alpha pixel-exact 與實際 bytes 驗證，且不得超過上限，才可作為正式輸出。最佳化後仍超標、失敗或結果變大時保留原始 PNG，標示為「待人工壓縮」，不得視為正式達標。
- 單張超標備援下載會顯示超過上限、需要人工壓縮且不屬於正式達標輸出的警告。Batch ZIP 逐張依序處理；達標 PNG／JSON 維持正常位置與 basename 配對，超標原始 PNG／JSON 放入 `待人工壓縮/`，根目錄新增 UTF-8 `輸出狀況.txt`，完成畫面顯示達標、待人工壓縮與真正輸出失敗數量。無損後仍超標不計為真正輸出失敗；即使全部為備援仍可下載 ZIP。

### Preserved Boundary

- 未修改 Project State、Template、Logo 白底開關、人物與商品自由變形、文字、Preview、Renderer、iframe capture contract、Project ZIP、processed assets、Photoshop Automation、SPX Helper 或其他尺寸／格式輸出。
- 不使用 JPG、WebP、有損壓縮、indexed quantization、palette 降色、dithering、Worker 或 WASM；UPNG／pako vendor 與授權檔來自 SPX 參考專案 `快速取件/js/vendor/`。

### Validation / Exception

- Codex 自動化測試與 Code Diff Review：PASS；Jamie 實際操作驗證：PASS。Safari／Chrome 個別結果未有明確測試證據，未宣稱 PASS。
- 唯一 Approved Third-Party Vendor Whitespace Exception：`git diff --check HEAD^ HEAD` 實際為 `FAIL`、exit `2`，僅因 `js/vendor/upng.js` 上游既有 trailing whitespace 與 EOF blank line；SPX AD UPNG 與參考檔案 SHA-256 一致。此例外僅適用本次 Code Commit，不是未來通用例外。

## 1人＋1品 Person 自由拖曳與滾輪縮放 - 2026-10-20

Status：**Completed — Final Integrity Review PASS；完整回歸項目仍有 NOT RUN**
Code Commit：`d2ac7ae2e91d6c9482579c34b84bba001de303b6`
Commit subject：`feat: enable free person transform in single product layouts`
Docs Commit：Pending

### Root Cause

- 舊 Person 使用 Y-only controller，只能上下移動；未接入既有 `BNBoxTransformUtils.attachBoxTransform()`，因此沒有 X/Y 自由拖曳、wheel 縮放或獨立 transform state。

### Changed Behavior

- 1人＋1品 Person 改用獨立 transform box，保留匯入時原有初始位置、尺寸與視覺比例；支援 X/Y 拖曳與滑鼠滾輪等比例縮放，Person 不支援旋轉。
- Person 拖曳 bounds 使用 Person zone 與 Single Product zone 的 union；允許與商品重疊，保留既有圖層順序，並可跨越原 Person zone 而不受其 `overflow:hidden` 裁切。
- Person 與 SingleProduct 各自獨立操作、Reset、手動換圖及 layoutState 保存／還原。手動換圖保留 Person transform；舊 JSON 缺少 Person 尺寸欄位時沿用原始初始尺寸，舊 Person zone absolute 座標相容轉為 transform box local 座標。Project State version 維持 `5`。

### Approved Geometry / Scope Boundary

- 核准 union：`984×309`（`x488 y24 w370 h285`）、`1080×1920`（`x50 y720 w1025 h1200`）、`1599×1080`（`x771 y100 w800 h980`）、`3189×3992`（`x145 y1669 w2900 h2323`）。
- 商品既有單商品置中、拖曳、縮放、旋轉及三商品操作不變；未修改其他版型、Template 定義、Assets、匯入流程或無關 render flow。未改動 `docs/DOCUMENTATION.md`。

### Validation

- PASS：Git Final Integrity Review、`git diff --check`、四尺寸 union geometry 核對、Canvas 本機 smoke test、Canvas 載入期間未觀察到 console error／warning、Jamie 第一輪人物操作 Manual Validation。
- NOT RUN：四尺寸完整 Browser Regression、JSON Import／Export、Single-state／Project-state 實際匯入匯出、Batch Export、Preview／Thumbnail／PNG 全流程回歸。

## 單張商品自動 contain 置中與 1人＋1品合併區域拖曳 - 2026-10-19

Status：**Completed — Codex 靜態／針對性測試 PASS 與 Jamie Manual Validation PASS**
Code Commit：`f208e6776cb0e12c114a8640081fb59ea47a161e`
Commit subject：`feat: center and expand single product layouts`

### Changed Behavior

- 三商品版型只有 1 張商品 PNG 時，沿用既有 `threeProducts` 整體區域，依最終素材 ratio 等比 contain，水平與垂直幾何置中；寬或高先達邊界即停止，不變形、不裁切。
- 1人＋1品版型只有 1 張商品 PNG 且沒有 Person 素材時，使用 Person 與 SingleProduct 的 bounding union，依最終素材 ratio 等比 contain，水平與垂直幾何置中。
- 同一特殊情境下，匯入後商品未旋轉 box 可在 bounding union 內自由拖曳，並完整限制於合併區域內；未指定特殊 bounds 時沿用原本 SingleProduct zone 邊界。
- 四種尺寸的核准 bounding union 為：`984×309`（`x488 y24 w370 h285`）、`1080×1920`（`x50 y720 w1025 h1200`）、`1599×1080`（`x771 y100 w800 h980`）、`3189×3992`（`x145 y1669 w2900 h2323`）。

### Preserved Flow / Scope Boundary

- 沿用既有 `autoTrim()`、Shadow 最終 ratio 與等比縮放；不修改影子生成規則。
- 正常多商品、正常人物＋商品、其他版型、手動縮放／旋轉、layoutState restore、Preview／Export／Batch 與輸出流程維持原行為。layoutState restore 仍直接套用保存位置，不新增 clamp；旋轉仍沿用未旋轉 box 邊界規則。
- 未修改商品分類、Template Registry、Project State／layoutState schema、Photoshop Automation、SPX Helper、Asset Resolver、Logo、文字、QR Code 或其他既有功能。

### Validation

- Codex 靜態與針對性測試 PASS。
- Jamie Manual Validation PASS。

## Logo 白底開關、透明背景自動縮放與單行 Radio UI - 2026-10-18

Status：**Completed — Browser Validation 與 Jamie Manual Validation PASS**
Code Commits：
- `507a11423b8a03a8b9c9fd58d240bc1fe3cedb3c`（`feat: add per-job logo white background and transparent layout`）
- `3fa5b7a3119696e903b5a181e0d4ccf08255f326`（`feat: improve logo white background radio control`）

### Changed Behavior

- 每個 Job 獨立保存 `logoWhiteBackgroundEnabled`。新 Job 預設為 `true`；既有 Project State v5 JSON 缺少欄位時沿用相容預設 `true`；Project Export／Import 會保存與還原此狀態，Project State version 維持 `5`。
- Logo Accordion 內的控制項改為單行 `Logo 白底　◉ 開啟　○ 關閉` 互斥 Radio UI。預設選取「開啟」，並依目前 Job 同步選取狀態；事件仍沿用既有 `_bnToggleLogoWhiteBackground()` 與 `_bnUpdateLogoBackgroundControl(state)`。
- 白底開啟時完整保留既有 Logo 白底、原始排版、位置、尺寸、Padding、排序、gap、圓角與裁切。
- 白底關閉時 Logo 容器背景為透明；沿用既有裁切後的 Logo 有效內容，在 Template 原始 LOGO 範圍完整矩形內等比最大化，不保留 `horizontalPadding`／`verticalPadding`，不裁切、不拉伸、不超出範圍。多張 Logo 維持排序、固定 gap、圓角並以整組共用同一縮放比例，垂直置中。
- 四種正式版型水平定位：`1080×1920` 與 `3189×3992` 置中；`1599×1080` 與 `984×309` 靠左，對齊原始 LOGO 範圍左緣。未實作主標文字 Range 或文字幾何測量。
- Search_Image2／Search_Image3 及 `logo範圍_左`／`logo範圍_中`／`logo範圍_右` 等特殊 Logo zone 不套用上述新幾何。

### Render / Persistence Boundary

- Main Canvas、Thumbnail、單張 PNG 與 Batch Export 使用對應 Job 的 Logo 狀態，沿用既有 `bn-logo-background`、`bn-logo-background-applied`、transaction 與 render generation 同步；圖片載入與必要幾何套用完成後才回覆成功 ACK，失敗或過期 request 不視為成功輸出。
- 未修改 Logo 圖片來源、autoTrim／trimLogoSrc、Template JSON、Photoshop、PSD、Helper、Asset Pipeline、Review Workspace、`layoutStates` 或 Project State schema version。

### Validation / Scope Boundary

- 兩筆 Code Commit 均已完成 Browser Validation 與 Jamie Manual Validation PASS。
- 驗證涵蓋 Job 狀態獨立保存、白底開關、四版型縮放與對齊、單行 Radio UI、Job 切換、Project Export／Import、Preview／PNG／Thumbnail／Batch 既有流程及特殊 Logo zone 邊界。

## 新版正式工單 CSV Import 相容與完整專案 ZIP 命名 - 2026-08-20

Status：**Completed — Browser Validation／Legacy Regression／Jamie Manual Validation PASS**
Code Commit：`42bc8d28949d3152216eff4369fddde6751f8515`
Commit subject：`feat: support updated work order import and project zip naming`

### Root Cause

- 新版正式工單已改用 semantic headers 與新的欄位配置；既有 parser 仍以舊格式 `案件編號`／`版型`／`樣式` 等第一行 header 與 H6／H7:H11 Placement／Style 契約辨識，無法將新版 O／I／J／P／S 等欄位完整映射到既有 Job flow。
- 新版標題列有兩個清理後 exact `縮短網址`（S、U）；若後命中覆寫前命中，U 會蓋掉正式 QR URL source S。
- 正式「下載完整專案」最外層 ZIP filename 原本在 `batchRender()` 的下載邊界直接組成 `project_YYYY-MM-DD.zip`；本次是獨立 UX／Export Naming 調整，不是 ZIP／Persistence Architecture 改版。

### CSV Import Changed Behavior

- 新版 batch-level Placement 讀 H3；A 欄「曝光版位」不是 SPX AD Placement source。只接受既有四個 canonical Placement：`TVBN-智取店`、`TVBN-一般門市`、`智取店繳費機 BN`、`繳費機手機號碼輸入畫面下 BN`。
- Job mapping：O「曝光門市組別（SPX填寫）」=`jobId`、I「風格填寫」=`styleId`、K=`headline`、L=`subheadline`、M=`disclaimer`、P=商品素材 filenames、Q=Logo filenames、R=GD 輸出檔名。
- J 欄原廠視覺 trim 後只要非空，`parseJobsFromRows()` 即在建立 Job 前 skip 整列；不建立空 Job、不只略過文字，也不是建立後再刪除。
- 新版 QR URL 取標題列中第一個清理後 exact `縮短網址`（S）；U 欄第二個同名欄位及 T／V／W 等內部 QR 欄位不得覆寫。來源值仍寫入既有 `job.qrCodeUrl`，沿用 `BNQrCodeUrl.normalize()`、QR 產生、位置、尺寸、Render 與 Locked Visual Baseline。
- Legacy compatibility：舊 Placement／Job／Style／文字／素材 mapping、舊 H6 Placement／H7:H11 Style fallback，以及第一行 exact `QRcode` mapping 全部保留。

### Download Complete Project Naming

- 正式 UI「下載完整專案」最外層 ZIP filename 改為 `SPX AD_MM-DD.zip`，例如 `SPX AD_08-20.zip`。
- 日期來源仍沿用 `new Date().toISOString()`；未改成本地日期，也未新增 date／naming helper。
- 只修改 `batchRender()` 最終 `downloadBlob()` 的 filename expression。ZIP 內 PNG／JSON filename、數量、basename pairing、根目錄結構、Project State JSON／version 5、單張 PNG filename、單張暫存 JSON filename、`banners_YYYY-MM-DD.zip` 與未連接正式 UI 的 `exportProjectZip()` 全部不變。

### Validation / Scope Boundary

- 新版 CSV Browser Validation：Placement=`智取店繳費機 BN`；成功建立 POPUP-A／B／C 共 3 Jobs，Styles `07`／`08`／`02`；POPUP-D 因 J 欄為 `廠商素材` 完全不匯入；P 欄 products filenames 分別解析 2／3／2 筆，Q Logo filename 正常，S QR URL 正常並實際 Render QR Code，U 未覆寫 S；Browser Console error 0。舊版 CSV regression PASS。
- 測試未提供相符 PNG 素材資料夾；因此只確認 P／Q filename parsing 與既有 matching flow，不宣稱新版商品／Logo 實際圖片 Render PASS。
- 實際下載 `SPX AD_08-20.zip`，可正常開啟／解壓；根目錄包含 POPUP-A／B／C 各一份 PNG 與同 basename JSON，共 6 檔。每份 JSON 為 Project State version 5 且只包含 1 個 Job；單張 PNG／單張暫存 JSON 下載 PASS；Browser Console error 0。
- 只修改 `src/app.js`。未修改 Project State schema／version、Placement Registry、Template／Style Architecture、Asset Resolver、Canvas、Render、QR Runtime／Visual Baseline、Photoshop Pipeline、SPX Helper、AI Workflow、Review Workspace、`qrcode-demo` 或其他 export/download logic。Jamie Manual Validation PASS。

## Job-scoped 商品影子開關 - 2026-08-07

Status：**Completed — Browser Validation 與 Jamie Manual Validation PASS**
Code Commit：`7c3bc27`
Commit subject：`feat: add job-scoped product shadow toggle`

### Root Cause

- 商品 Shadow 不是 CSS 或 Canvas Runtime filter；三商品與 Single Product 都在建立 render payload 時，依 Template `autoShadow` 呼叫既有 `autoApplyShadow()`，將 Shadow 烘焙進圖片 data URL 後再送入 Canvas。
- 過去 Template `autoShadow` 是唯一開關，因此 Direct Import、Photoshop approved assets 與手動換圖都會依正式流程自動加上商品影子，無法讓不同 Job 保存不同狀態。

### Changed Behavior

- Job root 新增 `productShadowEnabled`。新 Job 預設為 `true`；使用者可在目前 active Job 關閉或重新開啟商品影子，不同 Job 可保存不同狀態。
- 三商品（主品、左配品、右配品）與 Single Product 共用同一 Job 狀態；Person、Logo、背景與 Info Graphic 不受影響。
- Template `autoShadow === true` 且 `job.productShadowEnabled !== false` 時才呼叫既有 `autoApplyShadow()`；Job 關閉時直接使用 `autoTrim()` 結果。Direct Import、Photoshop approved assets 與右側欄手動換圖共用此判斷。
- 右側「商品圖」與「1人＋1品」Accordion 各有一顆狀態按鈕，皆讀寫同一個 Job boolean、共用同一 handler 與 UI update；切換 Job 時文字、enabled 狀態與 Canvas 一起更新。
- Canvas 切換沿用既有 approved product refresh flow，只更新圖片來源；不重設商品、不呼叫 `layoutProducts()`，不修改 id、position、z-order、位置、尺寸、旋轉或 `layoutState`／`layoutStates`。

### Persistence / Compatibility

- `productShadowEnabled` 直接保存於 Project State v5 Job root；下載單張暫存與完整專案內每個 Job 的 single-state JSON 都會保存此欄位。
- 匯入暫存會還原各 Job 狀態；新建與 restore 均使用 `value !== false`，因此舊 version 5 JSON 缺少欄位時預設開啟，明確保存的 `false` 不會被改回 `true`。
- Project State version 維持 `5`，未建立新的 schema version。

### Validation / Scope Boundary

- Jamie Manual Validation：Direct Import、Photoshop approved asset、三商品與 Single Product 開關／手動換圖、Job 切換、單張暫存匯出／匯入、單張 PNG、完整專案各 Job PNG／JSON 全部 PASS；Browser Console error 0。
- 商品位置、大小、旋轉、角色與前後順序不變；Person、Logo、背景、Info Graphic、QRCode 不受影響。
- 未修改 Shadow 演算法或視覺參數、`autoApplyShadow()`、Template `autoShadow`、Photoshop Automation、SPX Helper、Review Workspace、Approved Asset Resolver 或 `qrcode-demo`。

## SPX AD Banner 字型遷移至 WOFF2 - 2026-08-06

Status：**Completed — Browser Validation 與 Jamie Manual Validation PASS**
Code Commit：`df623db42faab41bf651e4cb226fd7c677b2f0cd`
Commit subject：`perf: replace TTF fonts with WOFF2`

### Root Cause / 目的

- 四個正式 Template 原本由 `fonts[].src` 指向 `.ttf` 字型；`js/canvas-entry.js` 動態建立 `@font-face` 時亦固定使用 `format("truetype")`。
- 本次屬於 Performance／Asset Format Migration，不是 Bug Fix、UX 或 Architecture 改版。
- 目的為降低 Browser 首次字型下載，以及 Canvas／Batch 第一次啟動時的字型傳輸成本；未建立正式時間基準，因此不宣稱提升特定秒數。

### Changed Behavior

- `templates/984x309/template.json`、`templates/1080x1920/template.json`、`templates/1599x1080/template.json`、`templates/3189x3992/template.json` 的 Regular／Medium／Bold 字型 URL 全部改為同名 `.woff2`。
- Canvas 動態 `@font-face` format hint 改為 `woff2`；既有 `document.fonts.load()`、`document.fonts.ready` 與 Canvas 初始化順序維持不變。
- `templates/template-registry.js` 透過正式 `scripts/build-template-registry.js` 重建。
- 三個 WOFF2 字型納入版本控制；三個已無 Runtime 引用的舊 TTF 字型已刪除。`assets/fonts/` 目前正式字型只有 Regular／Medium／Bold 三個 WOFF2。

### Performance Result

- Regular：約 17.4 MB → 7.5 MB，縮小約 57.0%。
- Medium：約 17.4 MB → 7.6 MB，縮小約 56.3%。
- Bold：約 17.4 MB → 7.7 MB，縮小約 55.5%。
- 三檔合計約由 52.2 MB 降至 22.8 MB；未宣稱頁面速度提升特定秒數。

### Validation

- 四尺寸 Canvas：984×309、1080×1920、1599×1080、3189×3992 全部 PASS。
- Regular 300／Medium 400／Bold 700 均成功載入；HTTP response Content-Type 為 `font/woff2`；TTF Runtime request 為 0；Browser Console error 為 0。
- 單張 PNG PASS；2 筆工單完整專案／Batch PASS。
- 舊 Project JSON、Project State v5 single-state JSON、Registry 離線載入邏輯全部 PASS。
- Jamie Manual Validation PASS。

### Scope Boundary

- 未修改字型 family、300／400／700 weight mapping、文字內容、尺寸、座標、換行或 Template 排版數值。
- 未修改 Style、Project State、JSON schema、Import／Export、Batch Render 或 html2canvas 邏輯。
- 未修改 Launcher MIME mapping、SPX Helper、Photoshop Automation、AI Workflow 或 `qrcode-demo`；不需要重新 Packaging SPX Helper。

### Known Issue

- `layout-runtime.js` 既有的 4 秒字型等待 timer，可能在字型已成功載入並完成 Capture 後仍顯示 false-positive warning。本次依 Scope 未修改；這不是 WOFF2 遷移造成的新問題。

## Review Workspace Close 恢復 Completion Screen - 2026-08-01

Status：**Completed — Browser Validation 與 Jamie Manual Validation 全部 PASS**
Code Commit：`7157b2a5294cbcc31e9dc84af32c424d7e288e18`
Commit subject：`fix: restore review completion screen on close`

### Root Cause / Changed Behavior

- 第一輪所有必要素材完成 Review 後，切換左側 Filter 會清除 Workspace 內的 Completion 顯示旗標並回到 Detail View；Review Decision、Pipeline State 與 Workflow phase 仍完整存在。
- 第一輪仍有 `needs_rerun` 時，右上角 Close 會被既有 `canClose()` guard 拒絕，但先前不會恢復 Completion Screen，導致「重新去背素材（N）」與「返回控制台」入口不可見。
- 修正後，上述唯一情況會回到既有 `all` mode、刷新既有素材清單並重新執行 Completion Screen render；不真正關閉 Workspace，使用者可再次操作既有 Completion actions。

### Scope Boundary / Validation

- 只修改 `js/asset-review-workspace.js` 的 `requestClose()`；未修改 `setReviewMode()`、Filter 行為、Completion Screen UI、Review Decision、Asset Pipeline、AI Workflow Orchestrator、`src/app.js` 或第二輪規則。
- Browser Validation：從「待重新去背」與「去背失敗」Filter 按 Close 均可恢復 Completion Screen；未完成 Review 的 Close guard、第一輪無 rerun 的正常關閉、第二輪關閉規則與 Browser Console error 0 全部 PASS。Jamie Manual Validation 全部 PASS。

## 右側欄手動 Master Layout 控制移除 - 2026-07-31

Status：**Completed — Browser Validation 與 Jamie Manual Validation 全部 PASS**
Code Commit：`a41913a93e4474a6ee3ebbb9ce0e3e0d9000a166`
Commit subject：`feat: remove manual master layout controls`

### Root Cause

- 「更新 Master Layout」與「套用 Master Layout」已不再作為正式 UI，避免使用者透過右側控制面板手動建立或套用 Master Layout。
- 兩個按鈕原本由 `ensureProductMasterControls()` 動態建立；若只隱藏或事後移除，Job／Template 切換時仍可能因初始化流程再次產生。

### Changed Behavior

- 右側控制面板不再建立「更新 Master Layout」、「套用 Master Layout」、兩者專用容器及 click listeners。
- 「恢復預設位置」維持原有顯示與操作，移除後不保留多餘空白容器。
- 底層 Master Layout capture／propagation 能力保留；Smart Layout Modal 與 Job／Template 切換時的自動 propagation 流程維持不變。

### Scope Boundary / Validation

- 只修改 `src/app.js` 的 `ensureProductMasterControls()`；未修改 Master Layout 演算法、Smart Layout Modal、Render Context、JSON／Project State、Canvas render 或 Photoshop Helper。
- 未修改 `updateProductMasterLayoutForActiveJob()`、`applyProductMasterLayoutForActiveJob()`、`captureProductMasterLayout()`、`propagateProductMasterLayout()`、`resolveSmartProductLayoutForMainCanvas()`，亦未修改 `selectJob()`／`selectTemplate()` 的自動 propagation 流程。
- Manual Validation：兩個按鈕不再顯示；「恢復預設位置」正常；Job／Template 切換不會重新產生按鈕；Smart Layout 自動 propagation 正常。Browser Validation 與 Jamie Manual Validation PASS。

## CSV 匯入版位預設 - 2026-07-30

Status：**Completed — Browser Validation 與 Jamie Manual Validation 全部 PASS**
Code Commit：`d9cf130e8cee6c0f95e520f39a4c5bc1e4d45607`
Commit subject：`feat: support placement defaults from CSV imports`

### CSV Contract / Mapping

- 實際入稿表 H6 是此次普通 CSV 匯入共用的 batch-level Placement；H7:H11 是各 Job 原有 Style。兩者共用 H 欄，但以完整合法字串區分。
- H6 不建立 Job；H7:H11 繼續沿用既有 Style parser 與兩位數正規化。
- Placement 只接受以下 exact mapping，不使用 contains、模糊比對或 UI 顯示名稱反查：

  | CSV 完整值 | placementId | 控制台 Placement |
  |---|---|---|
  | `TVBN-智取店` | `tvbn-smart-store` | `TVBN-智取店_1080x1920` |
  | `TVBN-一般門市` | `tvbn-standard-store` | `TVBN-一般門市_1599x1080` |
  | `繳費機手機號碼輸入畫面下 BN` | `payment-phone-banner` | `繳費機手機號碼輸入畫面下 BN_984x309` |
  | `智取店繳費機 BN` | `smart-payment-banner` | `智取店繳費機 BN_3189x3992` |

### Changed Behavior

- `resolveCsvImportPlacement(rows, colMap)` 從完整 rows 的 `colMap.styleId` 欄只解析一次合法 Placement，不修改 rows、Job 或 UI；找不到時回傳空結果。
- `importFile()` 在既有 rows／header 取得後解析 batch-level Placement，仍沿用 `parseJobsFromRows()` 建立 Jobs；重設 Workspace 後，只有合法 resolver 結果才將 preferred Placement 傳入首次初始化。
- `ensureWorkspaceReadyForJob()` 新增 optional `preferredPlacementId`。Preferred 只在 `activePlacement` 尚未建立且 Workspace 首次初始化時有效；ID 必須存在於 registry 且有可用 Template，否則完全沿用既有第一個可用 Placement fallback。無參數呼叫、Placement options 順序與 active Placement 已存在時的 short-circuit 均不變。
- CSV Placement 只是 Import Default，不是鎖定。匯入後版位下拉仍可自由切換，切換 Job 不會重新套用或鎖回 CSV 初始值。
- H6 空白或非法時不新增錯誤或警告，匯入照常完成並沿用既有 fallback。

### Scope Boundary / Validation

- 只修改 `src/app.js`；未修改 `parseCsvToRows()`、`findHeaderRow()`、`parseJobsFromRows()`、`createJob()`、`selectJob()`、Template、Style Runtime、JSON Schema／serializer／importer、Export、Asset Pipeline、Review Workspace、Direct Import、Canvas Engine 或 `qrcode-demo`。
- JSON Import／Export 不需修改，既有流程會自然保存與還原 Placement／Template／Style state。
- 實際 CSV 建立 5 筆 Jobs（`TVBN-A-1`～`TVBN-A-5`），初始 Placement 為 `tvbn-smart-store`，Styles 為 `01`／`02`／`05`／`07`／`10`。
- 四個合法 mapping、空白／非法 fallback、Placement 自由切換、Job 切換不鎖回、Browser Console error 0、無 stale Canvas transaction／額外 reload、`git diff --check` 與 Jamie Manual Validation 全部 PASS。

## 右側欄文字即時同步 Canvas - 2026-07-30

Status：**Completed — Browser Validation 與 Jamie Manual Validation 全部 PASS**
Code Commit：`40227ca17d7b5c1bc067c8b52f96686c8f7f6092`
Commit subject：`feat: replace manual text apply with live canvas sync`

### Root Cause

- 主標、副標、日期／警語原本在 `input` 時只執行 `updateCounters()` 與 `saveCurrentJobData()`；Canvas 更新仍需另外按「套用文字到模板」，才會進入既有驗證與 `sendRecord()`。

### Changed Behavior

- 移除「套用文字到模板」按鈕與對應 DOM reference／click listener。
- 三個文字欄位在非 composition 的每次 `input` 直接同步 Canvas，不加 debounce；`blur` 與 Enter 立即同步，Enter 不插入換行。
- `compositionstart` 後不送出中間字串；Enter 受欄位 composition flag、`event.isComposing` 與 `keyCode === 229` 保護；`compositionend` 立即同步最終文字。
- 新增小型共用同步入口與局部 boolean re-entry guard，只用於避免 `runBanwordCheck()` 經引擎改寫欄位並 dispatch input 時再次進入同一流程。
- 完整沿用 `runBanwordCheck()`、`banwordEngine`、`currentRecord()`、`validateRecord()`、`sendRecord()`；禁用語、自動替換、允許字元清理、數字／日期格式、Toast、8／7／14 字限制與 0.5 字算法未建立第二套規則。
- 驗證失敗時不送出非法 record，Canvas 保留最後合法內容；引擎改寫時，欄位、active Job 與 Canvas 均使用最終清理後內容。
- `sendRecord()` 保留 active Job 與有效 record guard，只針對 active Job 的三個文字欄位明確皆為空字串新增最小例外，允許送出空的 `bn-text` 以清空 Canvas。

### Render Cost / Scope Boundary

- 文字更新只影響目前 Job，透過既有 `bn-text` postMessage 局部更新 Canvas 文字節點；不觸發 iframe reload、Template 重建、圖片重新載入、FileReader、base64 轉換或新增 network request。
- 未修改 Canvas 文字排版、Template、Style、CSV 初始套用、暫存、素材、QRCode、Batch、Export、Project State schema／serialization 邏輯、Job List 架構、`renderJobList()`、`layout-runtime.js` 或 `qrcode-demo`。
- Browser Validation 全部 PASS；Jamie Manual Validation（含原生中文 IME composition、選字與 Enter）全部 PASS。快速輸入無明顯卡頓、閃爍或舊文字覆蓋新文字；Console error 為 0。

## 右側欄手動換圖 Commit 前驗證與失敗保護 - 2026-07-30

Status：**Completed — Static Check、Browser Validation 與 Jamie Manual Validation 全部 PASS**
Code Commit：`8cb7c27c71d664ececb6b57487e921a3f0c44839`
Commit subject：`fix: validate manual image replacements before commit`

### Root Cause

- Logo、商品圖、Person／Single Product 的手動換圖流程原本缺少一致的 Commit 前驗證；部分分支可能在圖片 decode 或預處理完成前先修改 runtime／Canvas state。
- 既有流程過度依賴副檔名或 `File.type`，無法可靠區分實際 WebP 內容但使用 `.png` 檔名、假 PNG 與損壞圖片。

### Fixed Behavior

- 每個檔案獨立執行 `validate → prepare → commit`；不建立多檔整批 transaction 或 rollback。檔名、Magic Number、decode、既有 autoTrim／shadow 與尺寸計算全部成功後，才進入既有素材、Canvas、Job state、`_manualRenderState` 與 Asset Pipeline Commit 流程。
- 單一檔案失敗時不移除或改變原圖；先前已成功的其他檔案維持成功，不因後續失敗回復。
- Picker 對使用者仍宣告 PNG。Runtime 不以副檔名或 `File.type` 作為唯一依據，依實際檔案內容只接受可辨識且能成功 decode 的 PNG 或 WebP；JPG／JPEG／GIF／BMP／AVIF、假 PNG、損壞或無法 decode 的圖片均拒絕。
- 替換已存在素材時，完整檔名必須完全一致，包含大小寫及副檔名。此限制不套用至空位置新增：Logo 空 slot、商品未滿三張且有合法空位、Person／Single Product 尚無素材時，保留既有新增能力。商品已滿三張或指定 slot 已被不同檔名占用時，不允許不同檔名覆蓋。
- 商品新增只處理本次 File；不重新 decode、autoTrim、套用 shadow 或重建其他既有商品的圖片資料與 Canvas payload。

### Error UI

- 錯誤顯示於對應 Upload Box 下方的紅色 transient inline message，不使用 Modal。再次選檔、成功換圖或切換 Job 時清除。
- 錯誤只存在 DOM，不寫入 Job、Project State、`_manualRenderState`、JSON 或 Download。
- 固定訊息：
  - 檔名不一致：`換圖失敗，檔名必須與目前素材完全一致。`
  - 格式不支援：`手動換圖僅支援已完成去背的 PNG，且檔名必須與要取代的圖片完全一致。`
  - 圖片損壞：`圖片損壞無法讀取，原圖片未被更換。`

### Scope Boundary / Validation

- 未修改 Download／Export／ZIP、Import、Batch Render、Project State schema、`_manualRenderState` schema、Canvas Contract／Canvas handler、Render Engine、Asset Resolver、Photoshop Automation，亦未修改 autoTrim、shadow、ratio、baselineRatio、sizeScale、position、zOrder 演算法。
- `node --check`、`git diff --check`、Browser Validation 與 Jamie Manual Validation 全部 PASS。單張 PNG、單張暫存 JSON、匯入暫存、完整專案與 Batch Render 回歸測試 PASS。

## SPX Helper macOS Local Packaging 0.6.2 - 2026-07-30

Status：**Completed — Build／Artifact Validation 與 Jamie Manual Validation PASS**
Packaging Commit：`3a8e925e773338491abb03b3c6cc7fdd60a0994f`（`chore: package macOS Helper 0.6.2`）
Functionality Commit：`f37d37e13b0770acab0559dae318576c82458971`（`fix: guard WebP content with PNG extension`）
Functionality Docs Commit：`eb8e67ce09405bda4d22de766faf14138afca271`（`docs: document WebP PNG mismatch guard`）
Cross-platform 0.6.2 context：Windows Packaging Commit `2099e22d9e2c7bdb685d903c893dded94f933b2f`；Windows Packaging Docs Commit `aa95d94d740ac646a19f73bce6a4d6a6a73c01ba`。

- Version Sync：Product Host `PRODUCT_VERSION`、`CFBundleShortVersionString`、`CFBundleVersion`、PKG package version、macOS packaging validator、installed-app validator 與 package receipt expectation 均為 `0.6.2`；PKG 輸出檔名為 `SPX Helper-0.6.2.pkg`。
- Deliverables：`SPX Helper.app` 與 `SPX Helper-0.6.2.pkg`。PKG SHA-256 為 `32b55924db02074c35292a03edd564f3b98032e74565e4f1f310c8fbe50dd596`。
- Identity／Install Contract：Bundle Identifier `com.spxad.helper`、Package Identifier `com.spxad.helper.pkg`、LaunchAgent Identifier `com.spxad.helper`、安裝位置 `/Applications/SPX Helper.app`、LaunchAgent `/Library/LaunchAgents/com.spxad.helper.plist`、`RunAtLoad = true`、無 `KeepAlive`、component overwrite action `upgrade` 與 `BundleIsRelocatable = false` 均維持既有正式值。
- Build／Artifact Validation：macOS static packaging validation、PyInstaller App build、App structural codesign verification、component plist validation、`pkgbuild`、`productbuild`、PKG expansion／metadata／payload validation 全部 PASS；Product Host lifecycle regression 29 項 PASS。
- Jamie Manual Validation：安裝、Menu Bar、Version `0.6.2`、無 Dock icon、無 Terminal window、`/ready`、LaunchAgent、package receipt `0.6.2` 與 Photoshop 2026 去背流程全部 PASS。WebP content + `.png` filename 正確標記為 `background_removal_failed`，mismatch 後續素材持續完成，Processed PNG／report／Matching／Review 流程 PASS。
- JSX Inclusion：Repository source、App bundle 與 PKG payload 的 `remove-background.jsx` 經 byte-for-byte `cmp` 與 SHA-256 驗證一致，共同 SHA-256 為 `796680519c488f53587d385a06785d3aac6059e4530953c598ec6e56ee8e89a7`。
- Local Build Limitation：本機沒有有效 Developer ID Application／Installer identity；App 使用 ad-hoc signature，PKG 未簽章，未執行 Developer ID signing、notarization 或 stapling。Gatekeeper `spctl` rejection 符合 local unsigned build 預期，不得記為正式簽章或 notarization PASS。
- Warnings：PyInstaller 僅有既有條件式、跨平台或 optional-module warnings；executable SDK version 對齊 bundled Python library 的訊息為 informational。無 Build Error，warnings 未影響 App build、structural verification、PKG validation 或 Product Host regression。
- Scope Boundary：Packaging Commit 只同步 macOS packaging 版本。未修改 `tools/photoshop/remove-background.jsx`、Browser、Runtime Contract、macOS Adapter、Manifest、Pipeline State、Review Workspace、UI、`qrcode-demo`、Windows MSI、Auto Update 或 Upgrade／Uninstall Phase 範圍。
- Delivery Status：macOS Packaging Commit 已建立，Jamie Manual Validation PASS；尚未 Push；尚未建立 Tag／Release；亦未上傳 PKG。

## Windows Photoshop 2026 WebP?PNG ???????? - 2026-07-30

Status?**Completed ? Jamie Manual Validation PASS**
Code Commit?`f37d37e13b0770acab0559dae318576c82458971`
Commit subject?`fix: guard WebP content with PNG extension`

### Fixed

- Windows Photoshop 2026 ????? `.png`?????? WebP?`RIFF....WEBP` magic bytes??????? `app.open()` ????? Crash?BEX64 / `0xc0000409`???? Crash ???? JSX ??? per-item catch????????? Run Report?
- `tools/photoshop/remove-background.jsx` ? `processItem()` ? `sourceFile.exists` ?????`app.open(sourceFile)` ??????????? Guard?? `.png` ??? magic bytes ? `RIFF....WEBP` ??????????????????????? Photoshop ???
- Guard ???? per-item catch?Run Report ?? `status: "error"`???????????? Browser?Runtime ??????????? `background_removal_failed`?Review Workspace ??????????????????

### Validation

- Jamie Manual Validation PASS?Windows Photoshop 2026 ?? Crash????????????? `background_removal_failed`?????????????????
- macOS ? Windows ??????? JSX ???????????

### Not Changed

- ??? Browser?Runtime?Windows Adapter?Manifest?Pipeline State?Review Workspace?UI?Packaging?Version ? `qrcode-demo`?

## AI Workflow 單向審核流程與 Header 狀態收斂 - 2026-07-30

Status：**Completed — Manual Validation 與 Code Review PASS**
Code Commit：`8eefbb0924121f3a199c547186306c5eeb722a31`
Commit subject：`feat: finalize AI asset review workflow`

- Workflow：正式流程固定為 Photoshop First Run → `FirstReview` →（有 Needs Rerun 時）Photoshop Rerun → `SecondReview` → `Completed`。Rerun 只能由 `FirstReview` 啟動；`SecondReview` 是最後一輪，不得建立第三輪 Rerun。`Completed` 後不得重新開啟 Review Workspace 或重新去背。
- Review Workspace：「略過」正式更名為「之後手動換圖」，仍寫入既有 `skipped` decision／state，不新增 decision。第一輪顯示核准／重新去背／之後手動換圖；第二輪只顯示核准／之後手動換圖，並由按鈕、decision guard、`R` 快捷鍵與 Orchestrator guard 共同阻止第二輪寫入 `needs_rerun`。
- Close Guard：First／Second Review 尚有未完成素材時，右上角「關閉」與 `Esc` 均不得離開，固定提示「請先完成全部素材審核後再關閉。」；第二輪完成判斷只依本輪 Needs Rerun 素材集合。
- Header：一般使用者入口順序更新為匯入 CSV、匯入暫存、匯入素材資料夾、自動去背匯入素材；素材審核入口初始隱藏，只在 `FirstReview`／`SecondReview` 顯示。Photoshop First Run／Rerun 實際執行 phase 顯示「處理中（N／N）」；`Idle`、CSV-only、Direct Import、`Completed` 不顯示素材審核或處理中。`Completed` 顯示不可點擊的綠色「AI 去背完成」，位置接在「已匯入工單（N）」之後。
- Text Status：Header 不再顯示「已套用文字」；既有 `bn-text` postMessage、文字套用與 Canvas Render 流程不變。
- Direct Import：維持既有獨立路徑，不啟動 SPX Helper／Photoshop／AI Workflow，不開啟 Review Workspace，也不提供 Review／Rerun 入口。
- Validation：A1、A2、A3、B1、B2、B3、C1、C2、C3、D1、E1、E2 全部 PASS；Code Review、三個修改 JS 的 `node --check` 與 `git diff --check` 均 PASS。
- Scope Boundary：未修改 CSV Import、Direct Import 資料處理、`asset-pipeline-state.js`、Photoshop Runtime／Adapter／JSX、Manifest schema、Canvas Render、`bn-text` postMessage、Import／Export、Project State／Persistence、Multi Job／Queue、手動換圖既有流程、Build／Packaging／安裝。

## 匯入素材資料夾（Direct Import）- 2026-07-29

Status：**Completed — Jamie Manual Validation 全部 PASS**
Code Commit：`d5a22c86f203d1b5c795d808b1f6eb700a9c13d4`
Commit subject：`feat: add direct transparent asset import`

- Header：新增一般使用者入口「匯入素材資料夾」，作為既有「選擇素材資料夾 → SPX Helper → Photoshop → Processed → 素材審核」之外的第二條獨立素材入口，不取代原流程。
- Input Contract：適用於已完成去背、四周透明的 PNG；資料夾結構與檔名規則必須和正式素材資料夾相同。兩個入口共用既有正式資料夾掃描與 filename normalization；Direct Import 略過非 PNG，不轉檔、不去背。
- Runtime Flow：Direct Import 建立既有 `assetIndex`、`assetPipelineState` 與 `processedAssetIndex`，沿用 `importProcessedAssets()` Matching；只有確實 matched 且存在 runtime handle 的 records 會設為 `approved`，直接進入既有 Approved Asset Runtime。
- Bypass Boundary：Direct Import 只要求資料夾 read permission，不啟動 SPX Helper、Photoshop 或 AI Workflow，不建立 `Processed`，不開啟 Review Workspace，也不進入 Needs Rerun／Rerun。
- Shared Rendering：Resolver 之後完全沿用既有 Asset Resolver、autoTrim、Shadow、Canvas、手動換圖、Job 切換、PNG 輸出、單張暫存與完整專案流程。
- Scope Boundary：未修改 `BNAssetResolver`、`BNAssetRenderPayload`、Review Workspace、Photoshop Automation、SPX Helper、任何 `ai-workflow` 模組、Project State v5 schema 或 `qrcode-demo`。
- Validation：Jamie Manual Validation 全部 PASS，包含 Direct Import、不啟動 SPX Helper／Photoshop、不開啟素材審核、不建立 Processed、三商品、1人＋1品、Logo、autoTrim、Shadow、初始尺寸／位置、手動換圖、Transform 保留、Job 切換、PNG 輸出、單張暫存、完整專案、暫存匯入還原及原 Photoshop 流程。

## 素材審閱在 Processed 不可用時顯示 Original - 2026-07-29

Status：**Completed — Jamie Manual Validation PASS**
Code Commit：`c21c79e5e762598a35d6368fff5013ffd6ee21df`
Commit subject：`fix: show original for failed review assets`

- Root Cause：Review Workspace Detail 原本以 all-or-nothing 方式同時等待 Original 與 Processed；Processed resolver reject 會連帶阻止已成功取得的 Original 建立 Editor。Editor Session 也固定以 `processed` 作為初始 `viewMode`，因此沒有可用 Processed source 的去背失敗素材會在中央預覽顯示空白。
- Detail Loading：`renderDetail()` 將 Processed resolver 失敗視為空來源；只要 Original resolver 成功，仍建立 Editor。Original resolver 失敗維持既有 Detail 載入錯誤處理。
- Initial Source：`createSession()` 在 Processed source 有效時仍預設顯示 Processed；Processed 不存在或為空時，自動以 Original 作為初始來源，`currentImage` 對應實際可用來源。
- Race / Existing Behavior：既有 `loadSeq`／disposed 防競態保護保留，快速切換素材時 stale result 仍不會覆寫目前選取素材。Original／Processed 切換契約、Session 資料結構、Navigator、Decision、Crop、Eraser 與其他 Review 流程均未修改。
- Scope Boundary：只修改 `js/asset-review-workspace.js` 的 `renderDetail()` 與 `js/asset-edit-session.js` 的 `createSession()`；未新增 cache、timeout、retry 或資料欄位，未修改 AI Workflow、Photoshop、Helper、Pipeline、Manifest、Import、Download、Job、Canvas、CSV 或任何 Locked 規格。
- Validation：正常 Processed 素材仍預設顯示 Processed；沒有 Processed 的去背失敗素材直接顯示 Original；Processed resolver 失敗時 Original 成功仍建立 Editor；快速切換、Original 模式 Crop／Eraser 禁用狀態與 Decision Area 既有 Locked 行為均由 Jamie Manual Validation 確認 PASS。

## Review Workspace 新增略過決策並移除 Undo - 2026-07-29

Status：**Completed**
Code Commit：`c2151987fae163d6e1c8af7f660f2823908846ca`
Commit subject：`feat: add skipped review decision`

- Review Decision：正式決策值由 `approved`／`needs_rerun` 擴充為 `approved`／`needs_rerun`／`skipped`；Decision Area 三顆按鈕固定為「核准／重新去背／略過」，Detail 與 Completion Screen 的「撤回上一個決策」及其 runtime snapshot／restore 流程已完整移除。
- Skip Behavior：按下「略過」後寫入 `status: "skipped"` 與 `review.decision: "skipped"`，保留既有 Auto Next，並視為目前 Project 已完成 Review 的 Terminal State；重新開啟 Review Workspace 後仍不可改回其他決策。
- Queue / Rerun：`skipped` 不加入 Needs Rerun、不計入「重新去背素材（N）」、不出現在第二輪 Review。Rerun Manifest 維持既有 `getNeedsRerunAssets()` 流程與 schema，不新增 Skip 專用欄位或判斷。
- Manifest：完整 Photoshop Manifest 僅在既有素材選取流程中排除 `status === skipped`；Manifest schema、欄位、命名與其他素材選取規則不變。同一 Project 的 skipped 永遠不再送入 Photoshop。
- Project State：Project State 維持 version 5，未新增 Object 或 Flag；single-state／Project JSON 匯出與匯入會保留 `status: "skipped"` 與 `review.decision: "skipped"`。匯入新 CSV 會先清空舊 Pipeline State 並建立新 Project，不沿用上一個 Project 的 skipped。
- Manual Replace：skipped 素材仍可沿用控制台既有手動換圖；換圖會移除舊 processed asset，但保留 skipped status 與 review decision，不重設為 `pending`，也不修改 `_manualRenderState` 架構。
- Scope Boundary：本次只修改 Browser 端 Review Workspace、Asset Pipeline、Manifest、Project JSON 串接與對應 UI cache key；未修改 SPX Helper、Python Runtime、Photoshop JSX、Windows／macOS Helper、Ready／Execute／Status Contract、Packaging 或 Installer。
- Validation：`node --check`、`git diff --check`、Decision／Persistence／Import／Manifest 自動驗證、Review Workspace Auto Next／第二輪排除／重開 Terminal State／Keyboard Guard Browser 驗證均 PASS。

## Windows SPX Helper Local Packaging 0.6.2 - 2026-07-30

Status: **Completed ? Local Packaging, MSI Install, and Jamie Manual Validation PASS**
Packaging Commit: `2099e22d9e2c7bdb685d903c893dded94f933b2f` (`chore: package Windows Helper 0.6.2`)

- Deliverables: PyInstaller onedir bundle and `SPX Helper-0.6.2-x64.msi`.
- MSI identity: Product Name `SPX Helper`; Product Version `0.6.2`; UpgradeCode `{0E9BD5FB-A6F1-472B-8B6B-A395BDEDC941}` unchanged.
- Payload integrity: bundle and MSI payload include `photoshop/remove-background.jsx`. The repository and bundle match after CRLF-to-LF normalization at SHA-256 `796680519c488f53587d385a06785d3aac6059e4530953c598ec6e56ee8e89a7`; MSI File table confirms `remove-background.jsx` is included.
- Included behavior: code commit `f37d37e13b0770acab0559dae318576c82458971` guards `.png` filenames whose magic bytes are `RIFF....WEBP` before `app.open()`. Windows Photoshop 2026 no longer crashes; the affected asset follows the existing `background_removal_failed` path, later assets continue, and Review Workspace behavior is unchanged.
- Validation: MSI Install PASS; Apps & Features `0.6.2` PASS; Helper Ready PASS; Photoshop 2026 Remove Background PASS; Existing Transparency Skip remains included.
- Build: Error 0. WiX emitted only the existing WIX1076 / ICE90 warning; PyInstaller optional-module warnings did not affect the build.
- Scope: Phase 2 architecture was not redesigned; Runtime Contract, Adapter architecture, WiX UpgradeCode, Installer Flow, Browser, Manifest, Pipeline State, Review Workspace, UI, and `qrcode-demo` remain unchanged. WiX `obj/` is an ignored intermediate, not a deliverable.
- Release state: no new Tag or GitHub Release was created, and the Windows MSI was not uploaded.

## 已有有效透明背景素材略過 Remove Background - 2026-07-28

Status：**Completed — Jamie Manual Validation PASS**
Code Commit：`af30a4106b82e5661ae72d768f6af1141ad632fb`
Commit subject：`feat: skip background removal for existing transparency`

- Behavior：非 Logo 素材由 Photoshop 開啟後，先以 Photoshop 原生 transparency selection、暫存 Alpha Channel 與 histogram 判斷是否已有有效透明背景；命中時只略過 Remove Background Quick Action 與 Select Subject + Layer Mask fallback，仍儲存對應 Processed PNG 並以 `status: "success"` 寫入 Run Report。
- Detection：判斷依實際影像透明內容，不依副檔名。單一抗鋸齒像素、陰影或極少量半透明像素不足以命中；不透明 PNG 與 JPG 仍沿用既有去背流程。判斷不成立或無法判斷時，也沿用既有 Remove Background／Select Subject fallback 與 failure contract。
- Run Report：有效透明背景使用 `background: { attempted: false, removed: false, method: "existingTransparency", error: "" }`；Logo 原有 `method: "copy"` 規則不變，普通去背仍為 `removeBackground` 或 `selectSubjectLayerMask`。
- Preserved Flow：素材仍完整經過 Manifest → Upload → Photoshop 開圖 → Save PNG → Run Report success → Runtime Result → Browser Fetch → `Processed/` 寫入 → Matching → Review Workspace。First Run 與 Needs Rerun 共用相同行為，後續 Download、Render、Import／Export 不受影響。
- Cleanup：檢查只在不儲存的 duplicate document 上進行；selection、暫存 Channel 與 duplicate 均完成清理，不永久修改來源文件的圖層、尺寸、色彩或 Alpha。
- Scope Boundary：只修改 `tools/photoshop/remove-background.jsx`；未修改 Browser、Python Runtime、macOS／Windows Adapters、Manifest／Runtime API、Review Workspace、Asset Resolver、Download、Import／Export、Render Context、Packaging 或 `qrcode-demo`。
- Validation：透明 PNG `existingTransparency` PASS；JPG `removeBackground` PASS；不透明 PNG `removeBackground` PASS；Logo `copy` PASS；Processed PNG、Review Workspace、JSX Syntax 與 Jamie Manual Validation PASS；Runtime Contract 60/60 PASS。
- Packaging Status：SPX Helper 正式交付版本已修正為 `0.6.1`，重新完成 macOS Local Packaging 並建立 `SPX Helper-0.6.1.pkg`；本輪不安裝新版 PKG。Repo、App Bundle 與 PKG Payload 內的 `remove-background.jsx` SHA-256 完全一致；既有 Helper 啟動、Existing Transparency、JPG、不透明 PNG、Logo、Runtime Contract 與 Packaging Manual Validation 結果均維持 PASS。

## SPX Helper macOS Local Packaging 0.6.1 - 2026-07-28

Status：**Completed — Local Packaging／Jamie Manual Validation PASS**

- Version Correction：原先將本次 SPX Helper 設為 `0.5.5`，但該編號與既有 GitHub `v0.5.5` Release 衝突，且目前最新既有 Release 已為 `v0.6.0`。因此使用新增修正 Commit 將正式版本改為 `0.6.1`，不 reset、amend、rebase 或改寫任何已 Push Git 歷史；`CFBundleShortVersionString`、`CFBundleVersion` 與 PKG metadata 同步為 `0.6.1`。
- Deliverables：重新建立 `SPX Helper.app` 與 `SPX Helper-0.6.1.pkg`；本輪不安裝新版 PKG。既有安裝與 Helper 啟動驗證結果維持 PASS。
- JSX Chain：Repo、App Bundle、PKG Payload 內的 `tools/photoshop/remove-background.jsx` SHA-256 均為 `467bb19a80850c6a63fe1a40d469727ea396b1d629019b934cffc7e905b3f8fc`。
- Validation：Existing Transparency `existingTransparency` PASS；JPG PASS；Opaque PNG PASS；Logo copy PASS；Runtime Contract PASS；Local Packaging PASS；Jamie Manual Validation PASS。
- Preserved Identity：Bundle Identifier `com.spxad.helper`、Package Identifier `com.spxad.helper.pkg` 與 `/Library/LaunchAgents/com.spxad.helper.plist` 均未改變。
- Scope Boundary：未修改 Runtime、Adapter、Browser、Review Workspace、Workflow、UI、Installer Flow、Signing 或 Notarization；本次尚未 Push、建立 `v0.6.1` Tag 或 GitHub Release。

## 1人＋1品 Person 垂直位置微調與重設 - 2026-07-22

Status：**Completed — Jamie Manual Validation PASS**
Code Commit：`f890e73d8372dd2736a7e2eac48486901aa0ca2e`
Commit subject：`fix: add person vertical position controls`

- Interaction：1人＋1品 Person 可在 Canvas 上下微調；X 軸固定，不提供縮放、旋轉或 Transform handles。人物不得向上超過 Template 原始預設 top，往下移動不新增限制。
- Reset：右側 1人＋1品「恢復預設位置」現在同時支援 Person 與既有 Single Product；Person 只重設 `top` 至 Template 預設位置，Single Product 原有 reset 行為不變。
- Manual Replace：手動更換 Person 圖片仍沿用既有 autoTrim、尺寸、比例與適配方式；換圖後人物回到 Template 預設 top，不保留換圖前的垂直微調位置。
- Persistence：Person 拖曳完成、Reset 與手動換圖重設後均同步既有 layout state；Job 切換、下載與暫存匯入沿用既有 Person `left`／`top` 還原資料，不新增 schema。
- Boundary：未修改 Single Product 行為、JSON schema、Render Context、Download、autoTrim、人物圖片來源／尺寸／比例或 Template JSON。
- Validation：人物初始位置、Y-only 移動、上方限制、X 軸固定、Reset、手動換圖後重設、Job 切換、尺寸／比例／透明裁切與其他操作均由 Jamie Manual Validation 確認 PASS。

## Imported Job 切換後保留使用者最後選擇 Style - 2026-07-22

Status：**Completed — Jamie Manual Validation PASS**
Code Commit：`f19364d2fe4aa8f8652c36abbb7f8f2a851765ae`
Commit subject：`fix: preserve imported job style selection`

- Bug：從下載完整專案取得的 single-state JSON 匯入後，使用者更換 Style 雖會立即更新 selector 與 Canvas，但切換至其他 Job 再切回時，Style 會恢復成匯入當下的舊值。
- Root Cause：Imported Job 同時保存目前 runtime `job.styleId` 與匯入快照 `job._importedRenderContext.styleId`；`selectStyle()` 原本只更新前者，而 `selectJob()` 切回時會重新使用後者，令舊 Style 覆寫使用者的新選擇。
- Fix：`selectStyle()` 正規化並更新 `job.styleId` 後，若 Job 存在 `_importedRenderContext`，同步令其 `styleId` 等於目前 `job.styleId`。
- Boundary：只修正 Imported Job 的 Style 保存；未修改 Placement、Template、Import schema、Render Context 架構、`layoutStates`、Download／Export 或普通 CSV Job。
- Validation：Imported Job 更換 Style、切換 Job 再切回、Style selector、Canvas Style 與不恢復舊 Style均 PASS；普通 CSV Job 流程正常。Jamie Manual Validation PASS。

## 1人＋1品手動換圖後商品圖 Accordion 誤展開修正 - 2026-07-21

Status：**Completed — Jamie Manual Validation PASS**

- Root Cause：`handlePersonProductFiles()` 完成 Person／Single Product 手動換圖後，最後一次呼叫 `updateTemplateModeLabel()` 未帶入 `person_product` mode；Plugin 隨後以預設 accordion mode 再套用共用 defaults，覆寫先前正確的 1人＋1品狀態並誤將商品圖區域展開。
- Fix：只將該函式結尾改為 `updateTemplateModeLabel('person_product')`，讓手動換圖完成後仍維持 1人＋1品模式的既有 accordion defaults：商品圖收合、1人＋1品展開。
- Boundary：未修改手動換圖、`_manualRenderState`、autoTrim、Shadow、Canvas broadcast、Approved Asset invalidation、Job 切換／restore、三商品流程或共用 accordion 架構。
- Validation：初始載入、Person 手動換圖、Single Product 手動換圖、Job 切換與三商品版型均由 Jamie Manual Validation 確認 PASS。

## 匯入暫存支援多選 JSON 與 Atomic Append - 2026-07-21

Status：**Completed — Jamie Manual Validation PASS**

- Import：`匯入暫存` 現在支援單選或多選 JSON；每份檔案必須是只包含一個 Job 的 single-state，並各自建立一個新 Job。每批檔案先依完整檔名 Natural Sort，再 append 至既有 Job List 尾端，不覆蓋或重排既有 Workspace；完成後選取本批第一個新增 Job。
- Restore：每份 JSON 的 Placement、Template、Style 會保存為該 imported Job 的 runtime-only context，並在 `selectJob()` 建立 Render Context 前套用；`layoutState`／`layoutStates` 仍沿用既有資料與查找規則，因此多個不同尺寸的 imported Jobs 可各自恢復下載當下狀態。普通 CSV Workspace／Job 維持原有 global context 行為。
- Collision Preflight：匯入前會一併檢查本批與現有 Workspace 的 raw assets、processed assets、pipeline identity 與 embedded export filename；同 normalized filename 且同 data URL 可共用，同名但內容不同則拒絕整批，不覆蓋、不自動改名或建立 alias。
- Atomicity：所有檔案完成排序、讀取、parse、schema/version、single-job、asset／pipeline staging 與 collision preflight 後才一次 append；任何一項失敗時，jobs、assets、pipeline state、active Job、Job List 與 Canvas 均不留下部分結果。
- Boundary：只調整 JSON Import；未修改 JSON schema/version、Download／Export、Asset Pipeline module、Resolver、手動換圖、普通 CSV Import、Canvas Render 或 Photoshop Pipeline。
- Validation：多批 append、Natural Sort、逐 Job Placement／Template／Style 與 `layoutStates` restore、collision reject、atomic failure、普通 CSV Workspace 保護均完成 Jamie Manual Validation，結果 PASS。

## 下載完整專案改為逐 Job PNG／Single State JSON 配對 - 2026-07-21

Status：**Completed — Browser Validation／Jamie Manual Validation PASS**
Code Commit：`d16ffaa64d1bdae98bf76972de4077e0d2e92375`
Commit subject：`feat: export per-job state in project zip`

- Export：下載完整專案不再建立一份多 Job Project JSON；每個成功 Job 會輸出同 basename 的 PNG 與 version 5 single-state JSON，例如 `AD_01.png`／`AD_01.json`。每份 JSON 只包含該 Job、可直接使用既有「匯入暫存」開啟，且不包含 `jobs[].thumbnail`。
- ZIP：根目錄只包含成功完成的 PNG／JSON 配對，不建立 Assets、Processed、Thumbnail、Hidden、Manifest 或其他子資料夾，也不再輸出日期命名或 `project-state.json` 的單一 Project JSON。
- Transaction：每組 PNG 與 JSON 來自同一次已完成的 Canvas transaction；單一 Job 的 PNG 或 JSON 任一失敗時不加入殘缺配對，其餘 Job 繼續處理，完成或取消後恢復下載前的 active Job。
- Compatibility：每份 JSON 沿用既有 single-state schema、素材與還原資料；未修改 JSON schema/version、正式「下載單張暫存」、匯入暫存、Asset Resolver、Crop／Eraser／Shadow 或 Photoshop Pipeline。
- Validation：ZIP 結構、逐 Job single-state、同檔名不同內容隔離、素材／layout 還原、失敗／取消與 active Job 恢復均通過 Browser Validation；Jamie Manual Validation PASS。

## 下載單張暫存移除縮圖資料與同步輸出檔名 - 2026-07-20

Status：**Completed — Browser Validation／Jamie Manual Validation PASS**
Code Commit：`2c7dca06146b414ec23f29df94d190d8d09d457d`
Commit subject：`fix: remove thumbnail from single state export`

- JSON：`exportSingleState()` 產生的 single-state JSON 不再包含 `jobs[].thumbnail`，並移除原本專為該欄位執行的 on-demand Canvas capture。只刪除此次最終 export state 的 thumbnail，不修改原始 Job。
- Filename：單張暫存 JSON 與單張 PNG 使用相同 basename，只將副檔名改為 `.json`；例如 `Banner_A.png`／`Banner_A.PNG` 對應 `Banner_A.json`，無副檔名時附加 `.json`，空 `outputFilename` 使用 `banner.json`。
- Preserved：`assets.*[].dataUrl`、processed asset data、`layoutState`、`layoutStates`、手動換圖、Crop、Eraser、Shadow 與其他可還原資料全部保留。
- Validation：JSON 不含 `jobs[].thumbnail`、重新匯入單張暫存與單張 PNG 下載均 PASS；Browser Console errors 0，Jamie Manual Validation PASS。
- Boundary：只修改 `exportSingleState()`；未修改 `serializeJobBase()`、`buildProjectState()`、`cloneJobForExport()`、匯入暫存、完整專案、Batch Download、單張 PNG 或其他 JSON 流程。本次不是 Project State schema 改版，也不是移除整套 Thumbnail 系統。

## 左側 Job List 鍵盤導航 - 2026-07-20

Status：**Completed — Browser Validation／Jamie Manual Validation PASS**
Code Commit：`b6d2b8f41015d56f1fd207dcba1145b40ede96ca`
Commit subject：`feat: add keyboard job navigation`

- Navigation：一般控制台按 `ArrowUp`／`ArrowDown` 會依 `jobs` array 順序切換上一個／下一個 Job，沿用既有 `selectJob()` 與 Canvas load transaction；首尾不循環，沒有 Job、只有一個 Job 或 active Job 無效時不執行。
- Scroll：真正切換後只調整 `el.jobList.scrollTop`，讓 active Job Card 留在左側 Job List 可視範圍內，不捲動整個頁面。
- Guards：input、textarea、select、button、`role=button`、contenteditable、Main Canvas iframe，以及既有 Modal、Editor、Review Workspace、Crop／Eraser等模式不切換控制台 Job。素材審核選單開啟時仍可切換；素材審核按鈕取得焦點時由 button guard 保護。原有 Escape 與其他快捷鍵不變。
- Validation：一般導航、首尾邊界、大量 Job 左側局部捲動、快速連按後 active Job／欄位／Main Canvas 一致均 PASS；Browser Console errors 0、`node --check src/app.js` 與 `git diff --check` PASS，Jamie Manual Validation PASS。
- Boundary：本次不是新的快捷鍵系統，未新增快捷鍵設定或其他快捷鍵；未修改 Job 排序、Project State、`layoutStates`、Main Canvas Render、Thumbnail、下載、Batch Render 或 Photoshop Pipeline。

## 左側 Job List 縮圖移除 - 2026-07-20

Status：**Completed — Browser Validation／Jamie Manual Validation PASS**
Code Commit：`b67604b037f553fb1ac76d7e320acaa9a6afd970`
Commit subject：`feat: remove job list thumbnails`

- UI：左側 Job Card 不再顯示縮圖、placeholder、loading shimmer 或縮圖內 validation dot；保留原本三行文字資料、Job 點擊、active 狀態、排序、刪除與 `selectJob()` 行為。第一行樣式不變；第三行改為 `12px`、`var(--text-primary)` 與一般字重。
- Runtime：一般操作不再執行只供左側 Job List 使用的 Quick Thumbnail、Active Job Thumbnail Canvas capture、Hidden iframe Thumbnail Queue、Thumbnail DOM 更新與因此觸發的列表重建。
- Preserved：該次 Commit 保留 `captureThumb()`、`exportSingleState()` 的 on-demand thumbnail、`batchRender()` 由正式輸出 PNG 建立 `job.thumbnail`、Project State thumbnail 欄位與 import 相容、`generateJobThumbnail()` 函式及既有 cache 資料結構；後續 `exportSingleState()` 的 on-demand thumbnail 與輸出欄位已由 Commit `2c7dca0` 獨立移除。缺少素材的 validation panel 仍保留；只有縮圖內 validation dot 隨縮圖移除。
- Boundary：未刪除整套 Thumbnail 系統，未處理或宣稱縮小單張暫存／完整專案；該次 Commit 未實作鍵盤上下鍵切換 Job，後續已由 Commit `b6d2b8f` 獨立完成。Main Canvas、Resolver、Render Context、`layoutStates`、Project State schema、正式下載輸出、Batch Render 與 Photoshop Pipeline 均未修改。

## Logo／商品圖素材列編輯按鈕移除 - 2026-07-19

Status：**Completed — Browser Validation／Jamie Manual Validation PASS**
Code Commit：`4a65c1981187ca38784a35cf9b004e0fd284ae2b`
Commit subject：`fix: remove logo and product edit buttons`

- UI：移除右側欄 Logo 與商品圖素材項目的「編輯」按鈕。
- Boundary：Editor 程式與圖片處理能力完整保留；未修改 Upload、手動換圖、商品排序、素材移除、Job Restore、Download、Render、Runtime、State、資料結構或其他圖片流程。

## Upload Panel stale hint rendering 修正 - 2026-07-19

Status：**Completed — Browser Validation／Jamie Manual Validation PASS**
Code Commit：`e44f65879e3140ba87ecb4c49f5171d291d5e98d`
Commit subject：`fix: remove stale upload panel hint rendering`

- Root Cause：Products 與 1人＋1品的提示文字 DOM 容器先前已移除，但 `updateMutualExclusion()` 仍分別以 `prodDrop.nextElementSibling`、`ppDrop.nextElementSibling` 尋找 `prodHint`／`ppHint`。實際 sibling 已變成 `#bn-prod-list` 與「恢復預設位置」Reset button；後續 `textContent` 寫入因此覆寫商品清單 DOM 與 Reset button 文字。
- Fix：只移除失效的 `prodHint`／`ppHint` lookup、文字與顏色寫入；未修改商品排序、商品角色判斷、`*人`／`*品` 角色判斷、Upload、Reset、雙向互斥或其他架構。
- UI Result：商品上傳後，商品列表與編輯／移除／▲／▼排序操作正常保留；Products 與 1人＋1品的舊提示文字不再顯示，且不保留額外空白；兩區「恢復預設位置」按鈕與雙向互斥維持正常。
- Validation：`node --check js/bn-editor-plugin.js` PASS、`git diff --check` PASS、Browser Console errors 0、Codex Browser Validation PASS、Jamie Manual Validation PASS。
- Boundary：本次是 UI Bug Fix，不新增功能、不修改 Architecture；Code Commit 只修改 `js/bn-editor-plugin.js`。

## 手動換圖跨 Job 保留與 Products Render Race 修正 - 2026-07-19

Status：**Completed — Browser Validation／Jamie Manual Validation PASS**
Code Commit：`4ff252f89a5a6662084abe5bb4fb43e3907e56dc`
Commit subject：`fix: preserve manual assets across job switches`

- Root Cause：手動換圖只更新 Canvas DOM 與 `_bnProducts`／`_bnPerson`／`_bnSingleProd` globals，沒有保存到該 Job。切換 Job 時 globals 被清空，切回後重新依 Approved processed asset／original `assetIndex` 建立 payload，因舊 Approved record 已正確失效化，最後回到原始圖片。Products 另有非同步 render race：快速切換時，較早 Job 的 render 可能在 `await` 後繼續寫入目前 Canvas。
- Fix：`src/app.js` 新增 Job-scoped、runtime-only `_manualRenderState`，只保存同一 Job、相同 filename、role／slot 的最終手動 render source 與該素材類型必要尺寸欄位。既有 payload 完整建立後套用同一個 overlay，再依原順序套用 `layoutStates`；沒有 manual entry 的素材仍完整沿用 Approved processed asset → original `assetIndex` 流程。
- Products race：`applyProductsToCanvas()` 的三商品 render 固定綁定呼叫時的 `job`、`loadSeq` 與 `frameWindow`；每個非同步階段後及 globals／message 寫入前檢查 transaction 是否仍有效。Stale render 直接停止，不得清空或覆寫 `_bnProducts`，也不得送出 `bn-product-add`。
- Validation：Products、Person、Single Product 手動同檔名換圖後切換 Job 再切回，圖片均正確保留；Products 的大小、位置、旋轉與 z-order 正確，Single Product 未再放大。Products 快速切換完成後不再被原始／processed asset 覆蓋。Jamie Manual Validation：**PASS**。
- Boundary：只修改 `src/app.js`；未修改 plugin、globals shape、autoTrim、autoShadow、Crop、Eraser、Shadow Editor、Template defaults、`layoutStates`、Approved Asset Resolver、Render Context、Photoshop Pipeline 或 Project State schema。`_manualRenderState` 不處理重新整理頁面後的永久保存。

## Phase 3 macOS Packaging Bug Fix - 2026-07-18

Status：**Completed — Jamie Manual Validation PASS**
Code Commit：`781df79c232a9644cc0bd69653e390ef70d12964`
Commit subject：`fix: launch macOS helper through LaunchAgent`

- Root Cause：PKG `postinstall` 直接使用 `launchctl asuser ... /usr/bin/open "/Applications/SPX Helper.app"` 啟動 Helper，導致 process 繼承 PackageKit 的 `PKInstallSandbox`、`INSTALLER_TEMP`、`INSTALLER_PAYLOAD_DIR`、`SCRIPT_NAME=postinstall` 與 installer `PWD`。Installer 清除 sandbox 後，`POST /execute` 在 `_create_workspace()`／`tempfile.mkdtemp()` 拋出 `FileNotFoundError`，回傳 HTTP 400 `manifest_invalid`。
- Fix：移除 `APP_PATH` 與 `/usr/bin/open`，保留既有 LaunchAgent bootstrap，改以非強制 `launchctl kickstart` 啟動 `gui/$CONSOLE_UID/com.spxad.helper`。不使用 `kickstart -k` 或 `bootout`，不新增 `KeepAlive`；`RunAtLoad = true`、Menu Bar Quit 與 Login Startup 行為不變。
- Validation：shell syntax、macOS static validator、local PKG build、Clean Install 全部 PASS。安裝後 LaunchAgent job running，Helper process／`127.0.0.1:8901` listener 各一，`/ready` 200，正常使用者 `TMPDIR` 存在，environment 不含任何 installer variables。
- Jamie Manual Validation：以正式 GitHub Pages 匯入 5 筆工單、處理 22 個素材，SPX Helper → Adobe Photoshop → Processed PNG 全流程 PASS；安裝後不需手動 Quit 或重新啟動 Helper。
- Scope：只修改 macOS Packaging `postinstall` 與 static validator；未修改 SPX Helper Core、Runtime、Adapter、Browser API、Frontend、Photoshop Automation、Windows Packaging 或 Product Host version。Phase 4、Phase 5 尚未開始。
- Release 狀態不變：Developer ID Application／Installer signing 與 Apple Notarization 尚未驗證；最新正式 Git Tag 仍為 `v0.5.5`，本次不建立 Tag。

## SPX Helper Runtime Productization — Phase 3 macOS Packaging - 2026-07-18

Status：**Completed**
Code Commit：`ee55dd527a00361f1155ba45713ff2ce3957b06c`
Commit subject：`feat: add Phase 3 macOS packaging`

### Completed

- 新增 `tools/photoshop-automation/packaging/macos/` macOS Packaging source，以 PyInstaller 建立正式 `SPX Helper.app`，並以 macOS PKG 安裝到 `/Applications/SPX Helper.app`。
- 正式產品資訊：Product Name `SPX Helper`、Bundle Identifier `com.spxad.helper`、Package Identifier `com.spxad.helper.pkg`、Product Version `0.5.4`。
- App 使用 `LSUIElement = true` 與無 console bundle：提供 Menu Bar 與 Applications 手動啟動入口，不顯示 Dock Icon，不開啟 Terminal Window。
- 新增 `/Library/LaunchAgents/com.spxad.helper.plist` Login Startup；`RunAtLoad = true`，不使用 `KeepAlive`。安裝後立即啟動，登入後自動啟動；Quit 後不在同一登入 Session 自動重啟。
- 新增 macOS Packaging Static Validation、Build Validation 與 Install Validation。

### Validation

- local PyInstaller app build：**PASS**。
- local macOS PKG build：**PASS**。
- local installation validation：**PASS**。
- Jamie Manual Validation：**PASS**。涵蓋 Fresh Install、安裝至 `/Applications/SPX Helper.app`、安裝後立即啟動、LaunchAgent、Package Receipt、Menu Bar、Running、Open SPX BN Generator、About、Version `0.5.4`、無 Dock Icon、無 Terminal Window、GitHub Pages → SPX Helper → Photoshop → Processed PNG、Restart、Quit 與 Login Startup。
- Restart 後只有一個 Helper process 與一個 `127.0.0.1:8901` listener；Quit 後 process／listener 均為 0；重新登入後自動啟動且仍只有一個 process／listener。

### Fixed

- 初次 Fresh Install 發現 PackageKit 將 App relocation 回 build staging。根因為 bundle relocation 行為。
- component plist 明確設定 `RootRelativeBundlePath = Applications/SPX Helper.app` 與 `BundleIsRelocatable = false`；在 staging App 保留的情況下重新驗證後，最終正確安裝至 `/Applications/SPX Helper.app`，relocation 不再發生，Fresh Install PASS。

### Credential-dependent Validation

- Developer ID Application signing：尚未驗證。
- Developer ID Installer signing：尚未驗證。
- Apple Notarization：尚未驗證。
- 原因：目前機器沒有有效 signing identities／notary credentials。本 Phase 不宣稱正式簽署或 Notarization PASS。

### Scope Boundary

- 未修改 SPX Helper Core、Runtime Contract、HTTP API、Browser API、Frontend、GitHub Pages、Photoshop Automation、AI Workflow 或 Windows Packaging。
- Phase 4 Update + Uninstall 與 Phase 5 Final Validation 尚未開始。
- Product Host version 維持 `0.5.4`；最新正式 Git Tag 仍為 `v0.5.5`。本次 Phase 3 Docs Update 不建立新 Tag，也不決定下一個 Tag。

## SPX Helper Runtime Productization — Phase 2 Windows Packaging - 2026-07-17

### Completed

- 新增 `tools/photoshop-automation/packaging/windows/` Windows Packaging source，以 PyInstaller 封裝既有 `spx_helper_product.py` Product Host，並以 WiX Toolset SDK 5.0.2 建立 per-machine MSI。
- MSI 包含 Fresh Install、安裝後立即啟動、Windows Run 登入自動啟動、Start Menu Shortcut 與 Apps & Features 標準產品資訊；不包含 EXE Bootstrapper、Auto Update、Version Check 或自訂 Uninstaller。
- WiX v7 的 OSMF 條件不符合本專案不需額外付費的 Packaging 要求，因此固定採用 WiX Toolset SDK 5.0.2。
- 功能 Commit：`9240504`（`feat: add Phase 2 Windows packaging`）。

### Validation

- Windows Packaging configuration validation、Product Foundation validation、PyInstaller EXE Build 與 WiX MSI Build／Install：**PASS**。
- 背景常駐、System Tray、Tray Menu 與 Running 狀態：**PASS**。
- Jamie Manual Validation：GitHub Pages → SPX Helper → Photoshop → Processed PNG 正式流程 **PASS**。

### Known Issue

- 同一 Windows 環境中，Version／About Information Dialog 與部分 Installer Dialog 的 OK、Esc、X 關閉事件異常。目前不認定為 Packaging regression；不影響 Runtime、Browser API、Photoshop Automation 或正式去背流程，另案處理。
- 未完成 Windows 實機驗證的 MessageBox daemon-thread 修改已撤回，不包含於本次功能 Commit。

### Scope Boundary

- 未修改 SPX Helper Core、Product Host lifecycle、Runtime Contract、Browser API、Frontend、Photoshop Automation 或 Platform Adapter。
- 此為 Phase 2 完成當時的 Scope Boundary：Phase 3 macOS Packaging、Phase 4 Update + Uninstall 與 Phase 5 Final Validation 當時尚未完成。Phase 3 後續已完成，現況見本文件頂端。

## SPX Helper Runtime Productization — Phase 1 Foundation - 2026-07-17

### Completed

- 新增 `tools/photoshop-automation/spx_helper_product.py`，作為既有、未修改 `spx_helper.py` Core 外層的正式 Product Host。Foundation lifecycle 包含 Running／Working／Attention、固定 `127.0.0.1:8901` 單一 Helper Instance、Tray／Menu Bar、Open SPX BN Generator、About、Version、Restart 與 Quit。
- 新增 `tools/photoshop-automation/validate_spx_helper_product.py`，驗證 Product Host 啟動、Idle → Running、Working 進出、Attention、既有 Ready Contract、第二次啟動不建立第二個 RuntimeCore、固定選單、Quit、Restart 與 Working 警告。
- 新增 `tools/photoshop-automation/requirements-product.txt`，固定 Phase 1 Product Host 的跨平台 Tray／Menu Bar 開發依賴；正式打包仍由後續 Windows／macOS Packaging Phase 處理。
- Code Commit：`51c4828`（`feat: add SPX Helper product foundation`）。

### Validation

- Browser／Platform Validation：**PASS**。正式 GitHub Pages 可正常載入；macOS Product Host 成功執行，僅一個產品 Process 與一個 `127.0.0.1:8901` listener；既有 Helper HTTP／Runtime Contract regression validation 全數 PASS。
- Jamie Manual Validation：**PASS**。Menu Bar、Running／Working／Running、正式 GitHub Pages、About、Version `0.5.4`、Working 警告、Restart 與 Quit 全數通過；Happy Path 去背正常完成，無 Regression。
- Restart 完整驗證：舊 PID `6818` 停止、新 PID `9905` 啟動，僅一個產品 Process 與一個 `127.0.0.1:8901` listener，Restart 後 Browser 可正常使用。

### Scope Boundary

- 本 Phase 未修改 SPX Helper Core、Runtime Contract、Browser API、Frontend、HTTP API、Platform Adapter、Photoshop Automation、AI Workflow、Review Workspace 或 Processed Pipeline。
- 本 Phase 不包含 Installer、Windows MSI、macOS PKG、登入自動啟動、Update、Uninstall、Signing、Notarization、Authenticode 或 Final Validation；這些項目依後續 Phase 分開完成與驗證。

## SPX Helper Core - 2026-07-17

### Added

- 新增 `tools/photoshop-automation/spx_helper.py`，作為正式產品架構的 localhost 邊界：固定監聽 `127.0.0.1:8901`、驗證正式 GitHub Pages Origin `https://jamieshopee.github.io`、處理 CORS／OPTIONS，並直接委派既有 Runtime HTTP handler。
- SPX Helper 內部建立並沿用既有 RuntimeCore 與 Platform Adapter；Ready／Execute／Asset Upload／Status／Result Contract、Frontend、RuntimeCore 行為、macOS Adapter、Windows Adapter、Photoshop Automation、AI Workflow、Review Workspace 與 Processed Pipeline 均未修改。
- 固定 port bind 作為單一 Helper 實例邊界；停止後可建立全新的 Helper／RuntimeCore 實例重新啟動。
- 新增 `tools/photoshop-automation/validate_spx_helper.py`，覆蓋允許／拒絕 Origin、CORS／OPTIONS、Runtime Contract response mapping、單一實例、停止後重啟與真實 RuntimeCore pass-through。功能 Commit：`9a71794`。

### Validation

- macOS Jamie Manual Validation：Helper 啟動、Browser → Helper、Ready、Execute、`photoshop-run-report.json`、Processed PNG，以及 Helper 重啟後再次 Execute，全部 PASS。
- Windows Jamie Manual Validation：Helper 啟動、Browser → Helper、Ready、Execute、RuntimeCore、Windows Adapter、Runtime Contract 與 `photoshop-run-report.json`，全部 PASS。
- Windows 該次筆電環境在 Photoshop Remove Background／Select Subject 執行階段發生既有 Photoshop API 問題。Root Cause Analysis 已確認不是 SPX Helper、RuntimeCore、Windows Adapter 或共用 `remove-background.jsx` regression；此問題另案處理，不納入 SPX Helper 收尾。

### Scope Boundary

- 本次只完成 SPX Helper Core。installer、OS login auto-start、auto update、code signing、notarization、Authenticode、release packaging、Runtime recovery、AI Workflow recovery 與執行中 Photoshop 工作恢復均未實作，需後續各自 Proposal。
- 正式產品架構維持 GitHub Pages → SPX Helper → Adobe Photoshop → Processed PNG；macOS 與 Windows 共用同一套 Helper 架構與既有 Runtime Contract。

## Windows DoJavaScript full-script entry - 2026-07-16

- Windows Runtime 改為每次 `execute()` 以 UTF-8 讀取單一共用的 `tools/photoshop/remove-background.jsx`，以 `json.dumps()` 注入 `manifestPath`、`originalFolder`、`outputFolder`，再透過 `app.DoJavaScript(full_script)` 執行完整 JavaScript 字串。macOS 現有 AppleScript 流程、Runtime Contract、Processed Pipeline 與正式產品架構均未改變。
- `DoJavaScriptFile()` 為已完成實機驗證且失敗的歷史方案，不再採用；未建立 Windows 專用 JSX 副本。
- Windows Validation：PASS。Jamie Manual Validation：PASS。真實 Windows + Photoshop 2025 環境已成功產生 `photoshop-run-report.json` 與 Processed PNG。此項是當時的 JavaScript Entry 驗證；後續 Phase 2 Windows Packaging 狀態見本文件頂端。

Version: v0.6.2（Product Host `0.6.2`；Windows／macOS SPX Helper 0.6.2 Packaging Completed；Next: Phase 4 — Update + Uninstall）
Last Updated: 2026-07-30
Scope: 專案版本紀錄與重要設計決策。此文件不是 Git commit log，而是維護者交接用版本紀錄。

## What's New

- **macOS SPX Helper 0.6.2 Packaging（Commit `3a8e925e773338491abb03b3c6cc7fdd60a0994f`）**：同步 App／PKG／validators 至 `0.6.2`，建立 `SPX Helper-0.6.2.pkg`；Build、artifact 與 Jamie Manual Validation PASS。Developer ID signing／Notarization 仍是未驗證的 credential-dependent 項目。
- **手動換圖跨 Job 保留與 Products Render Race 修正（Bug Fix，Commit `4ff252f`）**：Products、Person、Single Product 的同檔名手動換圖會保存於各自 Job 的 runtime-only manual render state；切換 Job 後優先 overlay 該 Job 的手動圖片，原有 `layoutStates` 繼續保存位置、尺寸、旋轉與 z-order。Products 的非同步 render 固定綁定 `job`／`loadSeq`／`frameWindow`，stale transaction 不得寫入 globals 或 Canvas message。Browser Validation 與 Jamie Manual Validation 均 PASS。
- **SPX Helper Runtime Productization Phase 3 macOS Packaging 完成（功能 Commit `ee55dd527a00361f1155ba45713ff2ce3957b06c`）**：新增正式 `SPX Helper.app` 與 macOS PKG build pipeline；Fresh Install、Login Startup、Menu Bar、Restart／Quit 及 GitHub Pages → Helper → Photoshop → Processed PNG 均 PASS。Developer ID／Notarization 仍是尚未驗證的 Credential-dependent validation；下一步為 Phase 4 — Update + Uninstall（Not Started）。
- **SPX Helper Runtime Productization Phase 2 Windows Packaging 完成（功能 Commit `9240504`）**：新增 PyInstaller executable bundle 與 WiX Toolset SDK 5.0.2 per-machine MSI；Windows Packaging configuration、MSI Build／Install 與 GitHub Pages → Helper → Photoshop → Processed PNG 均 PASS。
- **SPX Helper Runtime Productization Phase 1 Foundation 完成（功能 Commit `51c4828`）**：新增 Product Host、Running／Working／Attention、單一 Helper Instance、固定 Tray／Menu Bar、Quit 與 Restart；Browser／Platform Validation 與 Jamie Manual Validation 均 PASS。
- **SPX Helper Core 完成（功能 Commit `9a71794`）**：新增正式 localhost 邊界、Origin／CORS、單一實例邊界與既有 RuntimeCore Integration；macOS／Windows Jamie Manual Validation 已完成。Windows 與 macOS installer／auto-start／packaging 已由 Phase 2、Phase 3 完成；Update／Uninstall 與 Final Validation 仍待後續 Phase。
- **一人一品（Person + Single Product）手動換圖修正（Bug Fix，Commit `c390a61`）**：修正三個相關問題。(1) 手動換圖後下載單張暫存並重新匯入，畫面還原成換圖前的舊圖：原因是換圖只更新畫布內容，從未讓 Approved Asset Pipeline 內對應該角色（Person／Single Product）仍標示 `approved` 的舊 record 失效，重新匯入後 Approved Asset Resolver 會用舊 record 蓋過剛內嵌的新圖；修正後沿用三商品既有的 `window._bnInvalidateApprovedAssetForManualReplace()` 機制，新增 `role` 參數（`'person'`／`'singleProduct'`，三商品預設值 `'product'` 不變），換圖後精確失效化對應那一筆 record。(2) Single Product 手動換圖後 Handle 消失、無法拖曳／縮放／旋轉：原因是換圖流程每次都會清空並重建整個 Canvas box，先前已綁定的拖曳／縮放／旋轉事件跟著被移除；修正後改為原地更新既有 box（只換圖片內容，不清空、不重建 DOM），並依 Single Product 既有尺寸規則（在 `maxWidth`／`maxHeight` 內依新圖比例 contain 縮放）更新 box 尺寸，以換圖前的中心點反推新位置，換圖前的位置與旋轉角度維持不變。(3) Single Product 手動換圖後 Shadow 消失：原因是換圖判斷 `autoShadow` 讀取的是 `window.__BN_TEMPLATE__`——一個透過 `selectJob()`／`selectStyle()` 內未 await 的 `.then()` 非同步指派、換圖當下可能仍是 `null` 的全域變數；修正後改用與三商品同一套、可靠的 `window._bnGetActiveTemplateJson()`。三商品、Person 分支、下載單張暫存／完整專案的匯出邏輯本身均未修改。
- **三商品手動同檔名換圖保留 Product Identity（Bug Fix，Commit `3269b67`）**：修正手動拖曳同檔名圖片取代三商品其中一張時，商品會被當成全新商品處理（移除既有商品、產生新 id、Canvas DOM 重建）的問題。修正後：以完整檔名（含副檔名）比對既有商品，比對到者原地更新圖片來源與 filename，id 不變，不 remove／不 re-add；Canvas 對應 DOM box 就地更新圖片並立即整組重新排版，換圖後比例、間距、overlap 與商品區域 fit（不超出邊界）皆與其餘兩張商品一致；換圖判斷 autoShadow 改用與初次置入相同的 Template 來源，避免讀到尚未載入的舊值；下載單張暫存並重新開啟後，換圖結果維持一致（不會被重複處理造成陰影疊加或整組尺寸跑掉）。
- **三商品前後順序（z-order）與角色身份（position）解耦（Bug Fix，Commit `ff1d97b`）**：修正調整三商品位置／大小／旋轉／前後順序時，商品角色身份（主品／左配品／右配品）會與前後順序互相影響，造成 Canvas、右側商品清單、layoutState、single-state 之間身份錯亂的問題。修正後：`position` 永遠代表商品角色身份，`zOrder` 只代表視覺堆疊順序（誰蓋住誰），兩者互不影響；右側商品清單依 Layer（zOrder）順序顯示，角色標籤仍依 position 顯示；`zOrder` 正確保存於 single-state，重新匯入後立即正確還原，不需使用者先手動操作一次 ▲／▼ 才會更新。三商品 Smart Layout Propagation、Project Persistence、Batch Render、Approved Asset Resolver 皆已 Regression 驗證不受影響。
- **QR Code 完成 Final Sign-off（功能 Commit `79de045`、Tag `v0.5.2`）**，正式列入 Locked Completed Phases。每個 Job 依 CSV 的 `QRcode` 欄位網址自動產生 QR Code，並可於控制台右側欄手動修改；詳見下方新增章節與 `docs/proposals/QR-Code-Product-Proposal.md`、`docs/proposals/QR-Code-Implementation-Proposal.md`。目前 Active Phase 回到 **None（Waiting for next Proposal）**；Next Planned Phase Order（Photoshop Automation → AI Workflow → Render Context & Export Workflow → QR Code）已全數完成，下一個 Phase 待 Product Owner 另行提出 Proposal。
- **去背失敗獨立分類（Bug Fix，Commit `289ac76`）**：解決批次去背中「只要有素材失敗，整個流程就卡住、只能整批重試」的問題。詳見下方新增章節與 `docs/proposals/Background-Removal-Failure-Classification-Proposal.md`。
- **Render Context & Export Workflow 完成 Final Sign-off（功能 Commit `2ac6546`、Tag `v0.5.1`）**，正式列入 Locked Completed Phases。Windows Validation 為獨立的 Deferred Validation Item（Waiting for Windows Validation Environment），不是 Current 或 Next 開發 Phase；Production Deployment 尚未開始，同樣不是 Current 或 Next。
- **Photoshop Automation 與 AI Workflow 完成 Final Sign-off（Tag `v0.5.0`）**，正式列入 Locked Completed Phases。
- **Photoshop Automation 與 AI Workflow 完成 Coding，通過 macOS Development Manual Validation（Photoshop 2025，Stage 1–4 共 18 項 PASS）**。Windows Validation 為 Deferred（Waiting for Windows Validation Environment），不宣稱已支援 Windows 或所有 Photoshop 版本。詳見下方新增章節。
- Review Workspace UI Upgrade 完成：Navigator Information Architecture 簡化、Workspace Layout 與 Dynamic Inspector 改版、Decision Area 三顆按鈕同列、Completion Screen 與 Completion Recovery、Review Workspace 正式中文化。
- Control Center UI Upgrade 完成：Header 簡化為一般使用者入口，素材審核整合狀態與入口，中央版位下拉只調整 display order。
- Project Persistence 完成：Project State v5、Persistence Layer、single-state / project.zip restore 與 Download Complete Project。
- Review Workspace UX Polish 完成：Auto Next、Multi-pass Review、Review Progress Header、Smart Entry、Keyboard Shortcuts、Decision Guard 與 Remove Drag Tool。
- Photoshop Rerun Automation 完成：Needs Rerun Collection、Rerun Manifest、Latest Processed overwrite 與 Review return loop。
- Review Workspace（Crop / Eraser）完成：Full-screen Workspace、Crop、Eraser、Save Runtime Processed Asset 與 Unsaved Changes Guard。
- 新增 v0.3.6 Smart Layout Propagation：Per-Job runtime-only Master Layout 與 Products Zone Auto Fit。
- Project State 正式完成：Project State v4 已達成可恢復工作區核心目標。
- 新增 v0.3.4 Phase 2D-2C：Batch Approved Assets。
- 新增 Phase 2D-2B-2：Thumbnail Render Context 紀錄。
- 新增 AI-HANDOFF.md 與 AI 文件架構導覽。
- 新增 v0.3.1 Batch Restore by filename 穩定版紀錄。
- 新增 2026.07.04-u 版本紀錄。
- 記錄 Phase 1 Asset shared modules。
- 記錄 `layoutStates` per placement/template restore。
- 記錄三商品 / 1人＋1品 restore 與 batch render 修正。
- 記錄 Phase 1.5 State Boundary Review。

## Table of Contents

1. [手動換圖跨 Job 保留與 Products Render Race 修正](#手動換圖跨-job-保留與-products-render-race-修正---2026-07-19)
1. [SPX Helper Runtime Productization — Phase 3 macOS Packaging](#spx-helper-runtime-productization--phase-3-macos-packaging---2026-07-18)
1. [SPX Helper Runtime Productization — Phase 2 Windows Packaging](#spx-helper-runtime-productization--phase-2-windows-packaging---2026-07-17)
1. [SPX Helper Runtime Productization — Phase 1 Foundation](#spx-helper-runtime-productization--phase-1-foundation---2026-07-17)
1. [SPX Helper Core](#spx-helper-core---2026-07-17)
1. [一人一品手動換圖修正](#一人一品手動換圖修正---2026-07-15)
1. [三商品手動同檔名換圖保留 Product Identity](#三商品手動同檔名換圖保留-product-identity---2026-07-15)
1. [三商品前後順序與角色身份解耦](#三商品前後順序與角色身份解耦---2026-07-14)
1. [QR Code](#qr-code---2026-07-14)
1. [去背失敗獨立分類](#去背失敗獨立分類---2026-07-13)
1. [Render Context & Export Workflow](#render-context--export-workflow---2026-07-12)
1. [AI Workflow / Photoshop Automation](#ai-workflow--photoshop-automation---2026-07-12)
2. [v0.4.5](#v045---2026-07-11)
2. [v0.4.4](#v044---2026-07-10)
3. [v0.4.3](#v043---2026-07-09)
4. [v0.4.2](#v042---2026-07-09)
5. [Photoshop Rerun Automation](#photoshop-rerun-automation---2026-07-09)
6. [Review Workspace（Crop / Eraser）](#review-workspacecrop--eraser---2026-07-09)
7. [v0.3.6](#v036---2026-07-08)
8. [v0.3.5](#v035---2026-07-07)
9. [v0.3.4](#v034---2026-07-06)
10. [v0.3.1](#v031---2026-07-05)
11. [Documentation](#documentation)
12. [Phase 2D-2B-2](#phase-2d-2b-2---thumbnail-render-context)
13. [2026.07.04-u](#20260704-u)
14. [2026.07.02-t](#20260702-t)
15. [2026.07.01-s](#20260701-s)
16. [2026.06.30-r](#20260630-r)
17. [Design Decisions](#design-decisions)
18. [建議後續可優化項目](#建議後續可優化項目)

## 一人一品手動換圖修正 - 2026-07-15

### Fixed

Bug Fix。一人一品（Person + Single Product）手動換圖有三個相關問題：(1) 下載單張暫存並重新匯入後，畫面還原成換圖前的舊圖；(2) Single Product 換圖後 Handle 消失、無法拖曳／縮放／旋轉；(3) Single Product 換圖後 Shadow 消失。

修正內容：

- `src/app.js`：`window._bnInvalidateApprovedAssetForManualReplace(filename, slot)` 新增第三個參數 `role`（預設值 `'product'`，三商品既有呼叫端行為不變），內部原本寫死的 `role: 'product'` 改讀這個參數。
- `js/bn-editor-plugin.js`：`handlePersonProductFiles()` 的 Person 分支換圖後新增呼叫 `window._bnInvalidateApprovedAssetForManualReplace(fname, null, 'person')`；Single Product 分支換圖後新增呼叫同一函式、帶入 `role:'singleProduct'`，兩者皆精確失效化 Approved Asset Pipeline 內對應那一筆 record，避免 Approved Asset Resolver 在重新匯入後用舊 record 蓋過剛內嵌的新圖。同一個 Single Product 分支內，另外改用既有、可靠的 `window._bnGetActiveTemplateJson()` 重新取得 `singleProduct` 的 `autoShadow`／`maxWidth`／`maxHeight` 設定，取代原本讀取、換圖當下可能仍是 `null` 的 `window.__BN_TEMPLATE__`，確保 `autoApplyShadow()` 穩定執行。
- `js/canvas-entry.js`：`bn-single-product-add` 訊息處理新增判斷，若 Canvas 端既有 Single Product box 已存在（換圖情境），改為原地更新既有 box 內的圖片（不清空、不重建 DOM、不重新綁定拖曳／縮放／旋轉），並依既有尺寸規則（在 `maxWidth`／`maxHeight` 內依新圖實際比例 contain 縮放）更新 box 尺寸，以換圖前的中心點反推新位置，換圖前的位置與旋轉角度維持不變；box 尚不存在時（初次帶入）維持既有清空／重建流程不變。

### Not Changed（Boundaries Reaffirmed）

- 未修改 Project State schema、未新增任何持久化欄位。
- 未修改 `js/asset-resolver.js`、`js/asset-pipeline-state.js`、Approved Asset Resolver 比對邏輯本身、`autoApplyShadow()` 演算法本身。
- 未修改三商品換圖流程、下載單張暫存與下載完整專案的匯出邏輯。

修改檔案：`src/app.js`、`js/bn-editor-plugin.js`、`js/canvas-entry.js`。功能 Commit `c390a61`。

## 三商品手動同檔名換圖保留 Product Identity - 2026-07-15

### Fixed

Bug Fix。修正手動拖曳同檔名圖片取代三商品其中一張時，商品被當成全新商品處理（移除既有商品、產生新 id、Canvas DOM 重建），導致身份與整組排版（比例／間距／overlap／商品區域 fit）受影響的問題；以及換圖判斷 autoShadow 使用的 Template 來源與初次置入不一致，可能讀到尚未載入完成的舊值；以及下載單張暫存並重新開啟後，已處理過的圖片被重新匯入流程誤當原始素材再處理一次，造成陰影疊加、整組尺寸跑掉。

修正內容：

- `js/bn-editor-plugin.js`：新增 `findExistingProductByFilename()`，以完整檔名（含副檔名，不分大小寫）比對既有商品；比對到者不再走「全新上傳」流程，改由新增的 `replaceExistingProductImage()` 原地更新圖片來源、`filename`、`ratio`、`baselineRatio`，id 與 `position`／`zOrder` 不變。換圖後呼叫既有 `broadcastZOrder()`，確保整組前後順序與換圖前一致。
- `js/layout-runtime.js`：新增 `bn-product-image-update` handler，只更新既有 DOM box 的圖片來源與 dataset，清除三張商品的 `userAdjusted` 後呼叫既有、未修改的 `layoutProducts()`，讓三商品一起重新計算排版，換圖後比例、間距、overlap、fit 商品區域皆與其餘兩張一致。
- `src/app.js`：新增 `window._bnGetActiveTemplateJson()`，直接回傳目前 `activeTemplate._json`，取代原本手動換圖讀取、可能尚未載入完成的 `window.__BN_TEMPLATE__`；新增 `window._bnInvalidateApprovedAssetForManualReplace()`，手動換圖後精確失效化 Approved Asset Resolver 內對應該商品 slot 的既有 record（僅調整 `status`／`processedAsset`／`review` 欄位），避免重新套用舊的已核准素材蓋過新換入的圖片；`cloneJobForExport()` 新增優先內嵌 `product.manualReplaceRawSrc`（換圖當下、autoTrim／autoShadow 處理前的原始圖片，runtime-only，與 Crop/Eraser/Shadow Editor 專用的 `baseSrc` 無關），避免下載單張暫存並重新開啟後被重複處理。

### Not Changed（Boundaries Reaffirmed）

- 未修改 Project State schema、未新增任何持久化欄位；`manualReplaceRawSrc` 僅為 runtime-only 屬性。
- 未修改 `js/asset-render-payload.js`、`js/asset-processing.js`、`js/asset-resolver.js`、`layoutProducts()` 本身、Bug #1 的 position／zOrder 邏輯（Commit `ff1d97b`）。
- 全新商品上傳（未比對到既有商品）流程不變。

修改檔案：`js/bn-editor-plugin.js`、`js/layout-runtime.js`、`src/app.js`。功能 Commit `3269b67`。

## 三商品前後順序與角色身份解耦 - 2026-07-14

### Fixed

Bug Fix。修正三商品調整位置／大小／旋轉／前後順序（z-order）時，商品角色身份（主品／左配品／右配品）可能被 Canvas、layoutState、右側商品清單、single-state 之間錯亂對應的問題。

Root Cause：`window._bnProducts[]` 的 `position`（角色身份，理應固定不變）與 `zOrder`（視覺堆疊順序，理應可自由調整）過去被前後順序（▲／▼）按鈕當作同一件事處理，點擊時會連帶互換 `position`，導致角色身份跟著位移；另外 `zOrder` 欄位在 single-state 匯出／匯入後未被同步還原，需使用者手動操作一次 ▲／▼ 才會更新為正確值。

修正內容：

- `js/bn-editor-plugin.js`：前後順序（▲／▼）按鈕改為只互換 `zOrder`，不再互換 `position`；右側商品清單改為依 `zOrder`（Layer 順序）排序顯示，每一列的角色標籤仍固定依該商品的 `position` 顯示，兩者不互相影響。
- `src/app.js`：收到 `bn-layout-state` 訊息、還原每個商品的 Canvas transform 時，同步依已還原的 `zIndex` 重新推導正確的 `zOrder`，並立即重繪右側商品清單，不需使用者先手動操作一次 ▲／▼ 才會更新。

### Not Changed（Boundaries Reaffirmed）

- 未修改 `js/layout-runtime.js`、初始化流程與 Project State schema；`layoutStates` 內既有的 `zIndex` 欄位與還原機制不變。
- 未新增任何欄位；`zOrder` 屬既有 runtime 欄位，僅修正其產生與還原時機。
- 三商品 Smart Layout Propagation（Master Layout）、Project Persistence、Batch Render、Approved Asset Resolver 皆已 Regression 驗證不受影響。

修改檔案：`js/bn-editor-plugin.js`、`src/app.js`。功能 Commit `ff1d97b`。

## QR Code - 2026-07-14

### Added

新功能（Next Planned Phase Order 第 4 項，Completed）：每個 Job 擁有一組 QR Code，由 CSV 的 `QRcode` 欄位網址自動產生，使用者可於控制台右側欄修改網址，系統依網址重新產生 QR Code；不使用使用者自行準備的 QR Code 圖片。詳見 `docs/proposals/QR-Code-Product-Proposal.md`（Product Proposal，Freeze Final）與 `docs/proposals/QR-Code-Implementation-Proposal.md`（Implementation Proposal）。

- **CSV**：新增欄位比對，找到清理後（移除欄名換行後的第一行）**剛好等於** `QRcode`（不分大小寫）的欄位，內容視為網址。刻意不使用「包含 QRcode 字樣」的寬鬆比對：真實入稿表同一列裡還有「QRcode統一導shop...」「QRcode雲端(SPX填寫)」「QR code 圖檔名稱」等 SPX 內部後續流程欄位，同樣含 QRcode 字樣，寬鬆比對會被這些欄位（通常是空的）覆蓋掉，導致使用者實際填寫的網址欄位讀不到。
- **Library**：使用 `soldair/node-qrcode`（MIT License），與既有的 `tools/qrcode-demo/`（技術驗證 demo）共用同一份已驗證的 vendored library 檔案，不重複存放、不各自維護版本。
- **網址驗證**：自動 trim 前後空白；輸入若含任何空白字元一律視為非法（避免瀏覽器 `URL` 建構子把空白靜默轉成 `%20`、把明顯不是網址的文字誤判為合法）；未含 Protocol（例如 `shopee.tw`）自動補上 `https://` 後再驗證；不限制網域、是否縮網址、是否帶參數或網址類型。合法網址一律以補完 Protocol 後的版本為準，控制台輸入框、Project State、QR Code 產生與「檢查網址連結」四處皆使用同一個補完後的值。
- **控制台右側欄**：新增 QRCode 區塊，固定順序為主標／副標／小字之後、Logo 之前；包含標題、網址輸入框、檢查網址連結、狀態訊息（固定保留於輸入框下方，有狀態時顯示文字、無狀態時保持空白）。更新時機固定為貼上網址（自動套用）、Enter、失焦；不提供 QR Code 縮圖、位置／尺寸／比例資訊、拖曳、縮放、旋轉或樣式設定，與三個文字欄位的同步流程保持獨立。
- **Template**：四個尺寸新增 `qrZone`（固定 X／Y／Width／Height，不可拖曳／縮放／旋轉）與 `layerOrder.qrCode = 48`（固定位於既有 `info` 圖層［47］之上）。Locked Visual Baseline（已包含 Quiet Zone 與黑碼）：

  | 尺寸 | X | Y | W | H |
  |---|---|---|---|---|
  | 984×309 | 880 | 183 | 85 | 85 |
  | 1080×1920 | 46 | 1667 | 165 | 165 |
  | 1599×1080 | 82 | 808 | 175 | 175 |
  | 3189×3992 | 151 | 3213 | 500 | 500 |

- **外觀**：固定黑碼、白底；固定使用 Error Correction Level `M`，不提供使用者調整。
- **Project State**：`job.qrCodeUrl` 直接以字串欄位保存於 Project State，`single-state.json` 匯出／匯入與 `project.zip` 皆會保存並正確還原最後修改的網址；不透過 `_embeddedAssets` 或 processed asset 機制（QR Code 為網址驅動、即時產生，不存在「即時畫布 vs 工單資料不同步」的問題，與既有 Logo／商品圖 asset 機制無關）。
- **匯出**：下載單張圖檔（畫面截圖）、下載單張暫存與下載完整專案（`renderSingleJob()`）皆會依各自 job 的 `qrCodeUrl` 正確顯示或不顯示 QR Code，互不影響；空值或非法網址的 job 不顯示 QR Code，Banner 正常 Render。

修改檔案：`index.html`、`canvas.html`、`js/canvas-entry.js`、`js/layout-runtime.js`、`js/qrcode-url-utils.js`（新增）、`src/app.js`、`src/app.css`、`templates/984x309/template.json`、`templates/1080x1920/template.json`、`templates/1599x1080/template.json`、`templates/3189x3992/template.json`。`tools/qrcode-demo/` 維持原樣，由正式程式共用其中的 vendored library 檔案。

### Not Changed（Boundaries Reaffirmed）

- 當時未修改既有文字套用入口（`sendRecord()`）；QRCode 更新時機與文字欄位同步流程無關。
- 未修改 Main Canvas / Thumbnail / Batch Render 既有商品身份與 layoutState 邏輯。
- 未修改 Project State schema 版號（`version: 5` 不變）；`qrCodeUrl` 為向下相容的新增字串欄位，舊 Project State 檔案沒有此欄位時視為空值。
- 未修改 Photoshop Pipeline、Asset Pipeline、Review Workspace。

### Phase Completion

- QR Code 完成 Coding、Browser Validation（含使用真實入稿表 CSV 檔案驗證，發現並修正一個 CSV 欄位比對範圍過寬的問題）與 Jamie Manual Validation。功能 Commit `79de045`、Tag `v0.5.2`。正式列入 Locked Completed Phases。Active Phase 回到 **None（Waiting for next Proposal）**；Next Planned Phase Order 四項（Photoshop Automation、AI Workflow、Render Context & Export Workflow、QR Code）已全數完成，下一個 Phase 待 Product Owner 另行提出 Proposal。

## 去背失敗獨立分類 - 2026-07-13

### Fixed

Bug Fix（重新開啟 Locked Completed Phases「Photoshop Automation」與「AI Workflow」）。修正批次去背中「只要有素材失敗，整個流程就卡住」的問題：原本 Runtime 只回報整批 summary，只要有任何一張失敗就顯示單一整批 Recovery Banner「部分素材處理失敗」，唯一動作是整批重新開始（含已成功的素材）。

- `tools/photoshop-automation/spx_ad_runtime.py`：`lastResult` 新增逐筆 `itemResults`（每個 assetId 的 success／error），取自 `photoshop-run-report.json` 的 `items[]`；`get_result()` 改為對成功項目才允許取回，PartialFailure 不再整批擋住已成功的素材。
- `js/asset-pipeline-state.js`：新增狀態值 `background_removal_failed`（去背失敗），僅適用於從未成功過的素材；新增 `getBackgroundRemovalFailedAssets` / `getBackgroundRemovalFailedSummary` / `markBackgroundRemovalFailed`，皆與既有 `needs_rerun` 查詢並列，不影響既有 `重新去背素材（N）` 或 Review Workspace 完成判定的既有邏輯路徑。
- `js/ai-workflow-auto-import.js`：Photoshop 確認失敗（從未成功過）的素材不再嘗試下載，直接標記 `background_removal_failed`；已成功過的素材若 Rerun 又失敗，維持原本 `needs_rerun`，沿用上一次成功的處理結果，不新增額外狀態（依 Jamie 要求盡量簡化，不做子狀態分類）。
- `js/ai-workflow-orchestrator.js` / `js/ai-workflow-recovery.js`：PartialFailure（至少一張成功）改為直接走 Auto Import，不再顯示整批 Recovery Banner；移除已被證明不可達的 `partialFailureDetected` phase 與對應文案。整批全部失敗（zero success）行為不變，仍走既有 `Failed` 復原流程。
- `js/asset-review-workspace.js` / `src/asset-review.css`：Review Workspace 新增第三個 Filter 分頁「去背失敗」與 Navigator 標籤；去背失敗素材的 Decision Area 不提供核准／重新去背／撤回按鈕，改顯示提示文字「此素材去背失敗，請回控制台手動更換圖片。」；Completion Screen 新增「X 個素材去背失敗，請回控制台手動更換圖片」計數，但去背失敗完全不參與「全部素材已完成審閱」的判定，也不計入「重新去背素材（N）」。過程中另外發現並修正一個小型 Completion Screen 相關 Bug：核准最後一筆可決策素材後，「尋找下一筆素材」邏輯需跳過去背失敗素材，否則會被誤判為「還有下一筆」而不會顯示完成畫面。
- `tools/photoshop-automation/validate_runtime.py`：新增 PartialFailure 逐筆結果驗證（新增 `PartialFailureFilenameAdapter` 測試 fixture），60/60 PASS。

### Not Changed（Boundaries Reaffirmed）

- 未新增 debug 欄位記錄 Photoshop 原始錯誤文字（`backgroundRemovalError`）——依 Jamie 明確指示不做，維持本次修改範圍最小化。
- 未修改 Review Decision Model（`approved` / `needs_rerun` 兩種決策值不變）、Navigator / Dynamic Inspector / Decision Area / Completion Screen 的架構、Auto Import 既有「失敗中斷、只補傳未成功項目」的重試語意。
- 整批全部失敗（zero success）畫面與行為不變。

Commit `289ac76`（fix: classify background-removal failures separately in batch processing）。Proposal：`docs/proposals/Background-Removal-Failure-Classification-Proposal.md`。

## Render Context & Export Workflow - 2026-07-12

### Fixed

- 下載完整專案（Batch Render）改為使用控制台最後選擇的輸出尺寸，並與 Project State / layoutState 一致。每筆工單仍使用自己的 `styleId`；本次未修改 Project State schema 或 `layoutStates` schema。

### Phase Completion

- Render Context & Export Workflow 完成 Final Sign-off：功能 Commit `2ac6546`（fix: sync batch render with selected output placement）、Tag `v0.5.1`。正式列入 Locked Completed Phases。Active Phase 轉為 **None（Waiting for next Proposal）**；Next 為 **QR Code**（Not Started，尚未建立 Proposal，不得描述為已開始或 Active Phase）。Branch 仍為 `feature/render-context-export-workflow`。

## AI Workflow / Photoshop Automation - 2026-07-12

### Added

**Photoshop Automation（Photoshop 端能力，Completed）：**

- SPX AD Runtime（`tools/photoshop-automation/spx_ad_runtime.py`）：Python stdlib-only 本機 HTTP Runtime，實作 Ready Contract（`GET /ready`）、兩段式 Execution Contract（`POST /execute` 建立 executionId，逐一 `POST /executions/{id}/assets/{assetId}` 上傳原始 binary，不使用 base64）、Status Contract（`GET /status/{executionId}`）與 Result Contract（`GET /executions/{id}/results/{assetId}` 回傳原始 `image/png` binary）。
- Platform Adapter Architecture（`platform_adapter.py`）：依作業系統選擇 macOS 或 Windows Adapter，Runtime 本身不知道平台細節。
- macOS Adapter（`macos_adapter.py`）：沿用既有 AppleScript／`remove-background.jsx`；Ready Check 改用 bundle id `com.adobe.Photoshop` 的 `is running` 屬性判斷，不再依賴容易因版本不同而變動的 process 名稱（Root Cause Fix，見下方 Fixed）。
- Windows Adapter（`windows_adapter.py`）：pywin32／`win32com.client`，`GetActiveObject` 判斷 Ready（不自動啟動）、`DoJavaScript` 執行 `remove-background.jsx`（去背核心不變，見下方 Naming Contract Consistency Fix）；未使用 VBScript 或 `cscript.exe`。已完成實作與自動化測試，**尚未使用真實 Windows + Photoshop 環境驗證**。
- Manifest dedup：同一 `originalAsset.lookupKey` 被多個 assetKey 引用時只建立一個 Manifest item，以 `assetKeys[]` 保留所有內部 assetKey；operations 不一致時回傳結構化 `operations_conflict` 錯誤，不猜測、不輸出多份檔案。
- 輸出命名改為「原始 basename + `.png`」（例如 `商品A.jpg` → `Processed/商品A.png`），取代 `{assetKey}__processed.png`。
- Runtime Workspace 完全隱藏、自動管理，具備 Pending Execution Timeout（避免上傳中斷導致永久 busy）與啟動時 stale Workspace 清理。

**AI Workflow（Control Center 端 Orchestration，Completed）：**

- Ready Check Integration：Control Center 呼叫 Photoshop Automation 的 Ready Contract，未通過時顯示前置提示與「重新檢查」，保留 CSV／素材資料夾／目前設定。
- Manifest Send + Processing Mode：Execute Accepted 後立即鎖定 Control Center（Global Interaction Lock），素材以原始 binary 逐一上傳。
- Status Polling + Auto Import：輪詢 Progress，Completed 後逐一取回 Processed PNG binary，透過既有 `FileSystemDirectoryHandle` 寫入真正的 `素材資料夾/Processed/`，沿用既有 Matching 函式自動 Import。
- Auto Open Review Workspace：Auto Import 成功後顯示「素材處理完成」（約 0.8 秒轉場），自動開啟既有 Review Workspace 並自動選取第一筆素材，使用者不需要手動點擊「開啟素材審核」。
- Rerun Workflow：Review Workspace Completion Screen 的「重新去背素材（N）」串接同一套 Ready Check／Execute／Status Polling／Auto Import 資料流；第二輪自動切到「待重新去背」Filter，只顯示本輪重新處理的素材子集，不 Auto Approve。
- Error / Recovery Hardening：Ready Check 失敗、Execute 被拒絕／Manifest 衝突、素材上傳失敗、Status Polling 失敗（含 Runtime 暫時無回應與 executionId 遺失）、部分失敗、寫入 Processed 失敗（含 readwrite 權限被拒絕）、Auto Import／Matching 失敗、Review Workspace 開啟失敗，皆有對應復原文案與 Retry 動作；Retry 不會重複觸發 Photoshop、不會遺漏已成功的部分。

### Fixed（macOS Development Manual Validation 過程中發現並修正）

- **Ready Check 誤判 Photoshop 已關閉**：`macos_adapter.py` 原本用 System Events 的 process 名稱完全比對（AppleScript `contains` 對 list 是精確比對，非子字串比對），Photoshop 2025 實際 process 名稱與寫死字串不一致時會誤判。改用 bundle id `com.adobe.Photoshop` 的 `is running` 屬性判斷，並保留失敗時的診斷輸出（returncode／stderr／例外類型，不外洩敏感路徑或完整 traceback）。
- **Rerun 未顯示完整 Processing Notice**：Rerun 觸發時 Review Workspace（`position:fixed` 全螢幕 Modal）仍持續開啟，先前 Processing Banner 是一般 `position:static` 區塊元素，會被疊在下面。改為 `position:fixed` 並比照既有 Lock Overlay／Recovery Banner 的 z-index，確保永遠顯示在最上層。
- **寫入 Processed 結果失敗**：`requestPermission({mode:'readwrite'})` 由 Status Polling 自動觸發的背景流程呼叫，不在使用者手勢內，Chrome 會拒絕權限升級請求。改為在使用者選擇素材資料夾當下（真實使用者手勢內）就直接要求 readwrite 權限，之後 Auto Import 內的同一個呼叫只是確認既有授權。
- **Review Workspace 圖片破圖**：Auto Import 只更新 `assetPipelineState` 的 `processedAsset` 中繼資料，從未把寫入後的 `FileSystemFileHandle` 交回 `processedAssetIndex`（Review Workspace 實際讀取圖片內容用的既有快取），導致圖片永遠讀不到內容。修正為把寫入後的 Handle 透過 Orchestrator 轉交給 Control Center 填入既有快取，不新增第二套圖片來源機制。
- **Recovery（整批重新開始類 Retry）後圖片仍然破圖**：`replayFromScratch()` 重新呼叫 `start()`／`startRerun()` 時少傳了既有的 `onProcessedAssetsWritten` callback，導致「Photoshop 處理中關閉」等復原情境即使重跑成功，也不會把 Handle 填回 `processedAssetIndex`。已補傳，其餘 Retry（沿用既有 executionId／不重建）不受影響。
- **Rerun 完成後 Review Workspace 卡在完成畫面**：`open()` 與決策後（`decide()`）的完成畫面判斷原本使用「全域是否審閱完畢」，而不是「目前 Filter 是否還有素材」；Rerun 批次因為規則上不 Auto Approve，狀態維持 `needs_rerun`，全域檢查會誤判為已完成，即使 Filter 明明還有下一筆素材。改為依目前 Filter（`currentAssets`）是否有素材判斷，`all` 模式維持既有「是否每筆可見素材都已審閱」邏輯不變。

### Boundary

- 未修改 Review Workspace UI、Navigator、Dynamic Inspector、Decision Area、Completion Screen 的架構或 Review Decision Model；上述 Review Workspace 修正皆為判斷條件的 Bug Fix，不改變既有 UI 或互動設計。
- 未修改 Canvas、Thumbnail、Batch、`layoutStates`、Approved Asset Resolver、Project State schema。
- 未修改既有 Manifest schema 核心概念、Photoshop Adapter Boundary、`run-photoshop-manifest.applescript`；`remove-background.jsx` 的去背核心／Logo copy／Run Report 未修改，唯一被修改之處是 `output.filename` 缺漏時的 fallback（見下方 Naming Contract Consistency Fix）。
- 原本人工匯出流程（Control Center 選單「重新去背素材（N）」呼叫 `exportPhotoshopRerunManifest`）仍保留，未被移除。

### Naming Contract Consistency Fix（本輪，2026-07-12）

Root Cause：Manifest Builder（`js/asset-pipeline-manifest.js`，人工「匯出處理檔」與 AI Workflow 共用）已將 `output.filename` 統一改為「原始 basename + `.png`」，但人工「匯入處理結果」比對邏輯（`extractAssetKeyFromProcessedFilename()`）當時仍把處理後檔名去掉 `__processed` 尾綴後直接當 assetKey 查表，與新輸出命名不相容，導致人工完整跑一次匯出／匯入會 100% 比對失敗。

- **人工 Export／Import Naming 不一致修正**：`js/asset-pipeline-state.js` 移除 `extractAssetKeyFromProcessedFilename()`；`importProcessedAssets()`（人工「匯入處理結果」使用）改為以 processed 檔名 basename 對照每筆 record 的 `originalAsset.filename`（或 fallback `originalFilename`）basename 查找，不再從檔名反解 assetKey。
- 同一原始素材被多個 assetKey 引用時，一個 basename.png 會正確回填全部相關 assetKey（人工與 AI Workflow 的 `importProcessedAssetsByManifestItems()` 兩條路徑皆驗證）。
- unmatched processed file 誠實記錄（`assetKey` 留空字串，不假造），approved／needs_rerun 狀態優先規則與既有回傳形狀不變；AI Workflow 既有 `importProcessedAssetsByManifestItems()` 未被修改或重寫。
- **JSX fallback 修正**：`tools/photoshop/remove-background.jsx` 的 `getOutputFilename()` 缺少 `output.filename` 時，fallback 改為 `item.source.filename` 的 basename + `.png`，不再組出 `assetKey + "__processed.png"`；`item.output.filename` 存在時的既有路徑、去背核心、Logo copy、Run Report 邏輯完全未修改。
- **Runtime validation tests 已同步目前 Contract**：`tools/photoshop-automation/validate_runtime.py` 全面改寫為使用 Runtime 目前真實的 `create_execution()` / `receive_asset()` / `status(executionId)` / `get_result(executionId, assetId)` 契約（先前測試仍呼叫已不存在的一次性 `core.execute(manifest_path, asset_folder)` API），Section 1／2／3 皆可完整執行；所有 fixture 改為 basename + `.png`，不再使用 `{assetKey}__processed.png`。`spx_ad_runtime.py` 本身未被修改以配合測試。
- **文件範例與現行流程同步**：`docs/Architecture.md`、`docs/SPX-AD-版型規格與操作說明.md`、`docs/Photoshop Asset Pipeline.md`、`docs/UI Design Guideline.md`、`docs/AI-HANDOFF.md`、`tools/photoshop/README.md`、`tools/photoshop-automation/README.md` 內殘留的 `{assetKey}__processed.png` 範例、過期 Runtime HTTP 契約描述、過期 Rerun-only-manual 描述、過期 Windows「未實作」描述，全部同步為現行實作。Project Persistence（`js/project-persistence.js`，本輪未修改）確認沒有獨立命名邏輯，`project.zip`／`single-state` 的 processed 檔名就是直接沿用 `processedAsset.filename`。

### Validation

- Unit Validation／Integration Validation：Runtime、macOS／Windows Adapter、各 `js/ai-workflow-*.js` 模組、Review Workspace 修正、Naming Contract Consistency Fix，皆以真實模組（非純 mock）自動化測試驗證，已於 Coding 過程中全數 PASS。
- macOS Development Manual Validation（Jamie 實機驗收，Photoshop 2025）：Stage 1 Environment／Stage 2 First Run／Stage 3 Rerun／Stage 4 Recovery 共 18 項全數 PASS。此驗證範圍為 **Development Validation**（本機 Development Runtime + 本機 Control Center，非 Production 打包版本）。
- Windows Validation：**Deferred（Waiting for Windows Validation Environment）**，非 Completed、非 Blocked。
- Production Launcher、PyInstaller 打包、Cloud Deployment：**Not Started**。

## v0.4.5 - 2026-07-11

### Added

- Review Workspace UI Upgrade。
- Navigator Information Architecture：Navigator 只顯示檔名、Review Status、Dirty Status；移除 Role / Job ID / Slot / Asset Key / Processed Filename / Mode。
- Review Summary 與 Filter（全部素材／待重新去背）移至 Navigator 上方，並排顯示。
- Workspace Layout：Inspector 預設收合，預設畫面為 Navigator + Workspace；選取裁切或橡皮擦時展開 Dynamic Inspector，儲存或取消後收合；Workspace 永遠使用剩餘最大空間。
- Dynamic Inspector：依目前工具顯示 View / 裁切 / 橡皮擦，不再顯示素材 Metadata。
- Header 簡化為素材審閱／關閉；上一張、下一張、撤回上一個決策移除可見 Header UI（底層 Navigator 點擊、Keyboard ← / →、Auto Next、非循環導航皆保留）。
- Decision Area：底部三顆按鈕同列，依序為核准（Primary）、重新去背（Warning / Danger）、撤回上一個決策（灰色 Outline、低視覺權重）。
- Completion Screen：所有 Reviewable Assets 完成 Decision 後顯示；Needs Rerun = 0 顯示「全部素材已完成審閱」「返回控制台」「撤回上一個決策」；Needs Rerun > 0 額外顯示「X 個素材待重新去背」與「重新去背素材（X）」。判斷邏輯當時使用全域 Reviewable Assets，不使用目前 Filter collection；Needs Rerun 數量沿用 `BNAssetPipelineState.getNeedsRerunAssets()`。（本行為記錄的是 v0.4.5 當時的實作；後續「AI Workflow / Photoshop Automation - 2026-07-12」一節的 Fixed 條目「Rerun 完成後 Review Workspace 卡在完成畫面」已改為依目前 Filter 判斷，見該條目與 `docs/Architecture.md`。）
- Completion Recovery：Completion Screen 可撤回上一個決策並回到正確素材；使用者可透過 Navigator 重新進入任一已完成素材繼續查看、裁切、橡皮擦、儲存、核准或重新去背；Completion Screen 不永久覆蓋 Editor。
- Review Workspace 正式使用者文案中文化（Review Workspace → 素材審閱、All Assets → 全部素材、Needs Rerun Only → 待重新去背、Approved → 核准、Needs Rerun → 重新去背、Undo Last Decision → 撤回上一個決策、Crop → 裁切、Eraser → 橡皮擦、Restore → 復原、Fit to Canvas → 符合畫面、Save → 儲存、View Original → 查看原圖、Pending → 待審閱、Processed → 已處理）。
- `src/app.js` 傳入既有 `exportPhotoshopRerunManifest` 作為「重新去背素材（N）」的 callback。

### Behavior

- 「待重新去背」Filter 為空、但全域仍有未審閱素材時，顯示「目前沒有待重新去背的素材」，不誤顯示全域完成。
- 中文化只限 UI Label；internal values（`approved`、`needs_rerun`、`pending`、`processed`、`all`、`crop`、`eraser`）維持不變。
- 「重新去背素材（N）」目前只呼叫既有 callback，不包含 Background Runner、Photoshop 自動啟動、自動 Import Processed Result、自動第二輪 Review 或 AI Workflow；這些屬於下一個 Planned Phase（AI Workflow）。

> 註（2026-07-11 補充，不更動以上 v0.4.5 已完成內容）：後續 Roadmap 已拆分——Photoshop 端背景處理能力（Ready Check、接收 Manifest、批次去背、Progress / Completion Contract）屬於新增的「Photoshop Automation」前置 Phase；Control Center orchestration（自動建立與送出 Manifest、Processing Mode、自動 Import、自動開啟 Review）屬於「AI Workflow」。詳見下方 Roadmap Notes。

### Boundary

- 不修改 Crop Core Logic、Eraser Core Logic、Undo Stack、Save Runtime Processed Asset Flow。
- 不修改 Keyboard Shortcut 底層邏輯（僅移除可見 Header 按鈕，快捷鍵與 Auto Next 行為不變）。
- 不修改 Photoshop Pipeline、Rerun Architecture、Project State Schema、Asset Pipeline Schema、Resolver 或 Review Decision Model。

## v0.4.4 - 2026-07-10

### Added

- Control Center UI Upgrade。
- Header title updated to `SPX BN生成器`。
- Header 固定一般使用者入口：匯入CSV、匯入暫存、選擇素材資料夾、素材審核。
- 素材審核入口整合處理結果匯入、重新處理素材與開啟素材審核。
- 素材審核入口依既有 asset pipeline / review summary / needs_rerun collection 顯示狀態。
- 中央版位下拉 display order 調整。

### Behavior

- 一般使用者 UI 隱藏 Photoshop / Manifest / Processed Folder 等技術術語。
- 底層 Manifest export、Processed Folder import、Photoshop Rerun 能力保留。
- `建立素材處理檔` 不再作為一般使用者可見入口。
- 版位名稱維持不變，僅調整顯示順序。

### Boundary

- 不修改 Photoshop Pipeline / Runner / Manifest builder。
- 不修改 Processed Folder flow。
- 不修改 Review Workspace UX / Decision Model。
- 不修改 Download 區、Batch Render、Thumbnail 或 Render Engine。
- 不修改 Project State schema、layoutState / layoutStates key、Template / Style JSON。

## v0.4.3 - 2026-07-09

### Added

- Project Persistence。
- Project State v5。
- Persistence Layer：`js/project-persistence.js`。
- single-state Persistence：`single-state.json` 可保存並恢復 latest processed image。
- project.zip Persistence：`project.zip` 可保存並恢復完整 project workspace。
- Download Complete Project：單一主要下載流程輸出 PNG、`project-state.json` 與 `processed/`。
- Latest Processed Image Restore：匯入後不需重新 Import Processed Folder，即可恢復 approved processed assets。

### Behavior

- Project Save = Workspace Save。
- Review Workspace Save 的 latest processed image 會被 single-state / project.zip 保存。
- `project-state.json` 的 `processedAssets` 只保存 `filename`，不保存 processed image `dataUrl`。
- `project.zip` 使用 `processed/` 保存 latest processed image。
- 匯入 single-state / project.zip 後會重建 runtime `processedAssetIndex`。
- Main Canvas、Thumbnail、Batch 透過既有 Resolver / Render Context 使用 restored processed assets。

### Boundary

- 不修改 Approved Asset Resolver API。
- 不修改 Canvas / Render Engine。
- 不修改 Review Workspace UX / Crop / Eraser。
- 不修改 Thumbnail / Batch 架構。
- 不修改 Photoshop Pipeline。
- 不修改 `layoutStates` schema。

## v0.4.2 - 2026-07-09

### Added

- Review Workspace UX Polish。
- Auto Next after `Approve` / `Needs Rerun`.
- Multi-pass Review：`All Assets` / `Needs Rerun Only`.
- Review Progress Header with filtered progress and decision counts.
- Smart Entry for reopening Review Workspace.
- Keyboard Shortcuts for review navigation and decisions.
- Runtime-only Decision Guard：`Undo Last Decision`.
- Remove Drag Tool；Pan 改為 Space temporary pan。

### Boundary

- 不修改 Project State schema。
- 不修改 Asset Pipeline schema。
- 不修改 Approved Asset Resolver API。
- 不修改 Render Engine / Canvas / Thumbnail / Batch。
- 不修改 Photoshop Pipeline。


## Photoshop Rerun Automation - 2026-07-09

### Completed

- Needs Rerun Collection derived from `assetPipelineState.assets` with `status === needs_rerun`.
- `Run Photoshop Rerun (N)` button; disabled when `N=0`.
- `photoshop-rerun-manifest.json` export for needs_rerun assets only.
- Import Processed Folder returns to Review Workspace.
- Latest Processed overwrites Previous Processed; original asset remains preserved.
- Legacy `rejected` Project State imports migrate to `needs_rerun`.

### Boundary

- No queue array schema.
- No Project State root schema change.
- No Photoshop Runner / JSX core change.
- No Main Canvas / Thumbnail / Batch update after rerun import.
- Only `approved` assets enter Approved Asset Resolver and Render Pipeline.

## Review Workspace（Crop / Eraser） - 2026-07-09

### Completed

- Full-screen Review Workspace
- Original / Processed View
- Zoom / Pan
- Crop
- Eraser
- Save Runtime Processed Asset
- Unsaved Changes Guard
- Save Feedback
- Runtime-only Save Architecture

### Boundary

- Save 只更新 Runtime Processed Asset。
- 不修改 Canvas / Thumbnail / Batch。
- 不修改 Approved Asset Resolver API。
- 不修改 Project State schema。
- 不修改 Photoshop Pipeline。

## v0.3.6 - 2026-07-08

### Added

- Smart Layout Propagation
- Per-Job Master Layout
- Runtime-only Master Layout
- Products Zone Auto Fit
- First-time Propagation Dialog
- Update Master Layout
- Apply Master Layout

### Behavior

- 每個 Job 擁有自己的 Master Layout。
- Master Layout 為 runtime-only。
- Master Layout 不寫入 Project State。
- Master Layout 不寫入 layoutStates。
- 每個尺寸第一次建立 layout 時，可選擇：
  - 套用
  - 預設
- Propagation 後建立 target size 自己的 layoutState。
- 各尺寸之後永久獨立。
- 更新 Master Layout 不會自動同步任何已存在的 layoutState。

## v0.3.5 - 2026-07-07

### Project State Completion

- Project State v4 已完成。
- `project-state.json` / `single-state.json` 會保存 `assetPipelineState` metadata。
- Review decision 可恢復：`approved` / `needs_rerun`；legacy `rejected` 匯入時會 migration 為 `needs_rerun`。
- 保存 `processedAsset` metadata，但不保存 processed image `dataUrl`。
- Project State 已達成「可恢復工作區」核心目標。

### State Boundary

- 不保存 `FileSystemHandle` / object URL / `processedAssetIndex` / runtime cache。
- 匯入 Project State 後，若尚未重新 Import Processed Folder，approved processed asset 會 fallback original。
- 重新 Import Processed Folder 後，Main Canvas 可恢復 approved processed assets。
- Thumbnail refresh UX 屬於未來優化，不屬於 Project State 缺口。

### Compatibility

- v2 / v3 Project State 保持相容。
- 未修改 `layoutStates` schema。
- 未修改 Main Canvas / Thumbnail / Batch 架構。
- 未修改 Photoshop Pipeline。

## v0.3.4 - 2026-07-06

### Phase 2D-2C - Batch Approved Assets

- Batch ZIP export now uses approved processed assets.
- Main Canvas / Thumbnail / Batch now share the same `BNAssetResolver` and Render Context.
- Batch remains a projection and is not a state owner.
- No changes to `layoutStates` schema.
- No changes to Project State schema.
- No changes to Photoshop Pipeline.
- No changes to Main Canvas / Thumbnail stable behavior.

## v0.3.1 - 2026-07-05

### Fixed

- 修正三商品 Batch ZIP 匯出後產品壓縮變形與跑位。
- 修正 Batch 匯出後 project-state.json / single-state.json 還原商品位置錯誤。
- 修正 Batch Render 在 iframe 重建後商品身份對應錯誤。
- 統一四個 Editor Launcher 的 Server 啟動流程。
- 全部改為使用 127.0.0.1:8080。
- Launcher 可自動重用既有的專案 Server，不會因不同尺寸互相干擾。
- 新增 Template HTTP 檢查，避免 Server 啟動失敗卻仍開啟瀏覽器。
- 改善本機 Server 啟動穩定性與錯誤提示。

### Architecture

- 三商品 layout restore 身份識別改為：
  id → filename → position
- filename 成為 Batch Restore 的主要商品身份識別。
- position 僅作最後 fallback，不再作為主要識別依據。

### Stability

已驗證：

- Batch PNG 與主 Canvas 完全一致。
- 三商品大小、位置、前後順序可正確還原。
- project-state / single-state 匯入可完整恢復調整。
- 不影響：
  - 1人＋1品
  - Thumbnail
  - Review Workspace
  - Photoshop Pipeline

## Documentation

- 新增 AI-HANDOFF.md。
- 新增 AI 文件架構。
- README / Architecture 更新文件導覽。


## Phase 2D-2B-2 - Thumbnail Render Context

### Changed

- Thumbnail 使用 Render Context，不再依賴 active job。
- Placement / Template 切換後，Main Canvas 與 Thumbnail 維持一致。
- Thumbnail queue item 保存 enqueue 當下的 render context。
- 不修改 job placement / template。
- 不修改 layoutStates schema。

### Stability

- 不影響 Batch。
- 不影響 Project State。
- 不影響 Photoshop Pipeline。

## 2026.07.04-u

Date: 2026-07-04

### Added

- 新增 Asset shared modules：
  - `js/asset-classifier.js`
  - `js/asset-processing.js`
  - `js/asset-render-payload.js`
- 新增共用 Asset Payload 產生流程，主 Canvas、Thumbnail hidden iframe 與 Batch Render 共用同一套素材 payload 組裝邏輯。
- 新增 `layoutStates` per `placementId|templateId` 保存策略，讓不同尺寸 / template 的 transform state 獨立保存。
- 新增 Phase 1.5 State Boundary Review，明確定義 Main Canvas、Thumbnail、Batch Render、Project State、Asset Payload 與未來 Photoshop Pipeline 的讀寫邊界。

### Changed

- 三商品分類改由 `asset-classifier.js` 統一處理，並繼續使用 `product-slot-utils.js` 判斷商品 position。
- Logo 排序、三商品分類、1人＋1品分類、trim 與 Canvas payload 產生從 `src/app.js` 抽到 shared modules。
- 主 Canvas 與 thumbnail hidden iframe 的素材套圖流程改為共用 `asset-render-payload.js`。
- `layoutStates` restore 規則改為只讀目前 `placementId|templateId` key；若目前尺寸沒有 layout state，使用該 template 預設 layout。
- 1人＋1品跨尺寸不做 transform 同步；每個尺寸使用自己的 layoutState 或 template 預設。

### Fixed

- 修正三商品調整後切換 job / 尺寸可能遺失大小、位置、旋轉或順序的問題。
- 修正 `single-state.json` / `project-state.json` 未保存或未恢復調整後 `layoutStates.products` 的問題。
- 修正 1人＋1品 SingleProduct handle、拖曳、縮放、旋轉與 template zone 邊界不一致的問題。
- 修正切換尺寸時 Person 消失或 1人＋1品 restore 順序錯誤的問題。
- 修正 batch render 使用錯誤 job 狀態、掉圖或有調整商品變形的問題。
- 修正主 Canvas 載入 callback race，避免舊 iframe callback 晚到後污染目前尺寸 / template 的素材或 layoutState。

### Design Decisions

- Main Canvas active edit flow 與 Project State Import 是唯二可以寫入 `job.layoutStates` 的邊界。
- Thumbnail hidden iframe 與 Batch Render 只能讀 `layoutStates`，不得回寫 transform state。
- Asset Payload 只負責素材初始套入 Canvas，不負責使用者 transform restore。
- Photoshop Pipeline 未來只接 Asset Pipeline，輸出 processed / approved assets，不直接耦合 Render Engine 或 `layoutStates`。
- 有 `layoutStates` map 時，不得 fallback 到其他尺寸 key。
- 三商品未來可另行設計 Linked Product Transform，但 Phase 1 不做跨尺寸同步。
- 1人＋1品因人物與商品區域強依賴 template 構圖，不做跨尺寸同步。

## 2026.07.02-t

Date: 2026-07-02

### Added

- 新增 `favicon.svg`，並讓控制台、Canvas 與 Editor 入口共用同一個 favicon。

### Changed

- `src/app.js` 的 Template / Style 合併流程只委派 `ADTemplateLoader.applyStyle()`，避免控制台保留第二套 fallback merge 邏輯。
- SingleProduct transform 移除自寫 fallback，統一使用 `box-transform-utils.js`。
- 三商品空 overlay 改為不攔截 pointer events，避免影響 SingleProduct 操作。

### Fixed

- 修正 Person 在部分尺寸可被手動拖曳的問題；Person 僅由 Template `person.fitWidth` 與 person 區域控制。
- 修正 SingleProduct 在 Chrome 實機測試中可見把手但互動容易被 overlay 或邊界限制影響的問題。
- 修正 SingleProduct 拖曳、縮放、旋轉後 DOM style 與共用 transform state 不一致的風險。
- 修正 `/favicon.ico` 404 造成的 console 雜訊。

### Design Decisions

- Person 不支援手動 transform，避免 1人＋1品人物位置與 Template 規格分裂。
- Product 與 SingleProduct 的可操作 transform 必須共用 `box-transform-utils.js`，不保留第二套拖曳實作。
- Template / Style 合併規則只由 `template-loader.js` 維護，控制台與 Canvas 不各自複製合併邏輯。
- favicon 屬瀏覽器入口資源，採共用 root SVG，避免每個入口各自維護圖示。

## 2026.07.01-s

Date: 2026-07-01

### Added

- 新增 `templates/{size}/template.json` 作為排版結構唯一來源。
- 新增 `templates/{size}/styles/01.json`～`16.json` 作為視覺樣式來源。
- 新增 `assets/source/{size}/backgrounds/` 保存背景圖。
- 新增 `assets/source/{size}/info/` 保存資訊圖。
- 新增 Style 下拉，控制目前工單視覺樣式。
- 新增 `scripts/generate-style-json.js` 作為 Style JSON 維護工具。
- 新增 Project State JSON 暫存格式，支援單張與整批工作區。
- 新增匯入暫存 JSON，支援 `single-state.json` 與 `project-state.json`。
- 新增重設工作區，清除目前工作資料並回到初始狀態。

### Changed

- Template Loader 改為載入 `template.json + styles/{styleId}.json`。
- Render Flow 改為由 Project State 指定 size、template 與 style。
- CSV 匯入改為建立全新工作區，不再套用舊狀態。
- 暫存匯入改為恢復工作區，包含素材、thumbnail、layoutState 與 transform。
- Thumbnail hidden iframe 需使用指定 job 的 `template.json` 與 Style JSON。
- 批次產圖 ZIP 內保留 `project-state.json`，用於後續恢復整批工單。
- 文件統一使用 Template = 排版結構、Style = 視覺樣式。

### Fixed

- 修正重新匯入同一 CSV 可能帶到上一次修改狀態的問題。
- 修正 Style 與 Template 概念混在一起造成交接困難的問題。
- 移除使用者需要理解內部樣式編號含義的描述。

### Design Decisions

- Template 只保存位置、尺寸、圖層與素材區域，避免視覺樣式影響排版。
- Style 只保存背景、資訊圖與文字顏色，讓新增樣式時不需要修改 JS。
- CSV 被定義為新工作區，避免瀏覽器暫存或舊 Project State 誤套到新工單。
- 暫存 JSON 被定義為恢復工作區，並將素材 dataUrl 存在 JSON，讓使用者只需管理單一檔案。
- Template Loader 統一負責合併 Template 與 Style，Canvas runtime 不各自猜測路徑。
- Style JSON 產生工具屬於 Developer Tool，不可成為 Runtime 依賴。

## 2026.06.30-r

Date: 2026-06-30

### Added

- 新增商品角色共用模組 `product-slot-utils.js`。
- 新增 Transform 共用模組 `box-transform-utils.js`。
- 新增 SingleProduct transform 支援。
- 新增右側素材 Accordion。
- 新增恢復預設位置。
- 新增左側 thumbnail queue 與 quickThumbnail。

### Changed

- 控制台與 Editor 共用商品角色判斷、position 與 transform 能力。
- 1人＋1品 SingleProduct 與三商品 Product 共用 transform controller。
- 右上狀態 Badge 統一視覺規格。
- 右下下載區文案整理為下載單張圖檔、下載單張暫存、批次產圖、重設工作區。

### Fixed

- 修正三商品 slot 判斷與 Editor 不一致的問題。
- 修正 1人＋1品 `_人` / `_品` 判斷與 Editor 不一致的問題。
- 修正 hidden iframe thumbnail capture lifecycle。
- 修正 singleProduct transform pointer target 與 iframe document 監聽問題。

### Design Decisions

- 商品角色抽成 `product-slot-utils.js`，避免控制台與編輯器判斷分裂。
- Transform 抽成 `box-transform-utils.js`，讓三商品與 SingleProduct 共用拖曳、縮放、旋轉與 reset。
- 右側素材區改 Accordion，降低資訊密度並保持互鎖邏輯。
- 新增恢復預設位置，讓使用者可回到 Template 初始 layout。
- 新增重設工作區，提供明確清空流程。

## Design Decisions

本專案的長期方向是共用能力集中維護。凡是控制台與編輯器都會使用的判斷、排序、transform、暫存或渲染流程，都應抽成 shared module。

重要決策：

- 商品角色判斷只維護在 `product-slot-utils.js`。
- Transform 只維護在 `box-transform-utils.js`。
- Template 與 Style 分離，降低新增樣式成本。
- Project State Serializer 統一單張暫存、整批暫存與匯入暫存。
- 暫存採 JSON dataUrl，降低使用者管理 ZIP / folder 的理解成本。
- 移除尺寸 Badge，避免與版位名稱重複且降低狀態同步成本。
- Main Canvas 是互動 transform 的唯一寫入來源；Thumbnail、Batch Render 與 Asset Payload 只能讀 layout state。
- `layoutStates` 以 `placementId|templateId` 作為 per size/template transform source。

## 建議後續可優化項目

- 將 Project State Serializer 從 `src/app.js` 獨立成 shared module。
- 將 Thumbnail Queue 從 `src/app.js` 獨立成 shared module。
- 將 Accordion 狀態管理從 inline plugin 邏輯整理為可測試模組。
- 將舊 Editor project JSON 相容層更新為 `template/style` 命名。
- 將 `config/templates.json`、`templates/index.json`、`templates/sizes.json` 整理成單一 source of truth。
- 設計 Photoshop Pipeline adapter、job manifest 與 Review Workspace，但需維持 Asset Pipeline 與 Render Engine 解耦。

## Roadmap Notes（未版本化，非 Release）

此區塊記錄 Roadmap 調整決策，不代表任何 Release 或產品功能完成，不建立新版本號，不影響 v0.4.5 既有完成內容。

- 2026-07-11：Roadmap 正式拆分「Photoshop Automation」為「AI Workflow」的必要前置 Phase。目前 Active Phase 為 Photoshop Automation（Proposal 階段）；AI Workflow 狀態調整為 Draft / Paused pending Photoshop Automation，暫停 Proposal Revision / Audit。
- 2026-07-11：Extension System 已從目前 Roadmap 移除（不在 Completed / Current / Future / Next Planned Phase Order 中）。原因：目前沒有新增素材審閱工具的產品需求，Review Workspace 現有的核准、重新去背、裁切、橡皮擦已足夠目前使用。未來若有明確產品需求，將由 Jamie 另外重新提出 Proposal，不預留 Phase 位置。
- 2026-07-11：確認唯一正確的 Photoshop 使用前提：使用者已安裝 Photoshop，並在使用控制台前自行開啟；系統不自動安裝、啟動或關閉 Photoshop；Photoshop 開啟後系統執行 Ready Check，通過後使用者不需要再操作 Photoshop。取代先前「使用者完全不需要知道 Photoshop 的存在」的用詞。
- 2026-07-11：確認 Photoshop Automation 與 AI Workflow 責任不重疊：Photoshop Automation 只負責 Photoshop 端能力（Ready Contract、接收 Manifest、批次去背、Progress / Completion / Failure Contract）；AI Workflow 負責 Control Center 端 Orchestration（建立並送出 Manifest、Processing Mode、讀取狀態、自動 Import、自動開啟 Review Workspace）。
- 2026-07-12：Photoshop Automation 與 AI Workflow 完成 Final Sign-off（功能 Commit、文件 Commit、Tag `v0.5.0`），正式列入 Locked Completed Phases。Active Phase 轉為 **Render Context & Export Workflow（Proposal 階段）**，branch 由 `feature/photoshop-automation` 切換為 `feature/render-context-export-workflow`；Roadmap 順序更新為 Photoshop Automation（Completed）→ AI Workflow（Completed）→ Render Context & Export Workflow（Current）→ QR Code（Next）。Windows Validation（Waiting for Windows Validation Environment）與 Production Deployment（Not Started）維持獨立於此順序之外，不是 Current 或 Next，不得描述為緊接彼此之後。
- 2026-07-12：Render Context & Export Workflow 完成 Batch Render 輸出 placement／template 修正並完成 Final Sign-off（功能 Commit `2ac6546`、文件 Commit `7163db8`、Tag `v0.5.1`，暫時指向文件 Commit，之後將由 Jamie 重新建立到最新文件 Commit），正式列入 Locked Completed Phases。Active Phase 轉為 **None（Waiting for next Proposal）**；branch 仍為 `feature/render-context-export-workflow`；Roadmap 順序更新為 Photoshop Automation（Completed）→ AI Workflow（Completed）→ Render Context & Export Workflow（Completed）→ QR Code（Next，Not Started，尚未建立 Proposal）。Windows Validation（Waiting for Windows Validation Environment）與 Production Deployment（Not Started）維持獨立於此順序之外，不是 Current 或 Next，不得描述為緊接彼此之後。
