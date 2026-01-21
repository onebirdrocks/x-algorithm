# 系統建構模組協同工作總結

> 本文件根據倉庫可見程式碼與說明文件整理，描述 X「For You」推薦系統各模組之間如何協同運作。

---

## 1. 整體協作流程（高層）

系統由 **Home Mixer** 作為編排核心，串起候選來源、補資料、過濾、打分與最終排序輸出：

1. **Home Mixer 接收請求**：建立使用者上下文與查詢設定。  
2. **候選來源並行取得**：
   - **Thunder**：關注內候選（followed accounts 的近期內容）。
   - **Phoenix Retrieval**：關注外候選（以兩塔檢索從全球語料召回）。
3. **Hydration 補充資訊**：補齊候選貼文與作者的必要欄位，以供後續過濾與打分使用。
4. **Pre-Scoring Filters 過濾**：去重、剔除過舊、屏蔽/靜音等候選。
5. **Scorers 打分鏈**：
   - Phoenix 排序模型輸出多種行為概率。
   - Weighted Scorer 依權重合成主分數。
   - Author Diversity Scorer 進行作者多樣性衰減。
   - OON Scorer 對關注外候選進行折扣。
6. **Selector 排序選擇**：依分數選出 Top K。
7. **Post-Selection Filters**：最終可見性與對話去重等檢查。
8. **回傳排序結果**。

---

## 2. 各模組的協同角色

### 2.1 Home Mixer（協調中心）

- 將整個 pipeline 以階段串接（sources → hydrators → filters → scorers → selector → post-filters）。
- 對候選流程進行統一監控與錯誤處理。
- 作為對外服務（gRPC）的入口。

### 2.2 Thunder（關注內候選供應者）

- 儲存所有作者近期內容並維持快速查詢。
- 提供「In-Network」候選，能確保使用者看到自己關注帳號的更新。

### 2.3 Phoenix Retrieval（關注外候選供應者）

- 以兩塔模型將使用者與內容嵌入到同一向量空間。
- 透過近似相似度搜索，從全球語料中召回與使用者興趣相似的候選。

### 2.4 Phoenix Ranking（核心打分器）

- 以 transformer 模型預測多種行為概率（like、reply、retweet、share、dwell 等）。
- 候選之間採取「Candidate Isolation」注意力遮罩，確保每個候選的分數獨立於其他候選。

### 2.5 Filters（守門員）

- **Pre-Scoring Filters**：防止不合格候選進入打分（例如已看、過舊、被屏蔽/靜音）。
- **Post-Selection Filters**：最終可見性與對話去重。

### 2.6 Scorers（分數構成鏈）

- **Weighted Scorer**：把 Phoenix 行為概率加權合成主分數。
- **Author Diversity Scorer**：降低單一作者過度重複曝光。
- **OON Scorer**：調整關注外內容的權重，讓關注內有更高優先級。

---

## 3. 核心協作特性

### 3.1 並行與延遲控制

- Home Mixer 以 pipeline 架構把 source/hydrator 等可並行的部分解耦，提高吞吐。

### 3.2 分層候選策略

- Thunder 確保「關注內」內容被優先獲取。
- Phoenix Retrieval 保證「關注外」的新內容探索。
- 最終由打分器融合兩者，並透過 OON Scorer 調整權重。

### 3.3 模型與系統隔離

- Phoenix 模型提供行為概率，系統層透過加權器組合輸出。
- 這讓模型替換或權重調整可獨立於其他流程。

---

## 4. 結語

整體而言，這套系統以 Home Mixer 為主控，Thunder 與 Phoenix Retrieval 提供多源候選，Phoenix Ranking 給出行為預測，再由 Scorer/Filter/Selector 組合成最終結果。模組間明確分工，既能確保關注內內容，又能保有探索與多樣性。

---

## 5. 參考來源

- 系統架構總覽：`README.md`  
- Phoenix 模型與檢索流程：`phoenix/README.md`  
- 加權與多樣性打分：`home-mixer/scorers/weighted_scorer.rs` / `home-mixer/scorers/author_diversity_scorer.rs`  
- 關注內外權重調整：`home-mixer/scorers/oon_scorer.rs`  
