# 通義萬相（Tongyi Wanxiang，阿里巴巴）

> 資料截至：2026-03-29

## 基本資訊

| 欄位 | 資料 |
|------|------|
| **平台名稱** | 通義萬相（Tongyi Wanxiang）|
| **廠商** | Alibaba Cloud（阿里雲）|
| **最新模型** | 萬相 2.6（Wan2.6）|
| **發布日期** | 持續更新中（2025-2026）|
| **狀態** | Active |

## 核心能力

| 能力 | 支援狀況 |
|------|---------|
| Text-to-Image | ✅ 專業級圖像生成 |
| Image Editing | ✅ 高精度局部/全局編輯 |
| Multi-Image Fusion | ✅ 多圖創意融合 |
| Text Rendering | ⭐⭐⭐⭐ Good — 智能圖文設計 |
| Video Generation | ✅ 文/圖生視頻 |
| Character Roleplay | ✅ 參考角色外觀+音色 |
| Multi-Shot Narrative | ✅ 最長 15 秒 1080P 智能分鏡 |
| Art Style Control | ✅ 藝術風格高度還原 |
| Portrait Quality | ✅ 電影級人像質感 |
| Prompt Language | 🇨🇳 中文 + 🇬🇧 英文 |

## API 資訊

| 欄位 | 資料 |
|------|------|
| **API 平台** | 阿里雲百煉（Model Studio）|
| **文檔** | help.aliyun.com/zh/model-studio |
| **體驗入口** | tongyi.aliyun.com/wanxiang |
| **開源** | 部分開源（Wan 系列視頻模型）|
| **認證方式** | 阿里雲帳號 + API Key |

### API 呼叫範例（Python）

```python
# 阿里雲百煉 通義萬相 API（示意）
import dashscope
from dashscope import ImageSynthesis

dashscope.api_key = "YOUR_DASHSCOPE_API_KEY"

response = ImageSynthesis.call(
    model="wanx-v1",
    input={
        "prompt": "江南水鄉的小橋流水人家，春天的煙雨朦朧，"
                  "白牆黛瓦的古建築倒映在水面，油畫風格"
    },
    parameters={
        "size": "1024*1024",
        "n": 1
    }
)
print(response.output.results[0].url)
```

### API 呼叫範例（curl）

```bash
curl -X POST "https://dashscope.aliyuncs.com/api/v1/services/aigc/text2image/image-synthesis" \
  -H "Authorization: Bearer YOUR_DASHSCOPE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "wanx-v1",
    "input": {
      "prompt": "一隻熊貓坐在竹林裡吃竹子，水彩畫風格，療癒可愛"
    },
    "parameters": {
      "size": "1024*1024",
      "n": 1
    }
  }'
```

## 定價

| 方案 | 說明 |
|------|------|
| **免費額度** | 新用戶有體驗額度 |
| **計費方式** | 透過阿里雲百煉按量付費 |
| **企業方案** | 可聯繫阿里雲商務 |

## 特色功能

### 圖文一體化
- 海報設計、科普圖等圖文混合自動排版
- 具備邏輯推理能力的圖文佈局

### 角色扮演系統
- 參考角色照片進行外觀一致性生成
- 可結合音色信息進行多模態角色扮演

### 智能分鏡
- 從文字描述自動生成多鏡頭視頻
- 最長 15 秒 1080P
- 連貫性敘事

## 優勢

1. **全能型平台** — 圖生+編輯+視頻+角色扮演一站式服務
2. **圖文一體** — 混排生成能力出色
3. **阿里雲生態** — 企業級穩定 API
4. **部分開源** — Wan 系列模型可本地部署
5. **多模態整合優秀** — 圖+視頻+角色+語音

## 劣勢

1. API 文檔結構偶有變動
2. 國際市場覆蓋不如國際平台
3. 具體技術架構細節公開較少

## Prompt 範例

### 範例 1：江南水鄉
```
Prompt: 江南水鄉，烏鎮的清晨，薄霧籠罩在河面上，
一位撐著油紙傘的女子走過石拱橋，
白牆黛瓦的古建築倒映在水中，國畫風格
```

### 範例 2：美食攝影
```
Prompt: 一碗熱氣騰騰的蘭州牛肉拉麵，
濃郁的湯底上漂浮著辣椒油和蔥花，
配菜整齊擺放，俯拍視角，
日式美食攝影風格，暖色調
```

### 範例 3：科幻插畫
```
Prompt: 未來火星殖民地的穹頂城市，
透明穹頂外是紅色的火星地表，
城市內有綠色植被和流水，
科幻插畫風格，電影概念設定圖
```

### 範例 4：商業海報
```
Prompt: 雙十一購物節促銷海報，
中央大字「全場五折」，周圍飛舞著紅包和禮盒，
金色和紅色主色調，喜慶熱鬧的氛圍，
平面設計風格
```

### 範例 5：國風插畫
```
Prompt: 敦煌飛天壁畫風格的插畫，
一位飛天仙女手持琵琶在雲彩間飛舞，
絲帶飄逸，寶石色調的配色，
精緻的線條和紋飾，東方美學
```

## 參考連結

- 通義萬相：https://tongyi.aliyun.com/wanxiang
- 阿里雲百煉：https://help.aliyun.com/zh/model-studio
- 阿里雲：https://www.aliyun.com/
