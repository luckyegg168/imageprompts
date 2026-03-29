# 中國 AI 圖像生成平台研究報告

> 資料搜集日期：2026-03-29
> 資料來源：官方網站、GitHub、HuggingFace、arXiv 論文、火山引擎文檔

---

## 1. Seedream（字節跳動 / 豆包 / 即夢 AI）

### 基本資訊
| 欄位 | 資料 |
|------|------|
| **Provider** | ByteDance（字節跳動） |
| **最新模型** | Seedream 5.0（Doubao-Seedream-5.0-lite）；Seedream 4.5 亦在服務中 |
| **發布日期** | Seedream 2.0 論文：2025-03-10（arXiv:2503.07703）；Seedream 5.0：約 2026-01 |
| **架構** | Latent Diffusion + 自研雙語 LLM 作 Text Encoder + Glyph-Aligned ByT5（文字渲染）+ Scaled ROPE |
| **狀態** | Active — 持續快速迭代 |

### 核心能力
| 能力 | 支援狀況 |
|------|---------|
| Text-to-Image | ✅ |
| Image-to-Image | ✅（即夢 AI 支援風格保持、姿勢保持） |
| Inpainting | ✅（智能畫布 — 局部重繪、圖像消除） |
| Outpainting | ✅（一鍵擴圖） |
| Text Rendering | ⭐ Excellent — 原生中英文雙語文字渲染，Glyph-Aligned ByT5 字元級渲染 |
| Character Reference | ✅（人物/主體形象保持） |
| Multi-Image Fusion | ✅（多圖融合創作，智能畫布多圖層） |
| Max Resolution | 未公開具體上限，支援多種比例 |
| Prompt Language | 🇨🇳 中文 + 🇬🇧 英文（原生雙語） |

### API 資訊
| 欄位 | 資料 |
|------|------|
| **API 平台** | 火山引擎（Volcano Engine）→ 火山方舟大模型服務平台 |
| **端點** | 通過火山方舟 Doubao 模型系列呼叫 |
| **可用模型 ID** | `doubao-seedream-5-0-260128`（圖片生成體驗）、`doubao-seedream-5-0-lite`、`doubao-seedream-4-5` |
| **認證方式** | API Key（火山引擎帳號） |
| **SDK** | Python、curl |
| **開源** | ❌ 模型權重不開源（僅發表論文） |

### 定價（截至 2026-03）
- **按量付費**：具體圖片生成價格需查詢火山引擎定價頁面
- **免費額度**：新用戶有免費體驗額度（包含圖片生成）
- **包年包月方案**：火山方舟提供 TPM 保障包等企業方案

### 消費端產品：即夢 AI（Jimeng AI）
- **網址**：jimeng.jianying.com
- **功能**：文生圖、圖生圖、文/圖生視頻、智能畫布（多圖融合 + 局部重繪 + 擴圖 + 摳圖）
- **特色**：中文 prompt 深度理解、背景替換、風格聯想、畫風保持、姿勢保持
- **視頻能力**：支援文/圖生視頻、流暢運鏡、首尾幀控制

### 優勢
1. **頂尖中英文雙語文字渲染** — Glyph-Aligned ByT5 字元級控制
2. **中華文化理解** — 原生訓練於中文語料，理解東方美學與文化元素
3. **即夢 AI 生態** — 與剪映生態深度整合，消費端體驗佳
4. **迭代速度極快** — 從 2.0 到 5.0 半年內跨越多個版本
5. **RLHF 人類偏好對齊** — 多輪 RLHF 迭代，ELO 分數表現突出

### 劣勢
1. 模型不開源，無法本地部署
2. API 主要面向中國大陸市場，海外訪問可能受限
3. 文檔相較國際平台較分散

---

## 2. Kolors（可圖，快手 / Kuaishou）

### 基本資訊
| 欄位 | 資料 |
|------|------|
| **Provider** | Kuaishou Technology（快手） |
| **最新模型** | Kolors（基礎）+ CoTyle（2025-11 新增） |
| **發布日期** | 2024-07-06（開源）；CoTyle 2025-11-20 |
| **架構** | Latent Diffusion（基於 SDXL 架構）+ ChatGLM3 作 Text Encoder |
| **狀態** | Active — 開源維護中 |

### 核心能力
| 能力 | 支援狀況 |
|------|---------|
| Text-to-Image | ✅ |
| Image-to-Image | ✅（KolorsImg2ImgPipeline） |
| Inpainting | ✅（Kolors-Inpainting） |
| ControlNet | ✅（Canny、Depth、Pose） |
| IP-Adapter | ✅（IP-Adapter-Plus + FaceID-Plus） |
| Text Rendering | ⭐ Good — 中英文文字渲染，在中文文字準確度上表現良好 |
| Character Reference | ✅（IP-Adapter-FaceID-Plus 人物身份保持） |
| Virtual Try-On | ✅（Kolors-Virtual-Try-On） |
| LoRA / DreamBooth | ✅ |
| Max Resolution | 與 SDXL 相似（1024×1024 原生，支援多種比例） |
| Prompt Language | 🇨🇳 中文 + 🇬🇧 英文（原生雙語，context length 256 tokens） |

### API 與開源
| 欄位 | 資料 |
|------|------|
| **開源** | ✅ 完全開源 |
| **License** | Apache-2.0（代碼）；商用需申請（MAU < 3億免費，> 3億需單獨授權） |
| **HuggingFace** | Kwai-Kolors/Kolors（853 likes, 1.13K followers） |
| **GitHub** | github.com/Kwai-Kolors/Kolors（4.6K stars, 357 forks） |
| **Diffusers 支援** | ✅ KolorsPipeline（diffusers ≥ 0.30.0） |
| **ComfyUI** | ✅ |
| **ModelScope** | ✅ |
| **推理提供商** | fal.ai 等第三方 |
| **GPU 需求** | 推薦 CUDA 11.7+, PyTorch 1.13.1+ |

### 定價
- **免費** — 開源模型，本地部署零成本
- 第三方 API（如 fal.ai）可能有使用費用

### 評測成績
- **FlagEval 多模態排行榜**：整體第二名，中英文主觀質量評分第一
- **MPS（人類偏好分數）**：10.3（高於 Midjourney v6 的 10.2）
- **人類評估**：視覺吸引力 3.59、文本忠實度 3.99、整體滿意度 4.17

### 優勢
1. **完全開源** — 可本地部署、微調、商用（需註冊）
2. **原生中英雙語** — ChatGLM3 作文本編碼器，中文理解深入
3. **生態完整** — ControlNet、IP-Adapter、Inpainting、LoRA、Virtual Try-On 一應俱全
4. **社區活躍** — HuggingFace 100+ Spaces 使用中
5. **中文文字渲染** — 在同類開源模型中表現突出（CogView4 中文文字準確度對照：Kolors 0.6094 vs CogView4 0.6969）

### 劣勢
1. 基礎模型架構較舊（SDXL 基底），未來迭代節奏不明確
2. 主程式碼庫約 2 年未有重大更新
3. 商用授權流程需郵件申請

---

## 3. 通義萬相（Tongyi Wanxiang，阿里巴巴）

### 基本資訊
| 欄位 | 資料 |
|------|------|
| **Provider** | Alibaba Cloud（阿里雲） |
| **最新模型** | 萬相 2.6（Wan2.6） |
| **發布日期** | 萬相 2.6 約 2025-2026（持續更新中） |
| **架構** | 未公開具體架構細節 |
| **狀態** | Active — 持續迭代 |

### 核心能力
| 能力 | 支援狀況 |
|------|---------|
| Text-to-Image | ✅ — 專業級圖像生成 |
| Image Editing | ✅ — 高精度局部編輯、全局編輯、多圖創意融合 |
| Text Rendering | ⭐ Good — 智能圖文設計，支援海報、科普圖等圖文混合 |
| Video Generation | ✅ — 文/圖生視頻，角色扮演，智能多鏡頭敘事 |
| Character Roleplay | ✅ — 參考角色外觀和音色，寫實級角色扮演，多人合拍 |
| Multi-Shot Narrative | ✅ — 最長 15 秒 1080P，智能分鏡多鏡頭連貫敘事 |
| Art Style Control | ✅ — 藝術風格高度還原與可控性 |
| Portrait Quality | ✅ — 電影級人像質感，光影細節精準 |
| Prompt Language | 🇨🇳 中文 + 🇬🇧 英文 |

### API 資訊
| 欄位 | 資料 |
|------|------|
| **API 平台** | 阿里雲百煉（Model Studio）— help.aliyun.com/zh/model-studio |
| **開源** | ✅ 部分開源（Wan 系列視頻模型開源，圖像模型狀態需確認） |
| **體驗入口** | tongyi.aliyun.com/wanxiang |
| **GitHub** | 部分模型開源於 GitHub |

### 定價
- 具體定價需查閱阿里雲百煉平台
- 提供產品定價頁面

### 優勢
1. **全能型平台** — 圖像生成 + 精準編輯 + 視頻生成 + 角色扮演一站式
2. **圖文一體化** — 混排生成、具備邏輯推理能力
3. **阿里雲生態** — 企業級 API、穩定性保障
4. **視頻能力突出** — 寫實級角色扮演、多人合拍、智能分鏡
5. **部分模型開源** — Wan 系列

### 劣勢
1. API 文檔結構可能變動（搜集時文檔 URL 出現 404）
2. 國際市場覆蓋不如國際平台

---

## 4. 文心一格（Wenxin Yige，百度）

### 基本資訊
| 欄位 | 資料 |
|------|------|
| **Provider** | Baidu（百度） |
| **原網址** | yige.baidu.com |
| **狀態** | ⚠️ **已遷移/整合** — yige.baidu.com 已重定向至文心一言（yiyan.baidu.com）遷移指南頁面 |

### 現狀說明
根據搜集結果，yige.baidu.com 已自動重定向至：
`https://yiyan.baidu.com/refund/yigeMigrationGuide?from=yige`

這表示**文心一格已作為獨立產品下線**，其圖像生成能力可能已整合至：
- **文心一言（ERNIE Bot）** — 百度的大語言模型產品，內建圖像生成能力
- **百度智能雲千帆平台** — 企業級 API 服務

### API 資訊
| 欄位 | 資料 |
|------|------|
| **當前 API** | 可能通過千帆平台或文心大模型 API 調用 |
| **開源** | ❌ |

### 優勢
- 整合至百度更大的 AI 生態系統

### 劣勢
1. **獨立產品已下線** — 不再作為單獨品牌運營
2. 遷移過渡期可能造成使用混亂
3. 具體能力邊界不清晰

---

## 5. CogView（智譜 AI / Zhipu AI）

### 基本資訊
| 欄位 | 資料 |
|------|------|
| **Provider** | Zhipu AI（智譜華章） |
| **最新模型** | CogView-4-6B（開源）；GLM-Image（平台模型，文字渲染 SOTA） |
| **發布日期** | CogView4：2025-03-04（Diffusers 適配開源）；GLM-Image：2025+ |
| **架構** | Diffusion Transformer (DiT) + GLM-4-9B Text Encoder |
| **狀態** | Active |

### 核心能力
| 能力 | 支援狀況 |
|------|---------|
| Text-to-Image | ✅ |
| Text Rendering | ⭐ Excellent — GLM-Image 聲稱「文字渲染開源 SOTA」 |
| Chinese Text Rendering | ⭐ Excellent — CogView4 中文文字準確度明顯優於 Kolors |
| Max Resolution | 512 ≤ H,W ≤ 2048，H×W ≤ 2²¹（~2M 像素），H,W 需為 32 的倍數 |
| Prompt Language | 🇨🇳 中文 + 🇬🇧 英文（GLM-4-9B encoder, 1024 tokens） |
| Fine-tuning | ✅（CogKit、finetrainers、ControlNet 訓練代碼） |
| ControlNet | ✅（HuggingFace diffusers 訓練代碼可用） |

### API 與開源
| 欄位 | 資料 |
|------|------|
| **開源模型** | ✅ CogView-4-6B（Apache 2.0） |
| **GitHub** | github.com/zai-org/CogView4 (原 github.com/THUDM/CogView4)（1.1K stars） |
| **HuggingFace** | THUDM/CogView-4-6B |
| **ModelScope** | ✅ |
| **Diffusers** | ✅ CogView4Pipeline |
| **ComfyUI** | ✅（社區 ComfyUI_CogView4_Wrapper） |
| **平台 API** | open.bigmodel.cn — 智譜 AI 開放平台 |
| **平台模型** | GLM-Image — 圖像生成；GLM-4.6V — 視覺推理 |
| **精度要求** | 僅支援 BF16、FP32 |
| **GPU 記憶體** | 1024×1024 約 35GB（BF16, batch=4）；int8/int4 量化可大幅降低 |

### 定價（智譜 AI 開放平台）
- 平台提供免費體驗額度
- GLM-Image API 定價需查閱 open.bigmodel.cn 控制台

### 評測成績
| Benchmark | CogView4-6B 得分 | 對比 |
|-----------|-----------------|------|
| **DPG-Bench 整體** | 87.29 | 優於 SD3-Medium(88.68)、DALL-E 3(89.83)比較 |
| **GenEval 整體** | 0.73 | 優於 Flux.1-dev(0.66)、DALL-E 3(0.67) |
| **中文文字準確度** | 0.6969（整體）, 0.5532（複雜） | 遠超 Kolors 的 0.6094 / 0.1886 |

### 優勢
1. **中文文字渲染最佳開源模型** — 中文渲染準確度大幅領先 Kolors
2. **完全開源** — Apache 2.0，可自由商用
3. **GLM 系列生態** — 與 GLM-5、GLM-4.7 等頂級語言模型深度整合
4. **Prompt 優化工作流** — 官方提供 GLM LLM prompt 改寫腳本
5. **量化支援** — BNB int4、TorchAO int8/int4 可在消費級 GPU 運行

### 劣勢
1. 6B 參數，生成品質對比頂級閉源模型仍有差距
2. GPU 記憶體需求較高（原生 BF16 需 35GB+）
3. 生態圍繞 CogView 的第三方工具相對有限

---

## 6. Hunyuan（混元，騰訊）

### 基本資訊
| 欄位 | 資料 |
|------|------|
| **Provider** | Tencent（騰訊） |
| **最新模型** | Hunyuan DiT v1.2（已開源） |
| **發布日期** | 2024 年中（HuggingFace 上線） |
| **架構** | Diffusion Transformer (DiT) |
| **狀態** | Active — 開源可用 |

### 核心能力
| 能力 | 支援狀況 |
|------|---------|
| Text-to-Image | ✅ |
| Text Rendering | Good — 支援中英文文字渲染 |
| Prompt Language | 🇨🇳 中文 + 🇬🇧 英文 |
| Open Source | ✅ |

### API 與開源
| 欄位 | 資料 |
|------|------|
| **開源** | ✅ Hunyuan DiT 權重開源 |
| **HuggingFace** | tencent/HunyuanDiT（需登入查看）、tencent/HunyuanDiT-v1.2-Diffusers |
| **Diffusers** | ✅ |
| **API 平台** | 騰訊雲混元大模型平台 |

### 定價
- 開源模型免費使用
- 騰訊雲 API 服務定價需查閱騰訊雲官方文檔

### 優勢
1. **開源 DiT 架構** — 騰訊自研 Diffusion Transformer
2. **大廠支持** — 騰訊資源與生態
3. **中英雙語支援** — 原生支持

### 劣勢
1. 社區熱度與活躍度不如 Kolors、CogView
2. HuggingFace 模型頁面需認證（401），文檔可達性待改善
3. 獨立的圖像生成消費端產品不明顯

---

## 7. MiniMax 圖像生成

### 基本資訊
| 欄位 | 資料 |
|------|------|
| **Provider** | MiniMax（稀宇科技） |
| **狀態** | ⚠️ 資訊有限 |

### 說明
MiniMax 主要以語言模型（abab 系列）和視頻生成（海螺 AI / Hailuo AI）聞名。在圖像生成領域：
- **海螺 AI（Hailuo AI）** — 主要專注於**視頻生成**，而非獨立的圖像生成
- MiniMax 的圖像生成能力可能整合在其多模態 LLM 中，而非作為獨立的 text-to-image 模型
- 未找到名為「萬象」(Wanx) 的 MiniMax 圖像生成產品

### 已知能力
- 海螺 AI 視頻生成中可能包含首幀圖像生成
- MiniMax 開放平台提供多模態 API

### 優勢
- 視頻生成領域表現突出（Hailuo AI）
- 活躍的國際化策略

### 劣勢
1. 純圖像生成非其核心賽道
2. 公開的獨立圖像模型資訊極少

---

## 8. LiblibAI（哩布哩布）

### 基本資訊
| 欄位 | 資料 |
|------|------|
| **Provider** | LiblibAI 團隊 |
| **網址** | liblibai.com |
| **定位** | 中國版 Civitai — AI 模型分享與生圖社區平台 |
| **狀態** | Active |

### 說明
LiblibAI 是一個**模型託管與社區平台**，而非自研圖像生成模型的公司：

### 核心功能
| 功能 | 說明 |
|------|------|
| **模型市場** | 託管 Stable Diffusion、FLUX、SDXL 等各類 LoRA/Checkpoint 模型 |
| **線上生圖** | 提供雲端 GPU 線上生成圖片（無需本地 GPU） |
| **社區分享** | 用戶上傳/分享模型、prompt、生成作品 |
| **模型訓練** | 提供線上 LoRA 訓練服務 |
| **Workflow** | 支援 ComfyUI 工作流分享與使用 |
| **API 服務** | 提供 API 呼叫生圖能力 |

### 支援的底層模型
- Stable Diffusion 1.5 / SDXL
- FLUX 系列
- Kolors
- 其他開源中國模型

### 優勢
1. **中國最大 AI 繪圖社區** — 類似 Civitai 的中國版
2. **免費線上生圖** — 提供免費額度
3. **豐富的中文風格模型** — 大量專注東方美學、動漫、寫真的 LoRA
4. **降低門檻** — 無需本地 GPU，瀏覽器即可使用
5. **中文友好** — 全中文界面與社區

### 劣勢
1. 不是自研模型公司，依賴上游開源模型
2. 部分高級功能或算力需付費
3. 生成速度取決於平台負載

---

## 平台快速比較矩陣

| 平台 | 廠商 | 最新版本 | 開源 | 文字渲染 | API | 中文原生 | 獨立圖生 |
|------|------|---------|------|---------|-----|---------|---------|
| **Seedream** | 字節跳動 | 5.0 | ❌ | ⭐⭐⭐⭐⭐ | ✅ 火山引擎 | ✅ | ✅ |
| **Kolors** | 快手 | 1.0 + CoTyle | ✅ | ⭐⭐⭐⭐ | 開源自部署 | ✅ | ✅ |
| **通義萬相** | 阿里巴巴 | 2.6 | 部分 | ⭐⭐⭐⭐ | ✅ 阿里雲 | ✅ | ✅ |
| **文心一格** | 百度 | — | ❌ | — | ⚠️ 已整合 | — | ⚠️ 已下線 |
| **CogView** | 智譜 AI | 4-6B | ✅ | ⭐⭐⭐⭐⭐ | ✅ 智譜平台 | ✅ | ✅ |
| **Hunyuan** | 騰訊 | DiT v1.2 | ✅ | ⭐⭐⭐ | ✅ 騰訊雲 | ✅ | ✅ |
| **MiniMax** | 稀宇科技 | — | — | — | — | — | ❌ 非核心 |
| **LiblibAI** | 社區 | 平台 | N/A | 依底層 | ✅ | ✅ | 平台型 |

---

## 使用場景推薦

| 需求場景 | 首選 | 備選 | 原因 |
|---------|------|------|------|
| **中文海報/文字渲染** | Seedream (即夢) | CogView4 | Seedream 5.0 中文渲染最強，CogView4 開源最佳 |
| **本地部署/開源** | CogView4 / Kolors | Hunyuan DiT | Apache 2.0 授權，完整 Diffusers 支援 |
| **企業 API 整合** | 通義萬相 (阿里雲) | Seedream (火山引擎) | 阿里雲生態成熟，企業級 SLA |
| **社區模型/LoRA 生態** | LiblibAI | — | 中國最大 AI 繪圖模型社區 |
| **一站式創意工具** | 即夢 AI | 通義萬相 | 圖 + 視頻 + 編輯 + 社區一體化 |
| **最高品質閉源服務** | Seedream 5.0 | 通義萬相 2.6 | 字節跳動持續快速迭代 |
| **中文文字渲染（開源）** | CogView4 | Kolors | CogView4 中文準確度 0.6969 vs Kolors 0.6094 |

---

## 技術趨勢觀察

1. **DiT 架構成為主流** — Seedream、CogView4、Hunyuan DiT 均採用 Diffusion Transformer
2. **LLM 作 Text Encoder** — 使用大語言模型（GLM-4, ChatGLM3, 自研 LLM）替代 CLIP/T5，提升語義理解
3. **中英雙語原生** — 不再是英文模型的中文適配，而是從底層就支援雙語
4. **文字渲染競爭白熱化** — 各家都將中文字渲染作為核心差異化指標
5. **圖影一體化** — 圖片生成與視頻生成深度融合（即夢、通義萬相）
6. **RLHF 普及** — Seedream 等模型多輪 RLHF 對齊人類偏好
