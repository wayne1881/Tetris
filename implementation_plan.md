# 開發純 HTML 俄羅斯方塊

我們將建立一個包含 HTML, CSS 和 JavaScript 的單一 `index.html` 檔案，實現完整的俄羅斯方塊遊戲。

## User Review Required

> [!IMPORTANT]  
> 預設的控制按鍵配置如下，請確認是否符合您的需求：
> - **左/右方向鍵**：左右移動
> - **下方向鍵**：加速下落 (Soft Drop)
> - **空白鍵 (Space)**：直接下落到底 (Hard Drop)
> - **上方向鍵** 或 **X鍵**：向右旋轉 (順時針)
> - **Z鍵**：向左旋轉 (逆時針)

## Open Questions

> [!NOTE]  
> 1. 音效將使用網頁內建的 Web Audio API 合成產生（復古 8-bit 電子音效），不需要外部音效檔案，這樣可以確保單一檔案就能完美運行。您覺得這樣可以嗎？
> 2. 外觀設計會採用深色模式 (Dark Mode) 搭配鮮豔的方塊顏色，提升視覺體驗。

## Proposed Changes

### 遊戲核心
#### [NEW] [index.html](file:///c:/Users/administrtor/Desktop/097深度/index.html)
這個檔案將包含：
- **HTML 結構**：遊戲主畫布 (Canvas)、預覽方塊畫布、分數顯示、開始/暫停按鈕。
- **CSS 樣式**：深色背景、現代化版面配置、置中對齊。
- **JavaScript 邏輯**：
  - **核心邏輯**：10x20 網格陣列管理、碰撞偵測、消除行、計分系統。
  - **方塊 (Tetrominoes)**：定義 7 種經典方塊的形狀陣列與專屬顏色（青、藍、橘、黃、綠、 বাঙ্গ、紫、紅）。
  - **控制輸入**：監聽鍵盤事件 (左右移動、直接下落、左右旋轉)。
  - **音效合成 (Web Audio API)**：建立短促的振盪器 (Oscillator) 來發出移動、旋轉、下落、消行及遊戲結束的音效。
  - **遊戲迴圈**：使用 `requestAnimationFrame` 來更新畫面與控制下落速度。

## Verification Plan

### Manual Verification
- 開啟 `index.html` 並點擊開始遊戲。
- 測試方向鍵是否能正確左右移動與加速下落。
- 測試空白鍵是否能直接將方塊下落到底部。
- 測試 Z 鍵與上方向鍵是否能分別向左與向右旋轉方塊。
- 觀察右側是否有顯示下一個方塊的預覽。
- 確保在操作方塊、消除行數時能聽到合成音效。
