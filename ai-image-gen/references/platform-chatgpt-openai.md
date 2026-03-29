# ChatGPT / DALL-E / GPT Image (OpenAI) — 平台深度資料

> 資料更新截至：2026-03-29（來源：OpenAI 官方 API 文件）

```yaml
platform:
  name: "GPT Image / DALL-E"
  provider: "OpenAI"
  latest_models:
    - name: "gpt-image-1.5"
      status: active
      description: "最新旗艦圖像生成模型，最佳整體品質"
    - name: "gpt-image-1"
      status: active
      description: "上一代旗艦模型"
    - name: "gpt-image-1-mini"
      status: active
      description: "成本優化版本"
    - name: "DALL·E 3"
      status: deprecated
      deprecation_date: "2026-05-12"
    - name: "DALL·E 2"
      status: deprecated
      deprecation_date: "2026-05-12"
  release_date: "gpt-image-1: 2025-04; gpt-image-1.5: 2025 下半年"
  architecture: "autoregressive（原生多模態 GPT 模型產生 image tokens）"

capabilities:
  text_to_image: true
  image_to_image: true          # 使用參考圖生成新圖像（最多多張輸入圖）
  inpainting: true              # 使用 mask 進行局部重繪（prompt-based）
  outpainting: false            # 無獨立 outpainting endpoint
  upscaling: false              # 無獨立超解析度功能
  text_rendering: "good"        # 大幅優於 DALL-E 系列，但偶爾仍有精確文字擺放問題
  style_reference: true         # 多張參考圖輸入（gpt-image-1.5 前 5 張高保真）
  character_reference: false    # 無內建角色一致性功能，需靠 prompt 技巧
  negative_prompt: false        # 不支援 negative prompt（用自然語言描述不想要的元素）
  controlnet_equiv: false       # 無 ControlNet 等效功能
  batch_generation: true        # n 參數支援一次請求多張
  multi_turn_editing: true      # Responses API 支援多輪對話式編輯
  streaming: true               # 支援串流部分圖像（partial_images 0-3）
  transparency: true            # 支援透明背景（png/webp）
  input_fidelity: true          # 高輸入保真度模式（preserves faces, logos）
  max_resolution: "1536×1024 / 1024×1536"
  aspect_ratios:
    - "1:1 (1024×1024)"
    - "3:2 (1536×1024)"
    - "2:3 (1024×1536)"
    - "auto（模型自動選擇）"
  output_formats:
    - "png（預設）"
    - "jpeg（較快速）"
    - "webp"
  quality_options:
    - "low"
    - "medium"
    - "high"
    - "auto（預設）"

api:
  available: true
  endpoints:
    - name: "Image API — Generations"
      url: "POST /v1/images/generations"
      description: "從文字生成圖像"
    - name: "Image API — Edits"
      url: "POST /v1/images/edits"
      description: "使用 prompt 和 mask 編輯圖像"
    - name: "Responses API — image_generation tool"
      url: "POST /v1/responses"
      description: "多輪對話式圖像生成/編輯，支援 action 參數"
  sdk_languages:
    - "Python (openai)"
    - "Node.js (openai)"
    - "REST / curl"
  auth_method: "API Key（Bearer token）"
  rate_limits: "需完成 API Organization Verification；依帳號等級不同"
  open_source: false
  local_deployment: false

pricing:
  note: "以 image output tokens 計費，尺寸和品質影響 token 數"
  token_table:
    - quality: "Low"
      tokens_1024x1024: 272
      tokens_1536x1024: 408
    - quality: "Medium"
      tokens_1024x1024: 1056
      tokens_1536x1024: 1584
    - quality: "High"
      tokens_1024x1024: 4160
      tokens_1536x1024: 6240
  per_image_pricing:
    gpt_image_1_5:
      low_1024: "$0.009"
      medium_1024: "$0.034"
      high_1024: "$0.133"
      low_1536: "$0.013"
      medium_1536: "$0.050"
      high_1536: "$0.200"
    gpt_image_1:
      low_1024: "$0.011"
      medium_1024: "$0.042"
      high_1024: "$0.167"
      low_1536: "$0.016"
      medium_1536: "$0.063"
      high_1536: "$0.250"
    gpt_image_1_mini:
      low_1024: "$0.005"
      medium_1024: "$0.011"
      high_1024: "$0.036"
      low_1536: "$0.006"
      medium_1536: "$0.015"
      high_1536: "$0.052"
  free_tier: "無免費 API 額度（ChatGPT 免費版有限制次數的圖像生成）"
  commercial_license: "API 輸出可商用；ChatGPT 付費版生成的圖像可商用"

strengths:
  - "對話式自然語言 prompt，極度容易上手，不需學習特殊語法"
  - "多輪對話式編輯，可迭代精修圖像"
  - "強大的指令遵循能力和真實世界知識理解"
  - "串流生成和透明背景支援"
  - "多模型選擇（旗艦/標準/經濟）覆蓋不同成本需求"

weaknesses:
  - "最大解析度僅 1536×1024，低於部分競品"
  - "無 ControlNet / 結構控制等效功能"
  - "無 negative prompt（需用自然語言描述排除項目）"
  - "角色跨圖一致性不穩定"

best_for:
  - "快速原型和創意探索"
  - "需要文字渲染的設計稿"
  - "對話式多輪反覆精修工作流"
  - "API 整合到產品中（成本可控）"
  - "非設計專業人員的圖像生成需求"
```

---

## Prompt 撰寫技巧

### 核心原則
- **自然語言為王**：ChatGPT / GPT Image 與其他平台最大差異是不需要關鍵字堆疊，使用完整描述性語句即可
- **revised_prompt**：模型會自動改寫你的 prompt 以優化生成效果，可透過 `revised_prompt` 欄位查看
- **對話式迭代**：利用 Responses API 的多輪功能進行精修：「現在讓它看起來更寫實」「把背景換成夜景」

### Image API vs Responses API 選擇
- **Image API**：只需從 prompt 生成或編輯單張圖像時使用
- **Responses API**：需要多輪對話式編輯、引用前一輪結果、或搭配其他工具時使用

### `action` 參數（gpt-image-1.5 + Responses API）
- `"auto"` — 讓模型自動決定生成新圖或編輯（推薦）
- `"generate"` — 強制生成新圖像
- `"edit"` — 強制編輯（需在 context 中提供圖像，否則報錯）

### Prompt 範例

**寫實攝影**
```
A serene Japanese garden at golden hour, with a stone bridge over a koi pond,
cherry blossoms gently falling. Shot from a low angle with shallow depth of field,
warm amber light filtering through the trees. Photorealistic, 85mm lens look.
```

**商品攝影（搭配參考圖）**
```
Generate a product shot placing this perfume bottle on a marble surface with
soft pink lighting and scattered rose petals. Clean, editorial style for a
luxury brand campaign. White background gradient.
```

**圖中文字渲染**
```
A vintage-style coffee shop sign on a weathered wooden board that reads
"BREW & BLOOM CAFÉ — Est. 2024" in elegant serif lettering. Warm tones,
rustic aesthetic, slightly worn texture.
```

**多輪編輯範例**
```
Turn 1: Generate an image of a gray tabby cat hugging an otter with an orange scarf
Turn 2: Now make it look realistic
Turn 3: Add a snowy winter background with soft falling snowflakes
```

### Negative Prompt 替代方案
GPT Image 不支援傳統 negative prompt。替代做法：
- 在 prompt 中直接說明：「**不要**包含文字水印」「避免卡通風格」
- 使用 `moderation` 參數控制內容尺度（`auto` 或 `low`）

### 輸出品質與速度權衡
| Quality | 適用場景 | 成本 | 速度 |
|---------|---------|------|------|
| `low` | 快速草稿、大量生成 | 最低 | 最快 |
| `medium` | 一般用途、社群媒體 | 中等 | 中等 |
| `high` | 最終成品、印刷用途 | 最高 | 最慢（複雜 prompt 可達 2 分鐘）|

### API Code Snippet (Python)

```python
from openai import OpenAI
import base64

client = OpenAI()

# 基本生成
response = client.images.generate(
    model="gpt-image-1.5",
    prompt="A cozy coffee shop interior with warm morning light",
    size="1536x1024",
    quality="high",
    output_format="png",
    n=1,
)
image_b64 = response.data[0].b64_json
with open("output.png", "wb") as f:
    f.write(base64.b64decode(image_b64))

# 透明背景
response = client.images.generate(
    model="gpt-image-1.5",
    prompt="A 2D pixel art sprite sheet of a tabby cat",
    background="transparent",
    output_format="png",
    quality="high",
)
```

```bash
# curl
curl https://api.openai.com/v1/images/generations \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-1.5",
    "prompt": "A cozy coffee shop interior with warm morning light",
    "size": "1536x1024",
    "quality": "high"
  }'
```
