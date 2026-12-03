# Local AI Product Image Studio

以 Google Colab 免費層作為第一階段運算環境，透過 ComfyUI 與 Stable Diffusion 1.5 生成商品情境圖。免費 GPU 是否可用由 Google Colab 當下資源與帳戶狀態決定，本專案不假設一定能取得 GPU，也不會自動選擇付費方案。

## Phase 1

Notebook 會依序：

1. 檢查 GPU 型號、VRAM、CUDA 與 PyTorch；沒有 GPU 時清楚提示先在 Colab 選擇 GPU runtime。
2. 安裝 ComfyUI 及其 Python 依賴。
3. 下載相容的 SD 1.5 checkpoint。
4. 啟動 ComfyUI API，提交第一個商品圖片 workflow，並顯示生成結果。

## 開始使用

開啟 [`notebooks/phase1_colab.ipynb`](notebooks/phase1_colab.ipynb) 並選擇「在 Colab 開啟」。先在 Colab 的「執行階段 → 變更執行階段類型」選擇 GPU（若帳戶當下可用），再由上而下執行。GPU 可用性、VRAM 與執行時間依 Colab 當下資源而異。

若模型來源要求接受授權，請先在來源頁完成授權；Notebook 不會要求或儲存 Hugging Face token。

## 專案結構

```text
.
├── notebooks/phase1_colab.ipynb
├── workflows/first_product_image_api.json
└── README.md
```

## 模型與授權

Notebook 使用 Comfy-Org 公開鏡像的 `v1-5-pruned-emaonly.safetensors`（約 4.27 GB），檔案與原始 SD 1.5 checkpoint 雜湊一致。請閱讀 Hugging Face 模型頁的 CreativeML OpenRAIL-M 使用條款。模型檔只下載到 Colab runtime，不會納入 Git repository。
