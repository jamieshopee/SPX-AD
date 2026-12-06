# AI-HANDOFF.md

## 商品影子關閉狀態於 Transform 後持續同步修正（2026-12-06）

- Code Commit：`086e6009f8a6f1fd61a148408a8362a78002f120`（`086e600`，`fix: preserve disabled product shadow during transforms`）。Parent：`76c36d78890a5bc4da2c231c5ddcb20657b11f3e`。Scope：`M js/layout-runtime.js`；Stat：`1 file changed, 2 insertions(+)`。Docs Commit：Pending。
- Bug：右側欄關閉商品影子後，移動商品會使影子再次顯現。
- Root Cause：Job state 的 `productShadowEnabled` 正確維持關閉，但 Canvas shadow settings handler 未同步商品 box 的 `dataset.shadowEnabled`，導致後續 transform、reset 或 redraw 讀取舊狀態並重新繪製影子。
- Fix：於 `js/layout-runtime.js` 的三商品與 Single Product shadow settings handler，在既有 `BNProductShadowAdapter.update()` 前同步 `dataset.shadowEnabled`；關閉為 `'0'`，開啟為 `'1'`。
- Current Behavior：商品影子關閉後，後續商品 transform、reset 及 redraw 維持關閉，直到使用者再次手動開啟；三商品版型及 1 人＋1 品 Single Product，涵蓋四個正式尺寸。
- Validation：Codex 靜態檢查 PASS；Jamie Manual Validation PASS。未將未明確回報的個別尺寸、操作項目或瀏覽器測試另行標記為 PASS。
- Scope Boundary：保留既有 Job state、右側欄開關與 label、個別商品 shadow settings、`light: off`、商品 transform、layout state 及 shadow renderer。

## 一鍵關閉商品影子回歸修正（2026-11-09）

- Code Commit：`abcb7f85c8d6f7867be84271c2a400278d1d1a19`（`abcb7f8`，`fix: restore global product shadow toggle`）。Parent：`c80a21bd660d01d6e3ff585917bb74f4eb9e49cc`。Docs Commit：Pending。
- Root Cause：`src/app.js` 的 `updateMainCanvasImageSourcesForJob()` 重建 payload 時使用暫時商品 ID；Main Canvas 既有商品 box 使用不同的 runtime ID，導致 `bn-product-shadow-settings` 找不到既有商品，shadow layer 未被更新。
- Fix：改用 `id: box.dataset.id || product.id`，優先沿用既有畫布商品 ID。全域 `productShadowEnabled` 關閉時可立即移除商品影子，重新開啟時恢復原有影子；三商品與 1 人＋1 品商品的個別影子設定、`light=off` 語意及既有 Iona renderer 不變。
- Validation：Jamie Chrome Manual Validation PASS，已確認右側欄全域關閉後畫布影子立即消失，重新開啟後影子恢復。本修正未改變 Iona 核心、Project State v5、背景取色、手動選色、四尺寸或既有 Preview／Thumbnail／Batch／PNG Export 語意。

## Iona_shadow_v3 商品影子整合完成（2026-10-29）

- Code Commit：`f4bae23250ccd73708c18eade8e37cd85697addb`（`f4bae23`，`feat: integrate Iona product shadow rendering`）。Parent：`c2e5ec839e95d4ce895bfc07b0755c69cc98aa97`。Docs Commit：Pending。
- Current Behavior：三商品各商品與 1 人＋1 品的 Single Product 使用 `js/product-shadow-core.js` 的 Iona_shadow_v3 alpha 輪廓 renderer，產生接觸影子與主影子；Person、雙人、Logo 與其他模式不使用此功能。SPX AD 既有商品旋轉仍由既有 transform 操作提供，不新增 Iona Demo 旋轉滑桿。
- UI／State：右側商品清單在「移除」左側提供「影子調整」，設定在該商品下方 inline 展開，同時最多一張；每張商品獨立保存 Iona 控制項。`productShadowEnabled` 仍是全域 Job 開關，個別 `light=off` 只關閉該商品；「恢復影子預設值」不觸發位置 Reset。Project State version 維持 `5`，新增 additive `productShadowSettings`，`layoutStates` 不變，舊案缺欄位使用 Iona 預設值。
- Render Flow：`js/product-shadow-adapter.js` 依 `#底圖` 實際圖片及商品 geometry 建立取樣 canvas，`auto` 沿用 Iona `resolveColor()`、HSL darken 與 alpha 輪廓；背景樣式變更、初始 placement、重新排版、換圖、Reset、拖曳、縮放與旋轉會同步重繪。Main Canvas、Thumbnail、Batch、單張 PNG 共用同一 renderer 與 render-ready 等待，4MB PNG 流程不變。
- Bug Fixes：初始影子位置錯誤的根因是後續整組排版只重繪新增商品，修正為依最終 geometry 刷新商品 shadows；背景色未變的根因是樣式切換只更新 `#底圖.src` 未通知 shadow redraw，修正為背景載入／切換後同步重繪。Iona 取樣與 HSL darken 維持原始演算法。
- Validation：Jamie Chrome Manual Validation PASS，涵蓋三商品、1 人＋1 品、四尺寸、初始位置、auto／manual 顏色、影子控制、Transform、全域開關、Thumbnail、Batch、單張 PNG Export 與既有輸出流程。未宣稱未執行的自動化、Node.js 或其他瀏覽器驗證。

## 雙人編輯器控制與可見範圍完成（2026-10-29）

- Code Commit：`b3fec6a1a5113bdb033e6dd2aa4bf1c2ee77e67c`（`b3fec6a`，`feat: complete two-person editor controls and visibility bounds`）。Docs Commit：Pending。
- Current Behavior：`two_persons` 右側獨立 Accordion 最多兩張人物，支援左／右人物上傳、精確同檔名置換、個別移除、縮圖清單、上下排序與整組 Reset；排序只改 front／z-index，不交換 left/right slot、filename 或 Transform。單張使用共同 `operationRect`，雙張使用各自 left/right slot rect；左右可獨立拖曳、wheel 等比縮放、跨中線、重疊與合法部分裁切。Reset 依目前存在人物重算預設幾何，不清除素材或改變 front。
- Geometry：四尺寸既有設定不變：`1080x1920` 左 `(6,720,530,1200)`、右 `(544,720,530,1200)`、共同 `(6,720,1068,1200)`、左前；`1599x1080` 左 `(771,100,395,980)`、右 `(1176,100,395,980)`、共同 `(771,100,800,980)`、左前；`984x309` 左 `(488,24,180,285)`、右 `(678,24,180,285)`、共同 `(488,24,370,285)`、右前；`3189x3992` 左 `(145,1669,1430,2323)`、右 `(1616,1669,1430,2323)`、共同 `(145,1669,2901,2323)`、右前。
- Visibility：雙人專用 `alpha >= 2` bounds 同時供初始 width-first 縮放、可見最高點頂部對齊及 drag／wheel validator；排除 alpha=1 極低透明度殘留。每張人物的有效可見範圍與 Canvas 交集寬、高各須至少 `80` 個原始 Canvas 像素，且與共同 `operationRect` 仍須有正面積交集。`80px` 不適用 operationRect、其他版型或 CSS 顯示像素；alpha>=2 外接矩形不是逐像素 occupancy，不宣稱對所有透明洞提供數學保證。其他模式及全域 alpha>0 規則不變。
- State：同一 Job 切換版位時以目前 activePlacement／current render layout key 還原 Layout State，不使用原始 `job.placementId` 取代目前 render context；已修復 `1080x1920` → `984x309` 人物消失問題。既有 Project State／JSON schema 相容性保留。
- Validation：Codex Code Final Integrity Review、`git diff --check` 與隔離頁面載入 PASS；Jamie Chrome Manual Validation PASS。Safari、ZIP／批次輸出及其他未實際執行的完整跨瀏覽器回歸未宣稱 PASS。Docs Commit：Pending。

## 四尺寸獨立 2 人版型與自動去背整合完成（2026-10-23，歷史 baseline）

- Code Commit：`b5037037101b6116e7a40c73a490f192f9d65418`（`feat: add two-person layouts with background removal`）。本節記錄初始核心 baseline；目前控制與可見範圍以 `b3fec6a` 條目為準。Docs Commit：Pending。
- Historical baseline（目前已由 `b3fec6a` 更新）：四個正式尺寸各自使用獨立 `two_persons` 設定；當時完整且唯一的 `_PRODUCT_01_左配品(人)`／`_PRODUCT_02_右配品(人)` pair 進入雙人模式，Alpha visible bounds 使用 `alpha > 0`。目前 single／pair、alpha>=2 與控制行為以本文件上方 current-state 條目為準。
- Transform／State：左右人物使用獨立 Canvas 節點與 Transform，可自由等比例拖曳／縮放、跨中線、重疊及部分畫布裁切；Alpha 可見範圍與共同操作矩形及 Canvas 均須有正面積交集。Job／尺寸／Template 的 layout state 保存與還原沿用既有資料流，Info／QRCode 固定圖層優先。
- Pipeline：左右各建立一筆既有 `person` role、`mode: two_persons`、`slot: left/right` record；兩筆 Manifest 均 `removeBackground=true`，Resolver 依 Job／role／slot／filename 選取 processed source。approved 優先使用 processed PNG；pending、未核准或缺失時依既有契約 fallback 原圖。Preview／Thumbnail／Export 共用同一來源與狀態資料流。
- 四尺寸：`1080x1920` 左 `(6,720,530,1200)`、右 `(544,720,530,1200)`、共同 `(6,720,1068,1200)`、左前；`1599x1080` 左 `(771,100,395,980)`、右 `(1176,100,395,980)`、共同 `(771,100,800,980)`、左前；`984x309` 左 `(488,24,180,285)`、右 `(678,24,180,285)`、共同 `(488,24,370,285)`、右前；`3189x3992` 左 `(145,1669,1430,2323)`、右 `(1616,1669,1430,2323)`、共同 `(145,1669,2901,2323)`、右前。
- Validation（歷史 baseline）：Codex 靜態與針對性自動測試 PASS；Jamie Chrome 實測雙人正常匯入與自動去背 PASS。當時右側欄層級切換 UI、手動換圖與雙人 Reset 尚未納入；目前狀態以本文件上方 `b3fec6a` 條目為準。Safari、Photoshop 外部流程、四尺寸完整視覺對位及完整 Preview／Thumbnail／Export 瀏覽器回歸未完整驗證，未宣稱 PASS。

## PNG 4 MB 無損最佳化與超標備援完成（2026-10-21）

- Code Commit：`ee24029cf41636a3ad63ab0afe4d9949f17d867a`（`feat: add lossless PNG optimization with 4MB fallback`）。Docs Commit：Pending。
- Current Behavior：四個正式尺寸 `1080×1920`、`3189×3992`、`1599×1080`、`984×309` 的單張最終 PNG 下載與 Batch ZIP 最終 PNG，每張以實際 PNG bytes 判斷 `4,000,000 bytes` 上限。原始 PNG 達標時保留原始 bytes；超標才以既有 Capture PNG data URL 解碼 RGBA，呼叫 `UPNG.encode([rgba.buffer], width, height, 0, undefined, true)`，驗證 PNG 格式、尺寸、RGBA／alpha pixel-exact 與 Blob bytes 後，僅在達標時使用最佳化結果。
- Failure / Fallback：最佳化後仍超標、失敗或結果變大時保留原始 PNG並標示「待人工壓縮」。單張顯示超標警告；Batch 逐張處理，達標 PNG／JSON 維持 basename 配對，備援 PNG／JSON 放入 `待人工壓縮/`，根目錄加入 `輸出狀況.txt`，完成畫面顯示達標、待人工壓縮與真正失敗數量；無損後仍超標不計為真正輸出失敗。
- Scope Boundary：不適用 Project ZIP、`exportProjectZip()`、processed assets、Photoshop Automation、SPX Helper、Preview、Renderer、iframe capture contract、Project State、Template、Logo、人物、商品、文字或其他尺寸／格式流程；不使用有損壓縮、indexed quantization、palette 降色、dithering、Worker 或 WASM。
- Validation：Codex 自動化測試與 Code Diff Review PASS；Jamie Manual Validation PASS。Safari／Chrome 個別測試結果未有明確證據，未宣稱 PASS。UPNG／pako 與授權檔來自 SPX 參考專案 `快速取件/js/vendor/`。Code Commit 的唯一 Approved Third-Party Vendor Whitespace Exception 為 UPNG 上游既有 trailing whitespace 與 EOF blank line，`git diff --check HEAD^ HEAD` 實際為 FAIL exit 2；SPX AD 與參考 UPNG SHA-256 一致，此例外不擴大為通用規則。

## 1人＋1品 Person 自由拖曳與滾輪縮放完成（2026-10-20）

- Code Commit：`d2ac7ae2e91d6c9482579c34b84bba001de303b6`（`feat: enable free person transform in single product layouts`）。Docs Commit：Pending。
- Root Cause：舊 Person 使用 `canvas-entry.js` 的 Y-only controller，只能改變垂直位置，未接入共用 `BNBoxTransformUtils.attachBoxTransform()`，因此沒有 X/Y 拖曳、wheel 縮放或獨立 transform state。
- Current Behavior：1人＋1品 Person 現在使用獨立 transform box，共用既有拖曳／縮放工具；可上下左右拖曳、以滑鼠滾輪等比例縮放，旋轉對 Person 停用。Person 與 SingleProduct 可重疊，圖層順序維持既有 Template 定義，Person 可跨越原 Person zone 且不受其 overflow 裁切。
- Approved Union：`984×309`=`x488 y24 w370 h285`；`1080×1920`=`x50 y720 w1025 h1200`；`1599×1080`=`x771 y100 w800 h980`；`3189×3992`=`x145 y1669 w2900 h2323`。
- Persistence／Compatibility：Person 的 `left`／`top`／`width`／`height`／`userAdjusted` 由既有 `layoutState` collect／restore 保存；Reset 還原初始位置與尺寸；手動換圖保留已調整 transform 並維持比例。舊 JSON 缺少尺寸時沿用原始初始尺寸，舊 Person zone absolute 座標會轉換為 box-local 座標；Project State version 維持 `5`。
- Validation：Git Final Integrity Review、`git diff --check`、四尺寸 union geometry 核對、Canvas 本機 smoke test、Canvas 載入期間未觀察到 console error／warning、Jamie 第一輪人物操作 Manual Validation：PASS。四尺寸完整 Browser Regression、JSON Import／Export、Single-state／Project-state 實際匯入匯出、Batch Export、Preview／Thumbnail／PNG 全流程回歸：NOT RUN。

## 單張商品自動 contain 置中與 1人＋1品合併區域拖曳完成（2026-10-19）

- Code Commit：`f208e6776cb0e12c114a8640081fb59ea47a161e`（`feat: center and expand single product layouts`）。Codex 靜態與針對性測試 PASS；Jamie Manual Validation PASS。
- Current Behavior：三商品只有 1 張商品 PNG 時，使用既有 `threeProducts` 整體區域，依最終素材 ratio 等比 contain 並水平／垂直置中。1人＋1品只有 1 張商品 PNG 且 `person === null` 時，使用核准的 Person＋SingleProduct bounding union，依最終素材 ratio 等比 contain 並水平／垂直置中；匯入後未旋轉 box 可在同一合併區域內自由拖曳且完整受限於該區域。
- Approved Union：`984×309`=`x488 y24 w370 h285`；`1080×1920`=`x50 y720 w1025 h1200`；`1599×1080`=`x771 y100 w800 h980`；`3189×3992`=`x145 y1669 w2900 h2323`。
- Preserved Flow：沿用既有 `autoTrim()`、Shadow 最終 ratio 與等比縮放；正常多商品、正常人物＋商品、其他版型、手動縮放／旋轉、layoutState restore 與輸出流程維持原行為。restore 仍直接套用保存位置，不新增 clamp；旋轉仍沿用未旋轉 box 邊界規則。
- Scope Boundary：特殊拖曳 bounds 只在自動匯入 payload 帶有 `initialTarget` 時傳入；未提供特殊 bounds 時 `box-transform-utils.js` 維持原 zone bounds。未修改分類、Template Registry、Project State／layoutState schema、Photoshop Automation、SPX Helper、Asset Resolver、Logo、文字、QR Code 或其他既有功能。

## Logo 白底開關、透明背景自動縮放與單行 Radio UI 完成（2026-10-18）

- Code Commits：`507a11423b8a03a8b9c9fd58d240bc1fe3cedb3c`（`feat: add per-job logo white background and transparent layout`）與 `3fa5b7a3119696e903b5a181e0d4ccf08255f326`（`feat: improve logo white background radio control`）。兩筆均已完成 Browser Validation 與 Jamie Manual Validation PASS。
- Current Behavior：每個 Job 保存 `logoWhiteBackgroundEnabled`；新 Job 與舊 Project State v5 缺欄位時預設 `true`，Project Export／Import 會保存與還原，Project State version 維持 `5`。
- Current UI：Logo Accordion 使用單行互斥 Radio：`Logo 白底　◉ 開啟　○ 關閉`。選取狀態依目前 Job 同步，事件沿用既有 `_bnToggleLogoWhiteBackground()` 與 `_bnUpdateLogoBackgroundControl(state)`。
- Render Behavior：開啟時保留原本白底與 Logo 排版；關閉時使用既有裁切後有效內容，在原始 LOGO 範圍內等比最大化，保留多 Logo 排序、固定 gap、圓角與垂直置中，不保留 Template padding、不裁切、不拉伸。
- Alignment Contract：`1080×1920`、`3189×3992` 水平置中；`1599×1080`、`984×309` 水平靠左至原始 LOGO 範圍左緣。未實作主標文字 Range／文字幾何測量。
- Boundary：Search_Image2／Search_Image3 與 `logo範圍_左`／`logo範圍_中`／`logo範圍_右` 特殊 Logo zone 維持既有行為。Main Canvas、Thumbnail、單張 PNG、Batch Export 沿用既有 ACK／transaction／render generation；未修改 Photoshop、PSD、Helper、Asset Pipeline、Review Workspace、Template JSON 或 Project State schema version。

## 新版正式工單 CSV Import 相容與完整專案 ZIP 命名完成（2026-08-20）

- Code Commit：`42bc8d28949d3152216eff4369fddde6751f8515`（`feat: support updated work order import and project zip naming`）。Browser Validation 與 Jamie Manual Validation 全部 PASS。
- 新版 CSV Contract：整批 Placement 固定讀 H3，且只接受既有四個 canonical Placement；A 欄「曝光版位」不是 SPX AD Placement source。每列 Job ID 讀 O 欄「曝光門市組別（SPX填寫）」、Style 讀 I 欄「風格填寫」，文字依 K／L／M 寫入 `headline`／`subheadline`／`disclaimer`，P／Q 分別寫入商品素材／Logo filenames，R 為輸出檔名。
- 原廠視覺排除：J 欄 trim 後只要非空，該列即在 Import parsing boundary 直接 skip；不建立空 Job、不只略過文字，也不是匯入後再刪除。
- QR URL：新版取標題列中第一個清理後 exact `縮短網址`（S 欄），U 欄同名欄位及 T／V／W 等內部 QR 欄位不得覆寫；網址仍進入既有 `job.qrCodeUrl`／`BNQrCodeUrl.normalize()` flow。舊格式第一行 exact `QRcode` mapping 與其他舊 CSV mapping／Placement fallback 全部保留。
- 完整專案 ZIP：正式 UI 外層檔名改為 `SPX AD_MM-DD.zip`，日期來源仍是 `new Date().toISOString()`。只改外層 filename；ZIP 根目錄逐 Job PNG／同 basename version 5 single-state JSON、單張下載命名、`banners_YYYY-MM-DD.zip` 與未連接正式 UI 的 `exportProjectZip()` 均不變。
- Validation：新版 CSV 建立 POPUP-A／B／C 共 3 Jobs，Styles `07`／`08`／`02`；POPUP-D 因 J 欄有值未匯入；P 欄 filenames 分別解析 2／3／2 筆、Q 與 S mapping 正常、U 未覆寫 S，QR Code 實際 Render，legacy CSV regression PASS，Browser Console error 0。測試未提供相符 PNG 素材資料夾，因此只驗證 filename parsing／既有 matching flow，不宣稱新版商品／Logo 圖片 Render PASS。實際下載 `SPX AD_08-20.zip` 可正常解壓，根目錄為 3 組 PNG／JSON 配對、每份 JSON 為 Project State version 5 且只含 1 個 Job；單張 PNG／JSON 下載亦 PASS。

## Job-scoped 商品影子開關完成（2026-08-07）

- Code Commit：`7c3bc27`（`feat: add job-scoped product shadow toggle`）。Browser Validation 與 Jamie Manual Validation 全部 PASS。
- Current Behavior：每個新 Job 的 `productShadowEnabled` 預設為 `true`；使用者可只針對 active Job 關閉／重新開啟商品影子。三商品與 Single Product 共用此狀態，不同 Job 可各自不同。
- Render Root Cause：Shadow 不是 CSS／Canvas Runtime filter，而是在 render payload 建立階段由既有 `autoApplyShadow()` 烘焙進商品圖片 data URL。Template `autoShadow` 與 Job `productShadowEnabled` 都允許時才套用；Job 關閉時使用 `autoTrim()` 結果。
- Source Flows：Direct Import、Photoshop approved assets 與右側欄手動換圖都在既有呼叫層遵守目前 Job 狀態；手動換圖不會把已關閉的 Shadow 重新開啟，重新開啟亦從未加影子的 canonical／raw source 重新產生，避免雙重 Shadow。
- UI / Canvas：商品圖與 1人＋1品 Accordion 各有一顆按鈕，但共用同一 Job boolean、同一 handler 與同一 UI update。Canvas 沿用既有 approved product refresh flow；不 reset、不重建商品 DOM、不修改 geometry 或 `layoutState`／`layoutStates`。
- Persistence：`productShadowEnabled` 是 Project State v5 的 additive Job root boolean。單張暫存與完整專案逐 Job single-state JSON 都保存；匯入 restore 使用 `value !== false`，舊 version 5 JSON 缺欄位時預設開啟，version 維持 `5`。
- Scope Boundary：Person、Logo、背景、Info Graphic 與 QRCode 不受影響；未修改 Shadow 演算法／視覺參數、Template `autoShadow`、Photoshop Automation、SPX Helper、Review Workspace、Approved Asset Resolver 或 `qrcode-demo`。

## SPX AD Banner WOFF2 字型遷移完成（2026-08-06）

- Code Commit：`df623db42faab41bf651e4cb226fd7c677b2f0cd`（`perf: replace TTF fonts with WOFF2`）。
- Current Stable Behavior：正式 Banner 字型已由舊 TTF 全面遷移為 WOFF2；四份正式 Template 與 generated `templates/template-registry.js` 均使用 WOFF2，Canvas 動態 `@font-face` 使用 `format("woff2")`。
- Preserved Font Contract：Regular／Medium／Bold 字型家族與 300／400／700 weight mapping 不變；既有 `document.fonts.load()`、`document.fonts.ready`、Canvas 初始化與 Capture 流程不變。
- Assets：舊 TTF 已刪除，`assets/fonts/` 只有 Regular／Medium／Bold 三個正式 WOFF2 字型。
- Validation：984×309、1080×1920、1599×1080、3189×3992 四尺寸 Canvas、Regular 300／Medium 400／Bold 700、單張 PNG、2 筆工單完整專案／Batch、舊 Project JSON、Project State v5 single-state JSON、Registry 離線載入邏輯，以及 Jamie Manual Validation 全部 PASS。
- Integration Boundary：SPX Helper、Photoshop Automation 與 AI Workflow 不參與 Banner Browser 字型載入，因此不受影響，也不需要重新 Build／Packaging SPX Helper。
- Scope Boundary：未修改 Template 排版數值或文字樣式規格；未修改 Style、Project State、Import／Export、Batch 架構；未修改 SPX Helper、Photoshop Automation、AI Workflow 或 `qrcode-demo`。
- Roadmap Boundary：本次是 Performance／Asset Format Migration，不構成新 Phase，不改變 Roadmap、版本號或任何 Locked Completed Phase 狀態。

## Review Workspace Close 恢復 Completion Screen 完成（2026-08-01）

- Code Commit：`7157b2a5294cbcc31e9dc84af32c424d7e288e18`（`fix: restore review completion screen on close`）。
- Root Cause：第一輪完成所有必要素材 Review 後，切換 Filter 會清除 Completion 顯示旗標並回到 Detail View；若仍有 `needs_rerun`，右上角 Close 又會被既有 `canClose()` guard 拒絕，但先前不會恢復 Completion Screen。Review Decision、Pipeline State 與 Workflow phase 均未遺失。
- Current Behavior：在「第一輪已完成、仍有 Needs Rerun、Close 被 guard 拒絕」的唯一情況下，Close 會回到既有 Completion Screen，讓使用者再次操作「重新去背素材（N）」與「返回控制台」。
- Scope Boundary：只修改 `js/asset-review-workspace.js` 的 `requestClose()`；未修改 Filter、Completion Screen 設計、Review Decision、Asset Pipeline、AI Workflow、`src/app.js`、第二輪規則或任何架構邊界。
- Validation：Browser Validation、Browser Console error 0、`node --check`、`git diff --check` 與 Jamie Manual Validation 全部 PASS。

## 右側欄手動 Master Layout 控制移除完成（2026-07-31）

- Code Commit：`a41913a93e4474a6ee3ebbb9ce0e3e0d9000a166`（`feat: remove manual master layout controls`）。
- Root Cause：「更新 Master Layout」與「套用 Master Layout」已不再作為正式 UI，避免使用者透過右側控制面板手動建立或套用 Master Layout。兩者原由 `ensureProductMasterControls()` 動態建立，只隱藏或事後移除會有 Job／Template 切換後重新產生的風險。
- Current UI：右側控制面板不再建立兩個按鈕、兩者專用容器或 click listeners；「恢復預設位置」維持正常顯示與操作，不保留多餘空白容器。
- Preserved Flow：底層 Master Layout capture／propagation 能力、Smart Layout Modal，以及 `selectJob()`／`selectTemplate()` 的自動 propagation 流程均維持不變。
- Scope Boundary：只修改 `src/app.js` 的 `ensureProductMasterControls()`；未修改 Master Layout 演算法、Render Context、JSON／Project State、Canvas render、Photoshop Helper，亦未清除或重構底層 Master Layout 函式。
- Validation：兩個按鈕不再顯示；「恢復預設位置」正常；Job／Template 切換不會重新產生按鈕；Smart Layout 自動 propagation 正常。Browser Validation 與 Jamie Manual Validation PASS。

## CSV 匯入版位預設完成（Legacy Compatibility，2026-07-30）

- Code Commit：`d9cf130e8cee6c0f95e520f39a4c5bc1e4d45607`（`feat: support placement defaults from CSV imports`）。
- Legacy CSV Contract：舊入稿表的 H6 是整批共用 Placement；H7:H11 是各 Job 原有 Style。兩者共用 H 欄，但 Placement 只接受四個完整合法字串，H6 不建立 Job，H7:H11 繼續沿用既有 Style 解析與正規化。新版正式工單改讀 H3 Placement 與 I 欄 Style，詳見本文件最上方 2026-08-20 完成紀錄；舊行為仍作為相容 fallback 保留。
- Mapping：`TVBN-智取店` → `tvbn-smart-store`（`TVBN-智取店_1080x1920`）；`TVBN-一般門市` → `tvbn-standard-store`（`TVBN-一般門市_1599x1080`）；`繳費機手機號碼輸入畫面下 BN` → `payment-phone-banner`（`繳費機手機號碼輸入畫面下 BN_984x309`）；`智取店繳費機 BN` → `smart-payment-banner`（`智取店繳費機 BN_3189x3992`）。
- Behavior：合法 batch-level Placement 只作為普通 CSV Workspace 的首次 Import Default，不是鎖定。匯入後使用者仍可自由切換 Placement，切換 Job 不會自動切回 CSV 初始值；空白或非法值不新增錯誤或警告，完全沿用既有第一個可用 Placement fallback。
- Implementation Boundary：只修改 `src/app.js`；新增 `resolveCsvImportPlacement()`、調整 `importFile()`，並讓 `ensureWorkspaceReadyForJob()` 接受 optional `preferredPlacementId`。Preferred 值只在首次 Workspace 初始化且 `activePlacement` 尚未存在時有效；無參數呼叫維持原行為。
- Preserved Flow：未修改 `parseCsvToRows()`、`findHeaderRow()`、`parseJobsFromRows()`、`createJob()`、`selectJob()`、Template、Style Runtime、JSON Schema／Import／Export、Asset Pipeline、Review Workspace、Direct Import、Canvas Engine 或 `qrcode-demo`。JSON 仍以既有流程自然保存與還原 Placement／Template／Style state。
- Validation：實際 CSV 建立 5 筆 Jobs，初始 Placement 為 `tvbn-smart-store`，Styles 為 `01`／`02`／`05`／`07`／`10`；四個合法 mapping、空白／非法 fallback、自由切換與 Job 切換不鎖回全部 PASS。Browser Console error 為 0，未發現 stale Canvas transaction 或額外 reload；Jamie Manual Validation 與 `git diff --check` PASS。

## 右側欄文字即時同步 Canvas 完成（2026-07-30）

- Code Commit：`40227ca17d7b5c1bc067c8b52f96686c8f7f6092`（`feat: replace manual text apply with live canvas sync`）。
- Root Cause：主標、副標、日期／警語原本只在輸入時更新計數與 active Job；Canvas 必須另外按「套用文字到模板」才會呼叫既有驗證與 `sendRecord()`。
- Current Flow：已移除「套用文字到模板」按鈕。三個文字欄位在非 composition 的 `input`、`blur` 與 Enter 直接沿用 `runBanwordCheck()`、`banwordEngine`、`currentRecord()`、`validateRecord()`、`sendRecord()` 同步目前 Job；Enter 不插入換行。
- IME Boundary：`compositionstart` 後不送出中間字串，Enter 同時受 composition flag、`event.isComposing` 與 `keyCode === 229` 保護；`compositionend` 立即同步最終文字。同步入口只有局部 boolean re-entry guard，用於避免禁用語引擎改寫欄位並 dispatch input 時重入。
- Validation Boundary：既有禁用語、自動替換、允許字元清理、數字／日期格式、Toast、8／7／14 字限制與 0.5 字算法全部沿用；驗證未通過時 Canvas 保留最後合法內容。若引擎改寫欄位，input、active Job 與 Canvas 均保存／顯示清理後內容。active Job 的三欄明確皆為空字串時仍送出空的 `bn-text` 以清空 Canvas；無 active Job 或無效 record 仍不送出。
- Render Boundary：文字同步只更新目前 Job，並透過既有 `bn-text` postMessage 更新 Canvas 文字節點；不 reload iframe、不重建 Template、不重新載入圖片，也不修改 Canvas 排版、Template、Style、CSV 初始套用、暫存、素材、QRCode、Batch、Export 或 Project State schema／serialization 邏輯。
- Validation：Browser Validation 全部 PASS；Jamie Manual Validation（含原生中文 IME composition、選字與 Enter）全部 PASS；Console error 為 0，未觀察到 iframe reload 或新增 network request。

## 右側欄手動換圖驗證修正完成（2026-07-30）

- Code Commit：`8cb7c27c71d664ececb6b57487e921a3f0c44839`（`fix: validate manual image replacements before commit`）。
- Root Cause：Logo、商品圖、Person／Single Product 缺少一致的 Commit 前驗證，部分流程可能在 decode／預處理完成前先修改 runtime 或 Canvas；既有判斷亦過度依賴副檔名／`File.type`，無法可靠識別實際 WebP、假 PNG 與損壞圖片。
- Locked Flow：每個 File 獨立執行 `validate → prepare → commit`，不做多檔 transaction 或 rollback。檔名、Magic Number、decode、既有 trim／shadow／尺寸計算全部成功後，才進入既有 Commit；失敗檔案不得改變原圖，已成功的其他檔案不回復。
- Format Contract：Picker 對使用者仍只宣告 PNG；正式使用者說明維持「手動換圖請使用已完成去背的 PNG，且檔名必須與要取代的圖片完全一致」。Runtime 依實際內容接受可辨識且能成功 decode 的 PNG／WebP，不以副檔名或 `File.type` 作為唯一依據；其他格式、假 PNG、損壞或無法 decode 的圖片均拒絕。
- Filename / Addition：只有替換已存在素材時才要求完整檔名（含大小寫與副檔名）完全一致。Logo 空 slot、商品未滿三張且有合法空位、Person／Single Product 尚無素材時維持既有新增能力；商品已滿三張或指定 slot 已被不同檔名占用時不得覆蓋。
- Error UI：三個 Upload Box 各自使用具名紅色 transient inline error，不使用 Modal；再次選檔、成功或切換 Job 時清除。錯誤只存在 DOM，不得進入 Job、Project State、`_manualRenderState`、JSON 或 Download。
- Scope Boundary：未修改 Download／Export／ZIP、Import、Batch Render、Project State／`_manualRenderState` schema、Canvas Contract／handler、Render Engine、Asset Resolver、Photoshop Automation 或任何圖片排版／尺寸／陰影／裁切／排序演算法。
- Validation：Static Check、Browser Validation 與 Jamie Manual Validation 全部 PASS；單張 PNG、單張暫存 JSON、匯入暫存、完整專案與 Batch Render 回歸 PASS。

## macOS SPX Helper 0.6.2 Packaging Completion（2026-07-30）

- Packaging Commit：`3a8e925e773338491abb03b3c6cc7fdd60a0994f`（`chore: package macOS Helper 0.6.2`）。
- Related functionality：Code Commit `f37d37e13b0770acab0559dae318576c82458971`（`fix: guard WebP content with PNG extension`）；Docs Commit `eb8e67ce09405bda4d22de766faf14138afca271`（`docs: document WebP PNG mismatch guard`）。
- Cross-platform 0.6.2 context：Windows Packaging Commit `2099e22d9e2c7bdb685d903c893dded94f933b2f`；Windows Packaging Docs Commit `aa95d94d740ac646a19f73bce6a4d6a6a73c01ba`。
- Version／Deliverables：Product Host、App bundle、PKG metadata、validators 與 receipt expectation 均同步為 `0.6.2`；產物為 `SPX Helper.app` 與 `SPX Helper-0.6.2.pkg`。PKG SHA-256：`32b55924db02074c35292a03edd564f3b98032e74565e4f1f310c8fbe50dd596`。
- Build／Artifact Validation：macOS static packaging validation、PyInstaller App build、structural codesign verification、component plist、`pkgbuild`、`productbuild` 與 PKG expansion／metadata／payload validation 全部 PASS；Product Host lifecycle regression 29 項 PASS。
- Jamie Manual Validation：安裝、Menu Bar、Version `0.6.2`、無 Dock icon、無 Terminal window、`/ready`、LaunchAgent、package receipt `0.6.2`、Photoshop 2026 去背、Processed PNG／report／Matching／Review 全部 PASS。WebP content + `.png` filename 正確回報 `background_removal_failed`，後續素材繼續完成。
- JSX Inclusion：Repository、App bundle 與 PKG payload 的 `remove-background.jsx` byte-for-byte 一致，共同 SHA-256 為 `796680519c488f53587d385a06785d3aac6059e4530953c598ec6e56ee8e89a7`。
- Identity／Install Contract：Bundle ID `com.spxad.helper`、Package ID `com.spxad.helper.pkg`、LaunchAgent `com.spxad.helper`、`/Applications/SPX Helper.app`、`/Library/LaunchAgents/com.spxad.helper.plist`、`RunAtLoad = true`、無 `KeepAlive`、component `upgrade` 與不可 relocation 均維持既有值。
- Local Build Limitation：本機無有效 Developer ID Application／Installer identity；App 為 ad-hoc signature、PKG unsigned，未執行 Developer ID signing、notarization 或 stapling。Gatekeeper rejection 是 local unsigned artifact 的預期結果，不得宣稱正式簽章或 notarization PASS。PyInstaller 僅有既有條件式、跨平台或 optional-module warnings；SDK alignment 是 informational；無 Build Error。
- Scope Boundary：Packaging Commit 未修改共用 JSX、Browser、Runtime Contract、macOS Adapter、Manifest、Pipeline State、Review Workspace、UI、`qrcode-demo`、Windows MSI、Auto Update 或 Upgrade／Uninstall Phase 範圍。
- Delivery Status：Jamie macOS Manual Validation PASS；尚未 Push；尚未建立 Tag／Release；亦未上傳 PKG。

## ?????Windows Photoshop 2026 WebP?PNG ?????????2026-07-30?

- Code Commit?`f37d37e13b0770acab0559dae318576c82458971`?`fix: guard WebP content with PNG extension`??
- Root Cause?Windows Photoshop 2026 ???? `.png`????? WebP?magic bytes `RIFF....WEBP`??????? `app.open()` ??? Crash?BEX64 / `0xc0000409`???? Crash ???? JSX????? per-item catch ???? Run Report?
- ?????`tools/photoshop/remove-background.jsx` ? `processItem()` ? `app.open(sourceFile)` ????? Guard ???????????????????????? per-item catch ?? `status: "error"`??????????
- ???????Browser ??????????? `background_removal_failed`?Review Workspace ??????????????????????????????macOS ? Windows ?? JSX ???
- Jamie Manual Validation PASS?Windows Photoshop 2026 ?? Crash???????????????????????????
- ?????? Browser?Runtime?Windows Adapter?Manifest?Pipeline State?Review Workspace?UI?Packaging?Version ? `qrcode-demo`?


此文件是給 ChatGPT、Claude、Codex 或其他 AI 接手本專案前閱讀的交接文件。它不是 README、Architecture 或 CHANGELOG 的替代品，而是協助 AI 在修改程式前快速理解目前穩定邊界與協作規則。

任何 AI 開始修改程式前，請先閱讀本文件，再搭配 README、Architecture、控制台開發指引、CHANGELOG 與 Photoshop Asset Pipeline 文件確認目前狀態。

## 1. 專案目的

本專案是 SPX AD 電子版位管理器，用於從 CSV 與素材資料夾產生多尺寸、多版型的 Banner / AD 視覺稿。

主要工作流程：

```text
CSV / Project State
  ↓
素材入口
  ├─ 自動去背匯入素材 → SPX Helper → Photoshop → Processed → 素材審核
  └─ 匯入素材資料夾（已去背透明 PNG；Direct Import）
  ↓
控制台分類與管理素材
  ↓
Canvas Render
  ↓
Preview / Thumbnail / PNG / ZIP
```

控制台角色：

- 管理 CSV jobs、素材、style、template、thumbnail、下載與暫存。
- 保存與恢復 Project State。
- 接收 Canvas 回傳的 layoutStates。
- 呼叫 Asset Pipeline、Review Workspace 與 Photoshop manifest export。

Template 系統：

- Template 保存排版結構、區域、尺寸、初始 layout 與 transform 預設。
- Style 保存背景、資訊圖與文字色。
- 使用者調整後的版面不寫回 Template，而是保存於 job 的 layoutStates。

Photoshop Pipeline 角色：

- Photoshop Pipeline 只負責素材處理。
- Photoshop Adapter 可依 manifest 批次輸出 processed assets。
- 非 Logo 素材由 Photoshop 開啟後，會先檢查實際影像是否已有有效透明背景；命中時只略過 Remove Background 動作，仍輸出 Processed PNG 與 success Run Report，並完整回到 Matching／Review 流程。不透明 PNG 不能因副檔名而略過，Logo 原有 copy 規則不變。
- Review Workspace 可檢視 processed assets 並標記 decision。
- Photoshop Pipeline 不直接控制 Canvas、不寫 layoutStates、不改 Render Engine。

AI Workflow 角色（已完成，macOS 與 Windows Development Validated；見下方 Current Status／Locked Completed Phases）：

- AI Workflow 是 Control Center 與 Photoshop Automation Runtime 之間的自動化 Orchestration 層。
- 使用者只需先自行開啟 Photoshop，匯入 CSV、選一次素材資料夾；Ready Check 通過後不需要再操作 Photoshop，也不需要理解 Manifest、Runtime、Processed Folder 等技術細節。
- 自動建立並送出 Manifest、鎖定 Control Center（Processing Mode）、輪詢狀態、自動寫回 Processed／ 並 Import、自動開啟既有 Review Workspace；Rerun 使用同一套資料流。
- 正式狀態流程為 Photoshop First Run → `FirstReview` →（有 Needs Rerun 時）Photoshop Rerun → `SecondReview` → `Completed`。Rerun 只能由 `FirstReview` 啟動；`SecondReview` 是最後一輪，不存在第三輪 Rerun；`Completed` 後不得重新開啟 Review Workspace 或重新去背。
- 失敗時提供對應復原流程（Ready Check 失敗、Execute 失敗、上傳失敗、Status Polling 失敗、寫入失敗、Matching 失敗、Review 開啟失敗），不假裝成功、不重跑已成功的部分。
- AI Workflow 不直接控制 Canvas、不寫 layoutStates、不改 Render Engine，不重新設計 Review Workspace UI、Navigator、Dynamic Inspector、Decision Area 或 Completion Screen。

Direct Import 角色：

- Header 的「匯入素材資料夾」是第二條獨立素材入口，不取代「自動去背匯入素材」與 Photoshop 流程。
- 僅接受已完成去背、四周透明的 PNG；資料夾結構與檔名規則必須和正式素材資料夾相同，並共用既有正式掃描與 Matching 規則。
- Direct Import 只要求 read permission，不啟動 SPX Helper、Photoshop 或 AI Workflow，不建立 `Processed`，不開啟 Review Workspace，也不進入 Needs Rerun／Rerun。
- 素材直接建立既有 `assetIndex`、`assetPipelineState`、`processedAssetIndex` 與 `approved` decision；只有 matched 且存在 runtime handle 的 record 可核准。
- Resolver 之後沿用既有 Asset Resolver、autoTrim、Shadow、Canvas、手動換圖、Job 切換、PNG 輸出、單張暫存與完整專案，不建立第二套 render 或 persistence 流程。

## 2. 目前完成度（Current Status）

目前最新既有 GitHub Release：

```text
v0.6.0
```

預計下一個 Git Tag／GitHub Release：`v0.6.2`（尚未建立）。

目前分支：

```text
main
```

已完成：

- Core Editor：控制台、Canvas preview、CSV jobs、素材帶入、下載 PNG / ZIP。
- CSV Import Compatibility：新版正式工單依 H3／O／I／J／K-L-M／P／Q／R／S mapping 匯入，J 非空 row 直接 skip；功能 Commit `42bc8d28949d3152216eff4369fddde6751f8515`。舊 H6 Placement／H7:H11 Style 與其他 legacy mapping 仍保留；Placement 只作為 Import Default，不鎖定。Browser Validation、legacy regression 與 Jamie Manual Validation PASS。
- Template System：Template 與 Style 分離，Template 作為排版結構來源。
- Asset Pipeline Phase 2A：assetPipeline state、assetKey、manifest export、processed folder import。
- Photoshop Adapter Phase 2B：Photoshop manifest runner、remove background prototype、run report。
- Review Workspace Phase 2C：processed assets 檢視與 `approved`／`needs_rerun`／`skipped` decision。
- Review Workspace UX Polish：Auto Next、Multi-pass Review、Review Progress Header、Smart Entry、Keyboard Shortcuts、Decision Guard、Remove Drag Tool。
- Batch ZIP：下載完整專案逐 Job 輸出同 basename 的 PNG／version 5 single-state JSON 配對；不再輸出單一 Project JSON 或素材子資料夾。
- Phase 2D-2C：Batch Approved Assets，Batch ZIP export 已使用 approved processed assets。
- Project State：single-state.json / project-state.json 的既有 schema 保留；目前下載完整專案只輸出逐 Job single-state JSON。
- Project State Phase：Completed。Project State v4 保存 Asset Pipeline metadata 與 Review decision，已達成可恢復工作區核心目標。
- Project Persistence：Project State v5 與 single-state restore 已完成。`匯入暫存` 為 JSON-only append：支援單檔／多檔，每份 JSON 必須只包含一個 Job；每批依完整檔名 Natural Sort 後 append，不覆蓋或重排既有 Job。Download Complete Project 將每個成功 Job 輸出為 PNG／single-state JSON 配對，每份 JSON 可由「匯入暫存」獨立還原，不需要另外保存素材資料夾或 processed folder。
- Multi-state Import：每個 imported Job 以 runtime-only `_importedRenderContext` 保存來源 JSON 的 Placement／Template／Style，`selectJob()` 會先套用合法 context，再沿用既有 `layoutState`／`layoutStates` 與 Canvas restore。普通 CSV Job 不會被回填此欄位，既有 CSV Workspace 行為維持不變。
- Imported Job Style persistence：Bug Fix Commit `f19364d2fe4aa8f8652c36abbb7f8f2a851765ae`（`fix: preserve imported job style selection`）。`selectStyle()` 更新並正規化 `job.styleId` 後，若存在 `_importedRenderContext`，必須同步其 `styleId`；否則 `selectJob()` 會在切回時用匯入快照的舊值覆寫目前 Style。本次只處理 Style，不得擴大解讀為 Placement／Template persistence、Render Context 或 Import schema 改版。Jamie Manual Validation PASS，普通 CSV Job 行為不變。
- Import Safety：raw／processed asset、pipeline identity 與 embedded export filename 在 commit 前執行 Collision Preflight；同 normalized filename、同 data URL 可共用，同名不同內容則整批拒絕。匯入採 Atomic Append，任何檔案失敗時不得留下部分 Job、asset、pipeline 或 active state；不得以 runtime alias、自動改名或 Job-scoped Asset 架構繞過衝突。
- Control Center UI Upgrade：Header 已簡化為一般使用者入口，隱藏 Photoshop / Manifest / Processed Folder 等技術術語，版位下拉只調整 display order。
- AI Workflow Single-pass Review：功能 Commit `8eefbb0924121f3a199c547186306c5eeb722a31`（`feat: finalize AI asset review workflow`）。Header 入口順序為匯入 CSV、匯入暫存、匯入素材資料夾、自動去背匯入素材；素材審核只在 `FirstReview`／`SecondReview` 顯示，Photoshop First Run／Rerun 實際執行時顯示「處理中（N／N）」，`Completed` 顯示不可點擊的綠色「AI 去背完成」。Review Workspace 第一輪提供核准／重新去背／之後手動換圖，第二輪只提供核准／之後手動換圖；`skipped` decision／state 不變。未完成時 Close／Esc 會被阻止；第二輪不得寫入 `needs_rerun` 或建立第三輪 Rerun；`Completed` 後不得 reopen Review。Manual Validation A1–E2 與 Code Review 全部 PASS。
- Direct Import：功能 Commit `d5a22c86f203d1b5c795d808b1f6eb700a9c13d4`（`feat: add direct transparent asset import`）。Header 新增「匯入素材資料夾」，供已完成去背、四周透明的 PNG 直接進入既有 Approved Asset Runtime；不啟動 SPX Helper／Photoshop／AI Workflow、不建立 Processed、不開啟 Review Workspace。後續共用 Asset Resolver、autoTrim、Shadow、Canvas、手動換圖、Job 切換與既有輸出／還原流程。未修改 `BNAssetResolver`、`BNAssetRenderPayload`、Review Workspace、Photoshop Automation、SPX Helper、`ai-workflow` 模組、Project State v5 schema 或 `qrcode-demo`。Jamie Manual Validation 全部 PASS。
- Thumbnail Boundary：左側 Job List 已移除縮圖 UI，且一般操作不再排程或生成只供該列表使用的 quickThumbnail／active thumbnail／hidden iframe thumbnail；Project State thumbnail 欄位與 import 相容仍保留，不得誤認為整套 Thumbnail 系統已刪除。功能 Commit `b67604b`，Browser Validation 與 Jamie Manual Validation PASS。下載單張暫存及目前下載完整專案內逐 Job single-state JSON 均不輸出 `jobs[].thumbnail`。
- Download Complete Project：功能 Commit `d16ffaa64d1bdae98bf76972de4077e0d2e92375`（`feat: export per-job state in project zip`）。ZIP 根目錄只包含每個成功 Job 同 basename 的 PNG／version 5 single-state JSON 配對；不再輸出單一 Project JSON，亦不建立 Assets、Processed、Thumbnail、Hidden、Manifest 或其他子資料夾。PNG／JSON 取自同一次 Canvas transaction；單一 Job 失敗不留下殘缺配對，完成或取消後恢復原 active Job。Browser Validation 與 Jamie Manual Validation PASS。
- Single-state export：Bug Fix Commit `2c7dca06146b414ec23f29df94d190d8d09d457d`（`fix: remove thumbnail from single state export`）。`exportSingleState()` 的 JSON 不含 `jobs[].thumbnail`，檔名與單張 PNG 使用相同 basename 並改為 `.json`；`assets.*[].dataUrl`、processed asset data、`layoutState`／`layoutStates`、手動換圖、Crop、Eraser、Shadow 及其他還原資料不變。只修改 single-state 最終輸出，未修改共用 serializer、Project State schema、匯入、完整專案、Batch 或單張 PNG。Browser Validation 與 Jamie Manual Validation PASS，Browser Console errors 0。
- Job List 鍵盤導航：功能 Commit `b6d2b8f41015d56f1fd207dcba1145b40ede96ca`（`feat: add keyboard job navigation`）。一般控制台以 `ArrowUp`／`ArrowDown` 依 `jobs` array 順序呼叫既有 `selectJob()`，首尾不循環；active Card 只調整 `el.jobList.scrollTop`。輸入控制項、Main Canvas iframe、Modal、Editor、Review Workspace、Crop／Eraser等模式均保留 guard；素材審核選單開啟時仍可導航，按鈕取得焦點時則由 button guard 阻止。原有 Escape 與其他快捷鍵不變。Browser Console errors 0，Browser Validation、`node --check`、`git diff --check` 與 Jamie Manual Validation PASS。不得擴大為快捷鍵系統或新增快捷鍵設定。
- LayoutState Restore：依 `placementId|templateId` 保存與恢復 transform。
- Product identity restore by filename：三商品 restore 使用 `id → filename → position`。
- Approved Asset Resolver：Main Canvas / Thumbnail / Batch 共用 `BNAssetResolver` 與 Render Context。
- 手動換圖 Commit 前驗證：Bug Fix Commit `8cb7c27c71d664ececb6b57487e921a3f0c44839`。Logo、Products、Person／Single Product 共用實際內容 Magic Number + decode 驗證，每檔完成既有 prepare 後才 Commit；replacement 使用大小寫及副檔名完全一致的完整檔名，empty slot addition 維持既有能力。失敗只顯示 Upload Box 下方的 DOM-only inline error，不更新 Canvas、Job、`_manualRenderState` 或 Asset Pipeline。不得擴大成 transaction framework、Project State、Canvas Contract、Resolver、Download／Import／Batch 或 Photoshop 變更。
- 手動換圖跨 Job 保留：Bug Fix Commit `4ff252f`。Products／Person／Single Product 同檔名手動換圖會寫入該 Job 的 runtime-only `_manualRenderState`；切回 Job 時先完成既有 Approved processed → original asset payload，再 overlay 手動 render source，最後照原順序套用 `layoutStates`。三商品 `applyProductsToCanvas()` 固定綁定 `job`／`loadSeq`／`frameWindow`，stale render 不得寫入 `_bnProducts` 或送 `bn-product-add`。Browser Validation 與 Jamie Manual Validation PASS；不得把此 state 擴大成 Project Persistence schema、source manager 或第二套 layout state。
- 1人＋1品 Accordion mode：UI Bug Fix。`handlePersonProductFiles()` 結尾必須以 `updateTemplateModeLabel('person_product')` 明確維持模式；若省略 mode，Plugin 的共用 accordion defaults 會以預設狀態覆寫並誤展開商品圖區域。修正只影響 accordion UI，未修改手動換圖、`_manualRenderState`、autoTrim／Shadow、Canvas、Approved Asset invalidation、Job restore 或三商品流程。初始載入、Person／Single Product 手動換圖、Job 切換與三商品版型均由 Jamie Manual Validation 確認 PASS。
- 1人＋1品 Person 垂直位置控制：Bug Fix Commit `f890e73d8372dd2736a7e2eac48486901aa0ca2e`。Person 採 Y-only drag，X 軸固定且不提供縮放、旋轉或 handles；Template 原始 top 是可上移的最上界。`personZone.dataset.bnPersonInitialTop` 僅是目前 Canvas 的 runtime-only Template 基準，不得寫入 Job、JSON 或 layout state schema。Person Reset 與手動換圖均回到該 top，並以既有 `_bnNotifyLayoutState()` 同步 Person `left`／`top`。`manualReplace` runtime flag 只能由使用者手動換 Person 的 `bn-person-add` 傳送；初始載入、Job restore 與一般 rebroadcast 不得帶入。`bn-reset-person-position` 只能重設 Person `top`，不得修改 source、尺寸、比例、left 或其他 transform；Single Product reset、autoTrim、Render Context 與 Download 均維持不變。
- Upload Panel stale hint rendering：UI Bug Fix Commit `e44f65879e3140ba87ecb4c49f5171d291d5e98d`。Products／1人＋1品提示文字容器移除後，`updateMutualExclusion()` 的舊 `nextElementSibling` lookup 曾分別命中 `#bn-prod-list` 與 Reset button，令 `textContent` 覆寫商品排序 UI 與「恢復預設位置」文字。修正只刪除失效的 `prodHint`／`ppHint` lookup、文字與顏色寫入；商品排序、角色判斷、Upload、Reset、雙向互斥與 Architecture 均不變。Browser Validation 與 Jamie Manual Validation PASS；不得重新加入依 sibling 位置推定提示容器的寫入。
- Review Workspace Skip Decision：功能 Commit `c2151987fae163d6e1c8af7f660f2823908846ca`（`feat: add skipped review decision`）新增 `skipped`；後續 Commit `8eefbb0924121f3a199c547186306c5eeb722a31` 將顯示名稱由「略過」改為「之後手動換圖」，decision／state 與既有行為不變。第一輪按鈕為核准／重新去背／之後手動換圖；第二輪為核准／之後手動換圖。Undo Last Decision 已從 Detail、Completion Screen 與 runtime restore flow 完整移除。`skipped` 是目前 Project 的 Terminal State，保留 Auto Next，不進 Needs Rerun、第二輪 Review 或任何 Photoshop Manifest；Project State v5 JSON 匯出／匯入保留 `status` 與 `review.decision`，手動換圖不得將其重設為 `pending`。新 CSV 會建立全新 Pipeline State，不沿用舊 Project 的 skipped。
- Review Workspace Original Fallback：Bug Fix Commit `c21c79e5e762598a35d6368fff5013ffd6ee21df`（`fix: show original for failed review assets`）。`renderDetail()` 不再讓 Processed resolver 失敗連帶阻止已成功取得的 Original 建立 Editor；`createSession()` 在有 Processed 時仍預設顯示 Processed，沒有可用 Processed 時則直接以 Original 作為初始來源。Original resolver 失敗維持既有錯誤處理，`loadSeq`／disposed 防競態、Original／Processed 切換、Session 資料結構、Navigator、Decision、Crop、Eraser 均未修改。未新增 cache、timeout、retry，也未修改 AI Workflow、Photoshop、Helper、Pipeline 或其他模組。Jamie Manual Validation PASS。
- Photoshop Automation：完成 SPX AD Runtime（`tools/photoshop-automation/spx_ad_runtime.py`，Python stdlib-only）、Platform Adapter Architecture、macOS Adapter（AppleScript／osascript，以 bundle id `com.adobe.Photoshop` 判斷 Ready，不依賴易變動的 process 名稱）與 Windows Adapter（pywin32／`win32com.client`，已完成實作與 Windows 實機驗證，見下方 Validation Status）。Ready / Execution / Status / Results Contract 已定案並實作，Runtime Workspace 隱藏、自動管理、具備 Pending Execution Timeout 與 stale Workspace 清理。
- Photoshop Existing Transparency Skip：功能 Commit `af30a4106b82e5661ae72d768f6af1141ad632fb`（`feat: skip background removal for existing transparency`）。非 Logo 素材在 `app.open(sourceFile)` 後使用 Photoshop 原生 transparency selection、暫存 Alpha Channel 與 histogram 檢查有效透明背景；命中時 Run Report 為 `attempted: false`、`removed: false`、`method: "existingTransparency"`，但仍 Save PNG、回報 success 並完成 Runtime Result、Browser Fetch、`Processed/` 寫入、Matching 與 Review Workspace。判斷不成立或失敗時仍走既有 Remove Background／Select Subject fallback；JPG、不透明 PNG、Logo 與 failure contract 不變。Jamie Manual Validation PASS，Runtime Contract 60/60 PASS。只修改 `tools/photoshop/remove-background.jsx`；未修改 Browser、Runtime、Adapters、Manifest、Review、Resolver、Download、Import／Export 或 Render Context。正式交付版本現為 SPX Helper `0.6.2`，Local PKG `SPX Helper-0.6.2.pkg` 包含此邏輯與後續 `f37d37e` WebP／PNG mismatch Guard。
- AI Workflow：完成 Ready Check、Manifest Send + Processing Mode、Status Polling + Auto Import、Auto Open Review Workspace、Rerun Workflow、Error / Recovery Hardening。macOS Development End-to-End Manual Validation 全數 18 項 PASS（見下方 Validation Status）；Windows Development Validation 與 Jamie Manual Validation 亦已 PASS。
- SPX Helper Core：完成正式 localhost 邊界（`127.0.0.1:8901`）、正式 GitHub Pages Origin Validation、CORS／OPTIONS、固定 port 單一實例邊界與既有 RuntimeCore Integration，功能 Commit `9a71794`。macOS／Windows Jamie Manual Validation 已完成；其外層 Product Host lifecycle 已由下列 Phase 1 Foundation 完成。
- SPX Helper Runtime Productization — Phase 1 Foundation：完成正式 Product Host、Running／Working／Attention、單一 Helper Instance、固定 Tray／Menu Bar、Open SPX BN Generator、About、Version、Restart 與 Quit，功能 Commit `51c4828`（`feat: add SPX Helper product foundation`）。Browser／Platform Validation 與 Jamie Manual Validation 均 PASS。Phase 1 未修改 SPX Helper Core、Runtime Contract、Browser API 或 Frontend；Windows Installer／Startup 與 macOS Packaging 已分別由 Phase 2、Phase 3 完成。
- SPX Helper Runtime Productization — Phase 2 Windows Packaging：完成 PyInstaller executable bundle 與 WiX Toolset SDK 5.0.2 per-machine MSI，包含 Fresh Install、安裝後立即啟動、Login Startup、Start Menu、Apps & Features 與 Windows validation，功能 Commit `9240504`（`feat: add Phase 2 Windows packaging`）。Windows Packaging configuration、Product Foundation 與 Jamie Manual Validation 均 PASS；正式流程 GitHub Pages → SPX Helper → Photoshop → Processed PNG 已於 Windows 實機完成。未修改 Helper Core、Runtime Contract、Browser API、Frontend 或 Photoshop Automation。
- SPX Helper Runtime Productization — Phase 3 macOS Packaging：**Completed**。功能 Commit `ee55dd527a00361f1155ba45713ff2ce3957b06c`（`feat: add Phase 3 macOS packaging`）建立 PyInstaller `SPX Helper.app` 與正式 macOS PKG pipeline；Packaging Commit `3a8e925e773338491abb03b3c6cc7fdd60a0994f`（`chore: package macOS Helper 0.6.2`）將 Product Host、App bundle、PKG metadata、輸出檔名與 validators 同步為 `0.6.2`。Local PKG 為 `SPX Helper-0.6.2.pkg`；Build／Artifact Validation 與 Jamie 安裝／Manual Validation PASS。Bundle ID、Package ID、LaunchAgent、安裝路徑與 upgrade behavior 不變。Developer ID Application／Installer signing 與 Apple Notarization 因缺少有效 identities／credentials 仍未驗證，不得宣稱 PASS。尚未 Push；尚未建立 `v0.6.2` Tag／Release；亦未上傳 PKG。
- Phase 3 macOS Packaging Bug Fix：Code Commit `781df79c232a9644cc0bd69653e390ef70d12964`（`fix: launch macOS helper through LaunchAgent`）。Root Cause 是 PKG `postinstall` 直接以 `/usr/bin/open` 啟動 Helper，令 Python `tempfile` cache PackageKit 的短生命週期 `PKInstallSandbox` temp path；Installer 清除 sandbox 後，`POST /execute` 於 `_create_workspace()`／`tempfile.mkdtemp()` 拋出 `FileNotFoundError` 並回傳 HTTP 400 `manifest_invalid`。修正後由既有 LaunchAgent bootstrap + 非強制 `kickstart` 啟動，不使用 `kickstart -k`，`RunAtLoad = true`、無 `KeepAlive`、Quit 與 Login Startup 行為不變。Clean Install 後 environment 不含 installer variables，正式 GitHub Pages → Helper → Photoshop → Processed PNG 與 Jamie Manual Validation 均 PASS。未修改 Windows Packaging 或任何 Helper Core／Runtime／Browser／Photoshop scope。
- QR Code：完成 Coding、Browser Validation 與 Jamie Manual Validation，功能 Commit `79de045`、相容更新 Commit `42bc8d28949d3152216eff4369fddde6751f8515`、Tag `v0.5.2`。新版取 S 欄第一個 exact `縮短網址`，legacy exact `QRcode` 保留；四個尺寸 Locked Visual Baseline 與手動修改流程不變。詳見下方「QR Code」章節與 `docs/Architecture.md`。

## Locked Completed Phases

以下 Phase 已正式完成，除非修正 Bug、使用者要求或 Architecture 明確改版，不得重新 Proposal、重新設計、重新命名或推翻既有架構。

Completed：

- CSV
- Photoshop Pipeline
- Review Workspace
- Approved Asset Resolver
- Main Canvas & Thumbnail use processed asset
- Batch Approved Assets
- Render Context
- Master + Style
- Project State
- Smart Layout Propagation
- Review Workspace（Crop / Eraser）
- Photoshop Rerun Automation
- Review Workspace UX Polish
- Project Persistence
- UI Upgrade（Control Center UI Upgrade + Review Workspace UI Upgrade）
- Photoshop Automation（Runtime／Platform Adapter／macOS Adapter／Windows Adapter；macOS 與 Windows Development Validated）
- AI Workflow（Control Center Orchestration；macOS Development Manual Validation 18/18 PASS）
- Render Context & Export Workflow（Batch Render 輸出 placement／template 統一改用控制台目前選擇的 `activePlacement`／`activeTemplate`，並修正對應 layoutKey 計算；功能 Commit `2ac6546`、Tag `v0.5.1`。注意命名：此 Phase 與 Phase 2D-2B-2 已完成的「Render Context」（Thumbnail 共用 Render Context 概念）是兩個不同、皆已完成的項目，不得混用。）
- QR Code（新版第一個 exact `縮短網址`／legacy exact `QRcode` URL 自動產生，可於控制台右側欄手動修改，四個尺寸皆有 Locked Visual Baseline 固定座標；功能 Commit `79de045`、相容更新 Commit `42bc8d28949d3152216eff4369fddde6751f8515`、Tag `v0.5.2`）
- SPX Helper Core（正式 localhost 邊界、Origin / CORS、單一實例邊界與既有 RuntimeCore Integration；功能 Commit `9a71794`；完整 Production Deployment lifecycle 不在此完成範圍）
- SPX Helper Runtime Productization — Phase 1 Foundation（Product Host、Running / Working / Attention、單一 Helper Instance、Tray / Menu Bar、Quit、Restart；功能 Commit `51c4828`）
- SPX Helper Runtime Productization — Phase 2 Windows Packaging（PyInstaller、WiX Toolset SDK 5.0.2 MSI、Fresh Install、Startup、Start Menu、Apps & Features、Windows Validation；功能 Commit `9240504`）
- SPX Helper Runtime Productization — Phase 3 macOS Packaging（PyInstaller `SPX Helper.app`、macOS PKG、Applications、LaunchAgent、Login Startup、Menu Bar、macOS Validation；功能 Commit `ee55dd527a00361f1155ba45713ff2ce3957b06c`；Developer ID／Notarization 為 Credential-dependent validation）

目前 Active Phase：

```text
Phase 4 — Update + Uninstall（Next；Not Started）
```

Photoshop Automation、AI Workflow、Render Context & Export Workflow、QR Code、SPX Helper Core，以及 Runtime Productization Phase 1 Foundation、Phase 2 Windows Packaging、Phase 3 macOS Packaging 均已完成。Phase 3 功能 Commit 為 `ee55dd527a00361f1155ba45713ff2ce3957b06c`，0.6.2 Packaging Commit 為 `3a8e925e773338491abb03b3c6cc7fdd60a0994f`；Product Host version 現為 `0.6.2`，Local 交付檔為 `SPX Helper-0.6.2.pkg`。目前最新既有 Release 為 `v0.6.0`，預計新 Tag／Release 為 `v0.6.2`，尚未建立。Photoshop 2026、WebP／PNG mismatch isolation、後續素材 continuation、Processed PNG／report／Matching／Review 與 Packaging Manual Validation 均 PASS；Bundle ID、Package ID 與 LaunchAgent 不變。尚未 Push，亦未上傳 PKG。下一步是 **Phase 4 — Update + Uninstall（Not Started）**；Phase 5 Final Validation 尚未開始。Developer ID／Notarization 仍未驗證。

### Phase 3 macOS Packaging Validation Status

- 正式產品資訊：Product Name `SPX Helper`、Bundle Identifier `com.spxad.helper`、Package Identifier `com.spxad.helper.pkg`、Product Version `0.6.2`、安裝位置 `/Applications/SPX Helper.app`、Local PKG `SPX Helper-0.6.2.pkg`。
- Login Startup：`/Library/LaunchAgents/com.spxad.helper.plist`，`RunAtLoad = true`，不使用 `KeepAlive`；Quit 後不在同一登入 Session 自動重啟。
- Static／Build／Install Validation：macOS static packaging validation、PyInstaller App build、structural codesign verification、component plist、`pkgbuild`、`productbuild`、PKG expansion／metadata／payload validation 與 Product Host lifecycle regression 29 項全部 PASS。
- Jamie Manual Validation：安裝、LaunchAgent、Package Receipt `0.6.2`、Menu Bar、Version `0.6.2`、無 Dock Icon、無 Terminal Window、`/ready`、Photoshop 2026 去背、WebP／PNG mismatch isolation、後續素材 continuation、Processed PNG／report／Matching／Review 全部 PASS。
- Artifact Integrity：PKG SHA-256 為 `32b55924db02074c35292a03edd564f3b98032e74565e4f1f310c8fbe50dd596`。Repository、App bundle 與 PKG payload 的 `remove-background.jsx` byte-for-byte 一致，共同 SHA-256 為 `796680519c488f53587d385a06785d3aac6059e4530953c598ec6e56ee8e89a7`。
- 安裝完成啟動 Bug Fix：Commit `781df79c232a9644cc0bd69653e390ef70d12964` 移除 `postinstall` 的 `/usr/bin/open`，改由 GUI user domain 的 LaunchAgent job `kickstart`。Clean Install 後 LaunchAgent 為 running、Helper process／listener 各一、`/ready` 200；Helper 使用存在的正常使用者 `TMPDIR`，不含 `PKInstallSandbox`、`INSTALLER_TEMP`、`INSTALLER_PAYLOAD_DIR`、`SCRIPT_NAME=postinstall` 或 installer `PWD`。Jamie 以 5 筆工單、22 個素材重新完成正式去背流程並產生 Processed PNG，結果 PASS。
- PKG relocation 修正：初次 Fresh Install 發現 PackageKit 將 App relocation 回 build staging；根因為 bundle relocation。component plist 改為 `RootRelativeBundlePath = Applications/SPX Helper.app` 與 `BundleIsRelocatable = false`，並在 staging App 保留的情況下重新驗證。最終 App 正確安裝至 `/Applications/SPX Helper.app`，relocation 不再發生，Fresh Install PASS。
- Credential-dependent validation：本機沒有有效 Developer ID Application／Installer identity；App 為 ad-hoc signature，PKG unsigned，未執行 Developer ID signing、notarization 或 stapling。Gatekeeper rejection 是 local unsigned artifact 的預期結果，不得寫成正式簽署或 Notarization PASS。
- Warning Summary：PyInstaller 只有既有條件式、跨平台或 optional-module warnings；SDK alignment 訊息為 informational；無 Build Error，未影響 App、PKG 或 Product Host regression。
- Scope Boundary：0.6.2 Packaging Commit 未修改共用 JSX、SPX Helper Core、Runtime Contract、macOS Adapter、HTTP／Browser API、Manifest、Pipeline State、Review Workspace、UI、`qrcode-demo`、Windows MSI、Auto Update 或 Upgrade／Uninstall Phase 範圍。

## AI Workflow / Photoshop Automation Validation Status

本節記錄目前的驗證範圍，避免與「Completed = 已通過完整驗收」混淆。

- **Unit Validation**：Runtime（`spx_ad_runtime.py`）、macOS Adapter、Windows Adapter、各 `js/ai-workflow-*.js` 模組、Review Workspace 修正，皆有對應的自動化單元測試（Node.js / Python，含真實模組整合測試），已於 Coding 過程中執行並全數 PASS。
- **Integration Validation**：Ready Check → Manifest → Execute → Status Polling → Auto Import → Auto Open Review、Rerun Workflow、Error / Recovery 各分支，皆以真實模組（非純 mock）串接驗證，已於 Coding 過程中執行並全數 PASS。
- **macOS Development Manual Validation（Jamie 實機驗收，Photoshop 2025）**：18 項全數 PASS。

  | Stage | 項目 | 結果 |
  |---|---|---|
  | 1 | Environment Validation | PASS |
  | 1 | Ready Check | PASS |
  | 1 | Photoshop 2025 實機辨識 | PASS |
  | 2 | First Run Happy Path | PASS |
  | 2 | Processing Notice（完整四行提示） | PASS |
  | 2 | Processed/ 寫入 | PASS |
  | 2 | basename + .png 命名 | PASS |
  | 2 | Auto Import | PASS |
  | 2 | Auto Open Review Workspace | PASS |
  | 2 | Review 圖片顯示 | PASS |
  | 3 | Rerun Happy Path | PASS |
  | 3 | Rerun Processing Notice | PASS |
  | 3 | 自動進入「待重新去背」 | PASS |
  | 3 | 自動顯示下一張素材 | PASS |
  | 3 | 不 Auto Approve | PASS |
  | 4 | Photoshop 未開啟 Recovery | PASS |
  | 4 | Photoshop 處理中關閉 Recovery | PASS |
  | 4 | Recovery 後重新處理與圖片恢復 | PASS |

  此驗證範圍明確限定為 **Development Validation**（本機 Development Runtime + 本機 Control Center，非 Production 打包版本）。已驗證 Photoshop 版本：**Photoshop 2025**。其他 Photoshop 版本尚未驗證，不得宣稱「不限版本」。

- **Windows Development Validation（Photoshop 2025）**：**PASS**。Jamie Manual Validation：**PASS**。Runtime 以 UTF-8 讀取共用 `remove-background.jsx`，以 `json.dumps()` 注入三個路徑參數，透過 `app.DoJavaScript(full_script)` 執行，並成功產生 `photoshop-run-report.json` 與 Processed PNG。`DoJavaScriptFile()` 已實機驗證失敗，不再採用。此驗證不包含 Production Launcher／PyInstaller／Cloud Deployment。

- **SPX Helper Manual Validation**：macOS 完成 Helper 啟動、Browser 通訊、Ready、Execute、`photoshop-run-report.json`、Processed PNG 與 Helper 重啟後再次 Execute，全部 PASS。Windows 完成 Helper 啟動、Browser 通訊、Ready、Execute、RuntimeCore、Windows Adapter、Runtime Contract 與 `photoshop-run-report.json`，全部 PASS。Windows 該次筆電的 Remove Background／Select Subject 失敗已定位於 Photoshop API 執行階段，非 Helper、RuntimeCore、Windows Adapter 或共用 JSX regression，另案處理。

- **SPX Helper Product Foundation Validation**：Browser／Platform Validation 與 Jamie Manual Validation 均 **PASS**。macOS Menu Bar、Running → Working → Running、正式 GitHub Pages、About、Version `0.5.4`、Working 警告、Restart、Quit 與既有 Photoshop Happy Path 全數通過。Restart 前 PID `6818`、Restart 後 PID `9905`，舊 Process 已停止，且只保留一個產品 Process 與一個 `127.0.0.1:8901` listener。

- **SPX Helper Phase 2 Windows Packaging Validation**：**PASS**。PyInstaller EXE、WiX Toolset SDK 5.0.2 MSI Build、MSI Install、背景常駐、System Tray、Running 狀態、正式 GitHub Pages → installed Helper → Photoshop → Processed PNG 全數通過。WiX v7 因 OSMF 不符合本專案不需額外付費的 Packaging 要求而未採用。

- **Known Issue — Windows Dialog 關閉事件異常**：Windows Information Dialog（Version／About）的 OK、Esc、X 無法完成關閉；同一 Windows 環境的 Installer Dialog 亦出現相同行為。目前不認定為 Packaging regression，不影響 Runtime、Browser API、Photoshop Automation 或正式去背流程，另案處理。未驗證的 MessageBox daemon-thread 修改已撤回，不包含於 Phase 2 Code Commit。


## Formal Development SOP

以下流程適用所有後續 Phase，不只單一特定 Phase：

```text
Product Proposal（ChatGPT）
↓
Proposal Freeze
↓
Proposal Audit（Codex / Claude）
↓
Proposal Revision（ChatGPT）
↓
Implementation Proposal（Codex）
↓
Coding（Codex）
↓
Browser Validation（Codex）
↓
Jamie Manual Validation
↓
Code Commit
↓
Documentation Update
↓
Documentation Validation
↓
Docs Commit
↓
Git Tag
↓
Next Phase / Next Branch / New ChatGPT Conversation
```

Proposal Audit 不是 Coding。Audit 階段只做技術可行性、Architecture / State Boundary、Locked Completed Phases 影響、Scope creep，以及 edge cases / Browser Validation risk 檢查。

在 Proposal Freeze 前，不得進入 Implementation Proposal。在 Proposal Audit PASS 或 Proposal Revision 完成前，不得 Coding。

角色分工：

- ChatGPT：Product Proposal、UX、Workflow、Information Architecture、Proposal Revision。
- Codex / Claude：Proposal Audit、Implementation Proposal、Coding、Browser Validation。
- Jamie：產品決策、Manual Validation、是否進入 commit / tag。

Browser Validation（Codex / Claude）不得只回覆 `PASS`。Report 至少必須包含 Test Environment、Test Scope、Test Cases（操作步驟 / 預期結果 / 實際結果 / PASS 或 FAIL）、Regression Validation、Known Issues 與 Final Result。若沒有已知問題，必須明確寫 `No Known Issues`。

Codex / Claude 不得要求 Jamie 協助完成 Browser Validation。Browser Validation 完成並提交 Report 後，才能交由 Jamie Manual Validation。

Jamie Manual Validation 是產品驗收，不是 Browser Validation。Jamie 驗收需回覆驗收項目、PASS / FAIL；若 FAIL，需描述 Issue 與重現方式。Jamie Manual Validation PASS 後，才能進入 Code Commit。

若 Proposal Audit 發現會影響 Locked Completed Phases，必須停止並回報，不得自行修改。


Before proposing any implementation：

AI 必須先確認：

1. 是否屬於目前 Active Phase。
2. 是否會修改 Locked Completed Phases。
3. 是否超出目前 Proposal 範圍。

若會影響 Locked Completed Phases：

- 停止 Proposal。
- 先向使用者說明原因。

## 3. 專案架構

主要入口與模組責任：

- `index.html`：控制台主入口，載入控制台 UI 與 app scripts。
- `src/app.js`：控制台 orchestration，管理 jobs、Project State、素材、thumbnail、download、pipeline UI 事件。
- `templates/`：Template 與 Style JSON，保存排版結構與視覺樣式。
- `js/layout-runtime.js`：Canvas runtime，負責素材 DOM、transform、layoutState collect / apply、capture。
- `js/asset-pipeline-state.js`：Asset Pipeline runtime state、assetKey、processed import、review decision。
- `js/asset-review-workspace.js`：Review Workspace modal，檢視 original / processed 並標記 decision。
- `tools/photoshop/`：Photoshop Adapter、AppleScript runner、ExtendScript、manifest contract test 與去背 prototype。
- `docs/`：專案架構、操作規格、開發規則、Pipeline 文件、CHANGELOG 與 AI handoff。

詳細架構請閱讀 `docs/Architecture.md`。本文件只保留 AI 接手需要的高層脈絡與邊界提醒。

## 4. State Boundary（非常重要）

State Boundary 是本專案最重要的穩定性規則。新增功能前，必須先確認不會跨界污染既有 state。

### Asset Pipeline

Asset Pipeline 只管理素材生命週期：

- original asset
- processed asset metadata
- review decision
- future approved asset mapping

Asset Pipeline 不管理 Canvas transform，不寫 layoutStates。

### Review Workspace

Review Workspace 只管理 processed result review decision：

- `approved`
- `needs_rerun`
- `skipped`

`skipped` 的正式 UI 名稱是「之後手動換圖」；它是目前 Project 的 Terminal State，視為 Review 已完成，不加入 Needs Rerun、不出現在第二輪 Review，也不進入任何 Photoshop Manifest。Project State v5 不新增 Object、Flag 或 version，只保存既有 record 內的 `status: "skipped"` 與 `review.decision: "skipped"`；匯出／匯入後維持終態。手動換圖保留這兩個值，不得重設為 `pending`；新 CSV 會建立全新 Project，不沿用舊 skipped。

Review Workspace 不接 Canvas、不改 Asset Payload、不寫 layoutStates、不觸發 Batch Render。Legacy `rejected` Project State 匯入時會 migration 為 `needs_rerun`。`background_removal_failed` 仍只代表 Photoshop 系統處理失敗，不是使用者 Skip。

### Photoshop Adapter

Photoshop Adapter 只讀 manifest 與原始素材，輸出 processed assets 與 run report。

Photoshop Adapter 不能：

- 讀寫 Project State
- 讀寫 layoutStates
- 操作 Canvas
- 決定 thumbnail 或 batch render 行為

### Canvas

Canvas 只負責 render、transform interaction、layoutState collect / apply 與 capture。

Canvas 不應理解 Photoshop 執行細節，也不應直接讀 processed folder 或 FileSystemHandle。

### layoutStates

layoutStates 只保存版面資訊：

- product / singleProduct 的位置
- 大小
- 旋轉
- zIndex / order
- per `placementId|templateId`

layoutStates 不保存 Photoshop job、review decision 或 processed asset runtime cache。

### Thumbnail

Thumbnail 是 render projection。

Thumbnail 可以讀指定 job 的素材、template、style、layoutStates，但不可污染或回寫 layoutStates。

左側 Job List 不顯示 thumbnail、placeholder、loading shimmer 或 thumbnail 內 validation dot，一般操作也不再執行只服務該列表的 Quick Thumbnail、Active Job Thumbnail capture、Hidden iframe Thumbnail Queue 或 Thumbnail DOM 更新。缺少素材的 validation panel 仍保留。完整專案／Batch 的正式 PNG thumbnail、Project State thumbnail 欄位與 import 相容仍是既有流程；下載單張暫存已停止 on-demand thumbnail capture，且 JSON 不再包含 `jobs[].thumbnail`，但真正的暫存與還原資料完整保留。鍵盤上下鍵切換 Job 已由獨立功能 Commit `b6d2b8f` 完成，並不依賴 Thumbnail 系統。

### Batch Render

Batch Render 讀取：

- 每筆 render job 自己的文字。
- 每筆 render job 自己的素材。
- 每筆 render job 自己的 approved processed assets。
- 每筆 render job 自己的 `styleId`（Style 不受 `activePlacement`／`activeTemplate` 影響）。
- 每筆 render job 自己的 `layoutStates` map。
- 控制台目前選擇的 `activePlacement`／`activeTemplate`，作為本次整批共用的輸出 placement／template（不讀各工單自己保存、可能已過期的 `job.placementId`／`job.template`）。
- 以 `activePlacement`／`activeTemplate` 計算的 layoutKey，從每筆 job 自己的 `layoutStates` 讀取對應的 layoutState。

（Bug Fix，2026-07-12，見 `docs/CHANGELOG.md`：下載完整專案 PNG 尺寸與 Project State / layoutState 不一致的修正；產品規格為一次生成器工作流程只有一種輸出尺寸，批次內所有工單共用控制台最後選擇的輸出 placement／template。）

Batch ZIP export 已使用 approved processed assets。Main Canvas / Thumbnail / Batch 共用 `BNAssetResolver` 與 Render Context。

Batch Render 是 read-only projection，不是 state owner。Batch 不可回寫 `layoutStates`、不可修改 Project State schema、不可覆蓋使用者 layoutState、不可因 iframe 重建改變商品身份，也不可修改 Main Canvas / Thumbnail 穩定邏輯。Batch 不得把 active job 的內容、素材或 transform 當成其他工單的來源；只有專案共用的 `activePlacement`／`activeTemplate` 可以作為整批輸出 placement／template。

三商品身份 restore 必須依：

```text
id
↓
filename
↓
position（最後 fallback）
```

### Project State

Project State 保存可恢復工作區所需資料。

Project State v4 可保存 Asset Pipeline metadata 與 Review decision，並已達成可恢復工作區核心目標，但不可保存 processed image dataUrl、FileSystemHandle、object URL、processedAssetIndex 或 runtime cache。FileSystemHandle、object URL、runtime image index、processed folder runtime cache 都只能存在 runtime。

匯入 v4 後若尚未重新 Import Processed Folder，approved processed asset 必須 fallback original；重新 Import Processed Folder 後，Main Canvas 可恢復 approved processed assets。Thumbnail refresh UX 為 Backlog，不阻擋下一階段。

### runtime cache

runtime cache 可用於目前 session 顯示或加速，但不可寫入 project-state。

例如：

- processed folder file handles
- object URLs
- hidden iframe runtime state
- thumbnail queue transient state

## Implementation Guardrails

### Preserve Existing State

若需求只是更新素材來源（例如 approved processed image）：

優先更新既有 Canvas DOM 的圖片來源（`img.src`）。

不要：

- 重建 Product DOM
- 重新 `applyProductsToCanvas()`
- 重新依 template 排版
- 重跑 template fit
- 重設 transform

所有圖片來源更新都應 Preserve：

- layoutState
- width / height
- position
- rotation
- zIndex
- filename identity

原則：

```text
Preserve Existing State > Rebuild DOM
```

若需要跨越此 Boundary，必須先提出 Proposal，不可直接修改。

### Minimal Change Principle

若需求可以透過局部更新完成，不得改用重建整個模組、DOM 或 Render Flow 的方式實作。

## 5. 開發原則（Development Rules）

- 小步修改，每次只處理一個明確問題。
- 一次只改一個功能，不把不同 Phase 混在同一輪。
- 不做大規模重構，除非使用者明確同意。
- 不修改已穩定功能，除非該功能就是本輪修正目標。
- 保持低耦合：Pipeline、Canvas、Project State、Thumbnail、Batch Render 分層清楚。
- 完成後更新 CHANGELOG。
- 重大版本或穩定節點才建立 Git Tag。
- 每完成一個功能先驗證，再進下一階段。
- 發現需要跨 Phase 修改時，先停止並回報原因。
- 優先保護 Main Canvas、layoutStates、Batch ZIP、Project State 匯入 / 匯出。

## 6. Git Version History

```text
v0.2-pipeline-contract
```

Initial Photoshop Pipeline Contract。建立 Asset Pipeline / Photoshop manifest 的基本契約，確認 manifest 不包含 layoutStates、transform、thumbnail 或 Canvas coordinates。

```text
v0.3.0
```

Photoshop Remove Background Prototype。Photoshop Adapter 可依 manifest 批次處理 product / person / singleProduct 去背，logo 複製輸出，processed folder 可匯入。

```text
v0.3.1
```

Batch product layout restore by filename。修正 Batch Render iframe 重建後三商品身份對應錯誤，三商品 restore 改為 `id → filename → position`，Batch PNG 與 Project State restore 與主 Canvas 一致。

```text
v0.3.4
```

Phase 2D-2C Batch Approved Assets。Batch ZIP export 使用 approved processed assets；Main Canvas / Thumbnail / Batch 共用 `BNAssetResolver` 與 Render Context；Batch 維持 read-only projection，不修改 `layoutStates` schema、Project State schema 或 Photoshop Pipeline。

```text
v0.4.1
```

Photoshop Rerun Automation。完成 Needs Rerun Collection、`photoshop-rerun-manifest.json`、Latest Processed overwrite 與 Review return loop；Import Processed Folder 後回到 Review Workspace，不直接更新 Main Canvas / Thumbnail / Batch。

```text
v0.4.2
```

Review Workspace UX Polish。完成 Auto Next、Multi-pass Review、Review Progress Header、Smart Entry、Keyboard Shortcuts、Decision Guard 與 Remove Drag Tool；Review Workspace UX Polish 已列入 Locked Completed Phases。

```text
v0.4.3
```

Project Persistence。完成 Project State v5、Persistence Layer、single-state processed image restore 與既有 project.zip restore 相容；Download Complete Project 現輸出逐 Job PNG／single-state JSON 配對，latest processed image 可隨各 Job JSON 恢復。

```text
v0.4.4
```

Control Center UI Upgrade。控制台 Header 固定一般使用者入口順序為匯入CSV、匯入暫存、匯入素材資料夾、自動去背匯入素材；一般 UI 隱藏 Manifest / Runtime / Processed Folder 等技術術語。素材審核入口初始隱藏，只在 `FirstReview`／`SecondReview` 顯示；Photoshop 實際執行時顯示處理中，`Completed` 顯示「AI 去背完成」。中央版位下拉僅調整 display order，不修改 placementId、templateId、layoutState key 或 schema。

```text
v0.4.5
```

Review Workspace UI Upgrade。Navigator Information Architecture 簡化為檔名、Review Status、Dirty Status，移除 Role / Job ID / Slot / Asset Key / Processed Filename / Mode 等技術 Metadata；Review Summary 與 Filter（全部素材／待重新去背／去背失敗）位於 Navigator 上方；Workspace Layout 預設 Navigator + Workspace，Inspector 預設收合，選取裁切或橡皮擦時展開 Dynamic Inspector，儲存或取消後收合；Header 僅保留素材審閱／關閉。Review Decision Undo 已移除；第一輪 Decision Area 為核准／重新去背／之後手動換圖，第二輪為核准／之後手動換圖。未完成時 Close／Esc 受 guard，`Completed` 後不得重新開啟 Review Workspace。未修改 Crop / Eraser Core Logic、Undo Stack、Save Runtime Processed Asset Flow 或 Photoshop Runtime。

Current behavior superseding the v0.4.5 decision controls：Commit `c2151987fae163d6e1c8af7f660f2823908846ca` 已將第三顆按鈕改為「略過」並完整移除 Review Decision Undo；目前正式 decisions 為 `approved`／`needs_rerun`／`skipped`。此更新不改 Navigator、Dynamic Inspector、Crop／Eraser undo stack、Completion Screen 架構或 Photoshop Runtime。

Current behavior superseding the「略過」label and repeatable rerun flow：Commit `8eefbb0924121f3a199c547186306c5eeb722a31` 將 `skipped` 的正式 UI 名稱改為「之後手動換圖」，不改 decision／state。第一輪顯示核准／重新去背／之後手動換圖；第二輪只顯示核准／之後手動換圖，`R` 與所有 decision 入口均不得在第二輪寫入 `needs_rerun`。未完成素材審核時 Close／Esc 必須阻止關閉；完成後進入 `Completed`，不得 reopen Review Workspace。


## Smart Layout Propagation

Status：Completed。

Smart Layout Propagation 已完成並列入 Locked Completed Phases。每個 Job 擁有自己的 runtime-only Master Layout；Propagation 完成後只建立 target size 自己的 `layoutState`，各尺寸永久獨立。Master Layout 不寫入 Project State、不寫入 `layoutStates`、不 Export、不 Import。

## 7. 下一步建議（Roadmap）

Completed：

- CSV
- Photoshop Pipeline
- Review Workspace
- Approved Asset Resolver
- Main Canvas & Thumbnail use processed asset
- Batch Approved Assets
- Render Context
- Master + Style
- Project State
- Smart Layout Propagation
- Review Workspace（Crop / Eraser）
- Photoshop Rerun Automation
- Review Workspace UX Polish
- Project Persistence
- UI Upgrade（Control Center UI Upgrade + Review Workspace UI Upgrade）
- Photoshop Automation（macOS 與 Windows Development Validated）
- AI Workflow（macOS 與 Windows Development Validated）
- Render Context & Export Workflow（Batch Render 輸出 placement／template Bug Fix；Tag `v0.5.1`）
- QR Code（新版第一個 exact `縮短網址`／legacy exact `QRcode` URL 自動產生、控制台右側欄手動修改、四尺寸 Locked Visual Baseline；功能 Commit `79de045`、相容更新 Commit `42bc8d28949d3152216eff4369fddde6751f8515`、Tag `v0.5.2`）
- SPX Helper Core（正式 localhost 邊界、Origin / CORS、單一實例邊界、既有 RuntimeCore Integration；功能 Commit `9a71794`）
- SPX Helper Runtime Productization — Phase 1 Foundation（Product Host、Running / Working / Attention、單一 Helper Instance、Tray / Menu Bar、Quit、Restart；功能 Commit `51c4828`）
- SPX Helper Runtime Productization — Phase 2 Windows Packaging（PyInstaller、WiX Toolset SDK 5.0.2 MSI、Fresh Install、Startup、Start Menu、Apps & Features、Windows Validation；功能 Commit `9240504`）
- SPX Helper Runtime Productization — Phase 3 macOS Packaging（PyInstaller `SPX Helper.app`、macOS PKG、Applications、LaunchAgent、Login Startup、Menu Bar、macOS Validation；功能 Commit `ee55dd527a00361f1155ba45713ff2ce3957b06c`）

Current：

- SPX Helper Runtime Productization — Phase 3 macOS Packaging（Completed）

Next：

- Phase 4 — Update + Uninstall（Not Started）。本文件只記錄 Roadmap 狀態；尚未開始設計或實作。

Photoshop Rerun Automation（Completed，人工匯出流程，仍保留作為既有備援入口）：

- Needs Rerun Collection 由 `status === needs_rerun` 派生，不建立 queue array。
- `skipped` 不屬於 Needs Rerun；Rerun Manifest 繼續只使用既有 `getNeedsRerunAssets()`，schema 不變。
- 完整 Photoshop Manifest 排除 `status === skipped`，同一 Project 不再將 skipped 送入 Photoshop。
- `重新去背素材（N）`（Control Center 選單）匯出 `photoshop-rerun-manifest.json`，沿用現有 Photoshop Runner；此人工匯出入口與 AI Workflow 的自動化 Rerun 並存，未被取代。
- Import Processed Folder 後回到 Review Workspace，不 Auto Approve、不 Auto Update Main Canvas / Thumbnail / Batch。
- 只有 `approved` 才進入 Approved Asset Resolver 與 Render Pipeline。
- Latest Processed 覆蓋 Previous Processed；不保存 v1 / v2 / v3。

Windows Development Validation：

- Windows Validation 與 Jamie Manual Validation：**PASS**（Photoshop 2025）。此既有 Photoshop Automation 驗證不等同於完整 Production Deployment；SPX Helper Core 已另行完成，其他 deployment lifecycle 項目仍待後續 Proposal。

Production Deployment：

- SPX Helper Core：**Completed**（功能 Commit `9a71794`；macOS／Windows Jamie Manual Validation PASS）。
- SPX Helper Runtime Productization Phase 1 Foundation：**Completed**（功能 Commit `51c4828`；Browser／Platform Validation 與 Jamie Manual Validation PASS）。
- SPX Helper Runtime Productization Phase 2 Windows Packaging：**Completed**（功能 Commit `9240504`；MSI Build／Install 與 Windows 正式流程 Jamie Manual Validation PASS）。
- SPX Helper Runtime Productization Phase 3 macOS Packaging：**Completed**（功能 Commit `ee55dd527a00361f1155ba45713ff2ce3957b06c`；local app／PKG build、Install Validation 與 Jamie Manual Validation PASS；Developer ID／Notarization 為 Credential-dependent validation）。
- 尚未完成：Phase 4 Update + Uninstall、Phase 5 Final Validation。第一版不包含 Browser Version Check、Version Compatibility UI、Auto Update 或自動 recovery。
- 未完成項目不得描述為已由 Helper Core 一併完成；每一主題都需依 SOP 另行提出 Proposal。

Extension System 已從 Roadmap 移除（不在 Completed / Current / Next 中）。目前沒有新增素材審閱工具的產品需求，Review Workspace 現有的核准、重新去背、裁切、橡皮擦已足夠目前使用。未來若出現明確產品需求，再由 Jamie 另外提出新的 Proposal，不預留 Phase 位置。

## Next Planned Phase Order（Locked）

The following roadmap order has been decided by the product owner.

1. Photoshop Automation（Completed — macOS and Windows Development Validated）
2. AI Workflow（Completed — macOS and Windows Development Validated）
3. Render Context & Export Workflow（Completed — Batch Render placement/template Bug Fix, Tag `v0.5.1`）
4. QR Code（Completed — 功能 Commit `79de045`、Tag `v0.5.2`）

以上 4 項與 SPX Helper Core 均已完成。SPX Helper Runtime Productization 另依已通過的五階段 Implementation Proposal 推進：Phase 1 Foundation、Phase 2 Windows Packaging 與 Phase 3 macOS Packaging 已完成，下一步為 **Phase 4 — Update + Uninstall（Not Started）**；Phase 5 Final Validation 尚未開始。

Rules：

- Follow this order by default.
- Do not propose other roadmap phases unless explicitly requested by the product owner.
- Review Workspace UI Upgrade is Completed and locked; do not reopen, redesign, or re-Proposal it.
- Photoshop Automation and AI Workflow are Completed for macOS and Windows Development on Photoshop 2025. Windows Validation and Jamie Manual Validation passed; do not generalize this result to unvalidated Photoshop versions or Production Deployment.
- Render Context & Export Workflow is Completed and locked (Batch Render placement/template Bug Fix, Tag `v0.5.1`); do not reopen, redesign, or re-Proposal it except for Bug Fix, User Request, or an explicit Architecture change.
- Locked Completed Phases must not be redesigned.
- Photoshop Automation and AI Workflow must not redesign Review Workspace UI, Navigator, Dynamic Inspector, Decision Area, Completion Screen, Crop, Eraser, Canvas, Thumbnail, Batch, `layoutStates`, Approved Asset Resolver, Project State schema, or Review Decision Model.
- SPX Helper Core and Productization Phase 1 Foundation, Phase 2 Windows Packaging, and Phase 3 macOS Packaging are Completed. Phase 4 Update + Uninstall and Phase 5 Final Validation must not be described as completed.
- Phase 3 did not modify SPX Helper Core, Runtime Contract, HTTP／Browser API, Frontend, GitHub Pages, Photoshop Automation, AI Workflow, or Windows Packaging. Developer ID signing and Apple Notarization remain credential-dependent and unverified.
- Extension System is not part of the roadmap unless and until the product owner opens a new Proposal for it.
- QR Code is Completed and locked (functional Commit `79de045`, Tag `v0.5.2`); do not reopen, redesign, or re-Proposal it except for Bug Fix, User Request, or an explicit Architecture change.

Photoshop Automation、AI Workflow、Render Context & Export Workflow 與 QR Code 已完成並列入 Locked Completed Phases（Photoshop Automation／AI Workflow：macOS 與 Windows Development Validated，Photoshop 2025。Render Context & Export Workflow：Tag `v0.5.1`。QR Code：功能 Commit `79de045`、Tag `v0.5.2`）。Project Persistence、Control Center UI Upgrade 與 Review Workspace UI Upgrade 同樣已完成並列入 Locked Completed Phases。

注意命名：「Photoshop Automation」（已完成的 Photoshop 端 Runtime／Adapter 能力）與「Photoshop Rerun Automation」（已完成的 Needs Rerun Collection / Rerun Manifest 人工匯出能力）是兩個不同、皆已完成的 Phase，不得混用。另外，「Render Context」（Phase 2D-2B-2，Thumbnail 共用 Render Context 概念，已完成）與「Render Context & Export Workflow」（本節剛完成的 Phase，Batch Render 輸出 placement／template Bug Fix）也是兩個不同、皆已完成的 Phase，不得混用。

以上 Roadmap 順序已由 Product Owner 決定並鎖定。

## Photoshop Automation（Completed — macOS and Windows Development Validated）

Photoshop Automation 已完成 Coding 與 macOS Development Manual Validation（Photoshop 2025）。前提維持：使用者已安裝 Adobe Photoshop，並在開始使用 SPX AD 生成器前自行開啟 Photoshop；本 Phase 不負責自動安裝、自動啟動或自動關閉 Photoshop。

已完成能力：

- **SPX AD Runtime**（`tools/photoshop-automation/spx_ad_runtime.py`）：Python stdlib-only 的本機 HTTP Runtime，實作 Ready Contract（`GET /ready`）、兩段式 Execution Contract（`POST /execute` 建立 executionId → 逐一上傳素材 binary）、Status Contract（`GET /status/{executionId}`）與 Result Contract（`GET /executions/{executionId}/results/{assetId}` 回傳原始 `image/png` binary，不使用 base64）。
- **Platform Adapter Architecture**：`platform_adapter.py` 依作業系統選擇對應 Adapter，Runtime 本身不知道 AppleScript 或 Windows COM 細節。
- **macOS Adapter**（`macos_adapter.py`）：沿用既有、未修改的 AppleScript 並呼叫兩平台共用 `remove-background.jsx`；Ready Check 改用 bundle id `com.adobe.Photoshop` 判斷是否已開啟（`application id "com.adobe.Photoshop" is running`），不再依賴容易因版本不同而變動的 process 名稱；已完成 macOS 實機驗證（Photoshop 2025）。Existing Transparency Skip 只修改共用 JSX，不修改 Adapter／AppleScript 邊界。
- **Windows Adapter**（`windows_adapter.py`）：使用 pywin32／`win32com.client`（`GetActiveObject` 判斷 Ready、不自動啟動 Photoshop）。Execute 以 UTF-8 讀取單一共用 `remove-background.jsx`，以 `json.dumps()` 注入 `manifestPath`、`originalFolder`、`outputFolder`，再以 `DoJavaScript(full_script)` 執行。Windows Validation 與 Jamie Manual Validation 已 PASS，成功產生 `photoshop-run-report.json` 與 Processed PNG；`DoJavaScriptFile()` 失敗方案不再採用。macOS 流程不變。
- **Naming Contract Consistency Fix**：processed 圖片實體檔名全域唯一規則為「原始素材 basename + `.png`」（例如 `商品A.jpg` / `商品A.webp` → `商品A.png`），不使用 `{assetKey}__processed.png` 或任何 jobId／role／slot 後綴；`assetKey` 只作為內部 State Identity／metadata／Manifest `assetKeys[]`，不進入實體檔名。該次 Naming Contract 修正對 `remove-background.jsx` 的唯一變更是 `getOutputFilename()` 缺少 `output.filename` 時的 fallback（改為 source basename + `.png`）；後續 Existing Transparency Skip 見上方 Current Status。人工「匯入處理結果」的比對邏輯也已同步改為 basename 比對（見 `docs/Photoshop Asset Pipeline.md`）。
- Runtime Workspace（暫存輸入／輸出）完全隱藏、自動管理，不建立使用者可見的 Run 資料夾；具備 Pending Execution Timeout（逾時自動釋放，避免永久 busy）與啟動時 stale Workspace 清理。

Photoshop Automation **不負責** Control Center 的 Processing Mode UI、自動 Import Processed Result、自動開啟 Review Workspace——這些屬於 AI Workflow（見下一節）。

詳細架構見 `docs/Architecture.md`（Photoshop Automation Architecture）。

## AI Workflow（Completed — macOS and Windows Development Validated）

AI Workflow 已完成 Coding 與 macOS Development Manual Validation（Photoshop 2025，Stage 1–4 共 18 項 PASS，見上方 Validation Status）。以下描述目前已實作的實際行為。

### 核心產品原則（已實作）

使用者只需在開始前自行開啟 Photoshop；通過 Photoshop Ready Check 後，不需要再操作 Photoshop，也不需要理解 Manifest、Runtime、Processed Folder 或其他技術流程。Photoshop 是系統背景素材處理引擎，不是使用者日常操作介面。

使用者只需要：

1. 在開始使用 SPX AD 生成器前，自行開啟 Photoshop（一次性前置動作）。
2. 提供素材（匯入 CSV、點擊「自動去背匯入素材」並選擇素材資料夾——選擇時會一併取得後續寫入 Processed／ 所需的 readwrite 權限，只需選一次）。
3. 審閱素材。

Ready Check 通過後，使用者不需要：操作 Photoshop、匯出 Manifest、選擇 Processed Folder、手動匯入處理結果、理解 Photoshop Pipeline 技術細節。

一般使用者 UI 不暴露 Manifest、Runtime、Processed Folder、executionId 等技術術語。「Photoshop」名稱允許出現在兩種情況：(1) Ready Check 未通過或 Recovery 提示，例如「Photoshop 已關閉。請重新開啟 Photoshop。開啟後按「重新檢查」即可繼續。」；(2) Processing Mode 固定顯示的 Processing Notice 文案「請勿操作 Photoshop，系統將自動完成背景處理。」（見下方「最終使用者流程」步驟 7）。除上述兩種情況外，其餘一般使用者 UI 不直接出現 Photoshop 技術詞彙。

### 最終使用者流程（First Run，已實作）

```text
1. 使用者先自行開啟 Photoshop。
2. 使用者開啟 SPX AD 生成器（Control Center）。
3. 匯入 CSV。
4. 點擊「自動去背匯入素材」並選擇素材資料夾（一次）。
5. 系統執行 Photoshop Ready Check。
6. 若未通過，顯示「Photoshop 已關閉。請重新開啟 Photoshop。開啟後按「重新檢查」即可繼續。」，不需要重新選擇 CSV / 素材資料夾。
7. Ready Check 通過後，系統進入 Processing Mode，鎖定 Control Center：
   素材處理中
   請勿操作 Photoshop，
   系統將自動完成背景處理。
   完成後將自動帶入素材審閱。
8. 進度更新為「素材處理中（N / M）」。
9. 完成後顯示「素材處理完成」（停留約 0.8 秒 UI 轉場，非完成判定依據）。
10. 系統自動開啟第一次素材審閱（`FirstReview`），並自動選取第一筆素材顯示圖片，使用者不需要再手動點選；正式按鈕為核准／重新去背／之後手動換圖，三者皆保留既有 Auto Next。
11. Needs Rerun = 0 → 返回控制台；Needs Rerun > 0 → 顯示「重新去背素材（N）」。
12. 若有素材去背失敗（Photoshop 確認處理失敗，從未成功過），完成畫面另外顯示「X 個素材去背失敗，請回控制台手動更換圖片」，此提示不影響「全部素材已完成審閱」的判定，也不計入「重新去背素材（N）」的 N（去背失敗素材不提供 Review Decision 按鈕，只能手動更換圖片後由使用者自行重新走一次流程）。
```

### Rerun 流程（已實作）

```text
1. 使用者點擊「重新去背素材（N）」。
2. 系統重新執行一次 Ready Check（不跳過）。
3. 系統再次進入相同的 Processing Mode（不重新啟動 Photoshop，Photoshop 全程保持開啟），顯示相同的完整提示文案。
4. 沿用同一個已保留的素材資料夾 FileSystemDirectoryHandle，不要求重新選擇。
5. 完成後自動回到第二次素材審閱（`SecondReview`），Filter 自動切到「待重新去背」，只顯示本輪重新處理的素材子集；核准第一筆後自動顯示下一筆，不會誤跳回完成畫面。
6. Processed／ 內同名 PNG 被正確覆蓋；本輪素材不會被 Auto Approve。
7. 第二輪只提供核准／之後手動換圖；不得顯示重新去背、不得由 `R` 快捷鍵或其他 decision 入口寫入 `needs_rerun`，也不得建立第三輪 Rerun。
8. 本輪所有素材完成 decision 後進入 `Completed`，返回控制台並顯示「AI 去背完成」；不得重新開啟 Review Workspace 或重新去背。
```

使用者可見 UI 只使用工作語言：處理中、素材處理完成、素材審閱、核准、重新去背、之後手動換圖、待重新去背、重新去背素材（N）、AI 去背完成、去背失敗、請回控制台手動更換圖片，以及 Ready Check 未通過或處理失敗時的「Photoshop 已關閉」「重新檢查」「無法寫入處理結果」「重新授權」「無法開啟素材審閱」「重試」等復原提示。不暴露 Manifest、Runtime、Processed Folder、executionId 等技術詞彙。「素材處理完成」後直接自動進入素材審閱，不存在獨立的「等待審閱」中繼狀態。

### Error / Recovery（已實作）

Ready Check 失敗、Execute 失敗（含 Manifest 衝突）、素材上傳失敗、Status Polling 失敗（含 Runtime 暫時無回應與 executionId 遺失兩種情況）、全部素材皆處理失敗、寫入 Processed 失敗（含 readwrite 權限被拒絕，提供「重新授權」）、Matching 失敗、Review Workspace 開啟失敗，皆有對應復原提示與動作；Global Interaction Lock 在復原期間持續維持，只開放對應的復原按鈕；復原成功後才解除鎖定並進入 Review。Retry 不會重複觸發 Photoshop，也不會遺漏已成功寫入的部分。

**部分素材去背失敗（去背失敗獨立分類，Bug Fix）**：只要至少一張素材成功，就不再顯示整批 Recovery Banner、也不再需要整批重新開始。系統直接把成功的素材帶入素材審閱；從未成功過的素材標記為「去背失敗」，於素材審閱顯示原圖與提示文字「此素材去背失敗，請回控制台手動更換圖片。」，不提供核准／重新去背／撤回按鈕；已成功過但 Rerun 又失敗的素材維持原本的 `needs_rerun`，沿用上一次成功的處理結果，不新增額外狀態。Review Workspace 圖片載入的正式 fallback 已由 Commit `c21c79e5e762598a35d6368fff5013ffd6ee21df` 修正：有 Processed 時仍預設顯示 Processed；沒有 Processed 或 Processed resolver 失敗時，只要 Original 成功就建立 Editor 並直接顯示 Original。

### Photoshop Automation 與 AI Workflow 責任切分（已實作，Locked）

Photoshop Automation 與 AI Workflow 責任不重疊：

- **Photoshop Automation** 負責 Photoshop 端能力：Ready Contract、接收 Manifest / Rerun Manifest、呼叫既有去背核心批次處理、輸出 processed assets、回報 Progress / Completion / Partial Failure / Failure 與 Run Report / Status Contract；Run Report 與 Status Contract 現在額外提供逐筆（per-asset）成功／失敗明細（`itemResults`），供 AI Workflow 判斷個別素材是否成功，而不再只依賴整批 summary。
- **AI Workflow** 負責 Control Center 端 Orchestration：使用既有 `buildPhotoshopJobManifest` / `buildPhotoshopRerunManifest` 建立 Manifest、透過 Photoshop Automation 的 Contract 送出工作、執行 Ready Check 的 Control Center 端流程、顯示 Processing Mode 並鎖定操作、讀取 Photoshop Automation 回報的狀態、沿用既有 Matching 函式自動 Import、自動開啟既有 Review Workspace、串接第一輪與 Rerun 第二輪審閱、提供 Error / Recovery。

AI Workflow 未重新設計 Review Workspace UI、Navigator、Dynamic Inspector、Decision Area 或 Completion Screen 的架構；已修正兩個既有 UX Bug：(1) 開啟時／決策後的完成畫面判斷邏輯（見 CHANGELOG）；(2) 去背失敗獨立分類（Bug Fix）——新增「去背失敗」狀態值、Filter 分頁與 Navigator 標籤，Decision Area 對去背失敗素材改顯示提示文字，Completion Screen 新增去背失敗計數，皆為既有元件內的新增顯示內容，非重新設計（見 CHANGELOG）。原本人工匯出流程（`重新去背素材（N）` 選單項目呼叫 `exportPhotoshopRerunManifest`）仍保留作為既有備援入口，未被移除。

## QR Code（Completed）

QR Code 已完成 Coding、Browser Validation 與 Jamie Manual Validation（功能 Commit `79de045`、Tag `v0.5.2`）。

核心行為：

- 每個 Job 擁有一組 QR Code。新版正式工單讀取第一個清理後 exact `縮短網址`（S 欄）；舊格式仍讀取第一行 exact `QRcode`（不分大小寫）。使用者可於控制台右側欄修改網址，系統依網址重新產生 QR Code；不使用使用者自行準備的 QR Code 圖片。
- CSV 欄位比對：新版 S 欄命中後，U 欄第二個同名 `縮短網址` 及 T／V／W 等內部 QR 欄位不得覆寫；legacy exact `QRcode` 規則仍保留，不能改為「只要含 QRcode 字樣」的寬鬆比對。兩種格式都寫入既有 `job.qrCodeUrl`，不修改 normalization、產生、Render 或 Locked Visual Baseline。
- 網址驗證：自動 trim、未含 Protocol 自動補上 `https://`、含空白字元一律視為非法；輸入框、Project State、QR Code 產生與檢查網址連結四處皆使用補完 Protocol 後的同一個值。
- 控制台右側欄固定順序：主標／副標／小字之後、Logo 之前；不提供拖曳、縮放、旋轉或縮圖預覽，並與三個文字欄位的即時同步流程保持獨立。
- Template 新增 `qrZone`（四個尺寸皆有 Locked Visual Baseline 固定座標，不可調整）與 `layerOrder.qrCode = 48`（固定位於既有 `info` 圖層之上）。
- Library：`soldair/node-qrcode`，與 `tools/qrcode-demo/`（技術驗證 demo）共用同一份 vendored 檔案。固定 ECC Level `M`、黑碼白底。
- `job.qrCodeUrl` 為字串欄位，直接隨 Project State 保存與還原，不透過 `_embeddedAssets` 或 processed asset 機制。

詳見 `docs/Architecture.md`「QR Code Architecture」、`docs/CHANGELOG.md`「QR Code」與 `docs/proposals/QR-Code-Product-Proposal.md`、`docs/proposals/QR-Code-Implementation-Proposal.md`。

## 8. AI 接手規則

文件維護請遵循 `docs/DOCUMENTATION.md`。AI 不可自行猜測需要更新哪些文件。

任何 AI 修改前必須先閱讀：

- `docs/AI-HANDOFF.md`
- `docs/Architecture.md`
- `docs/CHANGELOG.md`
- `docs/控制台開發指引.md`

必要時再補讀：

- `README.md`
- `docs/SPX-AD-版型規格與操作說明.md`
- `docs/Photoshop Asset Pipeline.md`

開始修改前必須：

- 先理解目前架構。
- 先提出修改方案。
- 確認後再開始實作。
- 不得一次大規模重構。
- 維持 State Boundary。
- 修改完成後同步更新 CHANGELOG。

若使用者明確要求「先不要修改程式」，AI 只能分析、規劃或更新文件，不得碰 JS / HTML / CSS。

## Windows SPX Helper 0.6.2 packaging completion (2026-07-30)

Windows Phase 2 packaging is PASS. Packaging Commit: `2099e22d9e2c7bdb685d903c893dded94f933b2f` (`chore: package Windows Helper 0.6.2`); corresponding functionality Commit: `f37d37e13b0770acab0559dae318576c82458971` (`fix: guard WebP content with PNG extension`). The official PyInstaller onedir bundle and `SPX Helper-0.6.2-x64.msi` were produced. Jamie Manual Validation passed MSI Install, Apps & Features version `0.6.2`, Helper Ready, and Photoshop 2026 Remove Background.

MSI identity is Product Name `SPX Helper`, Product Version `0.6.2`, and unchanged UpgradeCode `{0E9BD5FB-A6F1-472B-8B6B-A395BDEDC941}`. Bundle and MSI payload include `photoshop/remove-background.jsx`; repository and bundle match after CRLF-to-LF normalization at SHA-256 `796680519c488f53587d385a06785d3aac6059e4530953c598ec6e56ee8e89a7`, and MSI File table confirms the JSX entry. The shipped JSX contains the pre-`app.open()` Guard for a `.png` filename with `RIFF....WEBP` magic bytes. The mismatched asset now reports through the existing per-item failure path as `background_removal_failed`; later assets continue and Review Workspace retains its existing failure flow. Windows Photoshop 2026 no longer crashes for this input.

Build completed with Error 0; WiX emitted only the existing WIX1076 / ICE90 warning, and PyInstaller optional-module warnings did not affect the bundle. Existing Transparency Skip remains included. Phase 2 architecture was not redesigned: Runtime Contract, Adapter architecture, WiX UpgradeCode, Installer Flow, Browser, Manifest, Pipeline State, Review Workspace, UI, `qrcode-demo`, and Mac PKG are unchanged. WiX `obj/` remains an ignored intermediate. No new Tag or GitHub Release was created, the MSI was not uploaded, and local commits remain unpushed.
