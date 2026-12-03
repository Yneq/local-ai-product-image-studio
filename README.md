# Local AI Product Image Studio

以 Google Colab 免費層作為第一階段運算環境，透過 ComfyUI 與 Stable Diffusion 1.5 生成商品情境圖。免費 GPU 是否可用由 Colab 當下資源與帳戶狀態決定，本專案不假設一定能取得 GPU，也不會自動選擇付費方案。

## Phase 1

Notebook 會檢查 GPU 型號、VRAM、CUDA 與 PyTorch，安裝 ComfyUI、下載相容的 SD 1.5 checkpoint，啟動 ComfyUI API，提交商品圖片 workflow 並顯示生成結果。

## 開始使用

開啟 [`notebooks/phase1_colab.ipynb`](notebooks/phase1_colab.ipynb) 並選擇「在 Colab 開啟」。先在 Colab「執行階段 → 變更執行階段類型」選擇 GPU（若帳戶當下可用），再由上而下執行。GPU 可用性、VRAM 與執行時間依 Colab 當下資源而異。

## 模型與授權

Notebook 使用 Comfy-Org 公開鏡像的 `v1-5-pruned-emaonly.safetensors`（約 4.27 GB），請閱讀 Hugging Face 模型頁的 CreativeML OpenRAIL-M 使用條款。模型檔只下載到 Colab runtime，不會納入 Git repository。
