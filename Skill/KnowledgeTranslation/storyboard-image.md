---
name: storyboard-image
description: |
  依據 storyboard-design.md 輸出的分鏡腳本，呼叫圖片生成 API 自動生成分鏡圖卡。
  預設使用 gemini-3.1-flash-image（Google Gemini），亦支援 gpt-image-2（OpenAI）作為備選。
  每張圖卡含標題與對應畫面，畫風、色調、主角於全局一致；跨分鏡重複出現的角色/物品會自動建立
  一致性基準圖（character_bible.json），確保臉部、服裝、物件外觀不因每格各自生成而跑掉。
  生成後以 Vision 模型驗證繁體中文，最終輸出個別分鏡 JPEG 與完整 N-Grid 拼接圖。

  當使用者說「生成分鏡圖」、「畫分鏡」、「產生圖卡」、「storyboard image」、「把分鏡腳本畫出來」，
  或在完成 storyboard-design 後要求視覺化呈現，務必使用此技能。
---

# 分鏡圖卡生成技能（Storyboard Image Generation Skill）

## 任務概述

解析上一步 storyboard-design 所產出的分鏡腳本，呼叫圖片生成 API 繪製每個分鏡的圖卡，
以 Vision 模型驗證文字正確性，最終輸出個別圖卡與拼接總覽圖。

**預設 API：gemini-3.1-flash-image**（Google Gemini）
**備選 API：gpt-image-2**（OpenAI）——當使用者指定或 Gemini API Key 不可用時自動切換。

---

## 輸出目錄規則（所有 storyboard 技能共用）

本技能產生的**所有檔案**（`generate_storyboard.py`、各分鏡 `.jpg`、Grid 拼接圖…）
都必須存放在與 storyboard-design 相同的**共用資料夾**內。

- 基底名稱為 `storyboard`；若已存在則以連號尾數區分：`storyboard001`、`storyboard002`、…
- 本技能屬於**下游技能**，沿用**最新**的既有資料夾（`create_new=False`）。
- 作法：先解析出共用資料夾，將 `generate_storyboard.py` 寫入該資料夾，
  腳本開頭 `os.chdir()` 至自身所在目錄，之後所有相對路徑（圖卡、Grid）都會落在該資料夾內。

```python
import re
from pathlib import Path

def resolve_storyboard_dir(create_new=False):
    base = Path("storyboard")
    existing = []
    if base.is_dir():
        existing.append((0, base))
    for p in sorted(Path(".").glob("storyboard[0-9][0-9][0-9]")):
        if p.is_dir():
            existing.append((int(p.name[len("storyboard"):]), p))
    existing.sort(key=lambda t: t[0])
    if create_new:
        target = base if not existing else Path(f"storyboard{existing[-1][0] + 1:03d}")
        target.mkdir(parents=True, exist_ok=True)
        return target
    if existing:
        return existing[-1][1]
    base.mkdir(parents=True, exist_ok=True)
    return base
```

若尚無任何 storyboard 資料夾（使用者未先執行 storyboard-design），
則以 `resolve_storyboard_dir(create_new=True)` 建立 `storyboard` 資料夾後繼續。

---

## 步驟流程

### Step 1：確認 API Key 與選擇引擎

依照以下優先順序決定使用的圖片生成引擎：

```
優先順序（由高到低）：
1. 使用者於對話中明確指定引擎（「用 Gemini」或「用 OpenAI」）
2. 環境變數 GEMINI_API_KEY（或 GOOGLE_API_KEY）已設定 → 使用 Gemini（預設）
3. 環境變數 OPENAI_API_KEY 已設定 → 退回 OpenAI
4. 皆未設定 → 詢問使用者提供任一 API Key
```

若需以 Python 確認環境變數：
```python
import os
google_key = os.environ.get("GEMINI_API_KEY") or os.environ.get("GOOGLE_API_KEY")
openai_key = os.environ.get("OPENAI_API_KEY", "")
if google_key:
    print("ENGINE=gemini")
elif openai_key.startswith("sk-"):
    print("ENGINE=openai")
else:
    print("KEY_MISSING")
```

若輸出 `KEY_MISSING`，請求使用者提供，並告知：
> 「請提供您的 API Key：
> - **Gemini（預設推薦）**：設定環境變數 `GEMINI_API_KEY`（亦接受 `GOOGLE_API_KEY`）
> - **OpenAI（備選）**：設定環境變數 `OPENAI_API_KEY`（格式：sk-...）」

---

### Step 2：解析分鏡腳本

從對話中找到 storyboard-design 輸出的分鏡腳本，提取以下欄位：

- **主題**（`**主題：**` 後的文字）
- **分鏡總數** N
- 每個分鏡的：
  - 編號與標題（`## 分鏡 N｜標題`）
  - 畫面構圖（`**🎨 畫面構圖**` 後的段落）
  - 重點動作（`**🎬 重點動作**` 後的段落）
- **跨分鏡重複出現的角色／關鍵物品清單**（用於 Step 3.5 建立一致性基準圖）：
  掃描所有分鏡的「畫面構圖」與「重點動作」，找出被提及 **2 次以上**的具名角色或關鍵道具
  （例如「工程師小陳」「AI 助手機器人」「核心感測器裝置」），記錄：
  - 名稱（供後續分鏡資料中以 `characters` 欄位引用）
  - 出現的分鏡編號列表
  - 最初出現時的外觀描述文字（供建立基準圖使用）
  僅出現 1 次的角色/物品不需要基準圖，維持原有純文字描述即可。

若對話中找不到分鏡腳本，提示使用者：
> 「請先執行分鏡腳本設計（storyboard-design），再生成圖卡。」

---

### Step 3：建立全局 Style Prompt

**優先讀取共用設計系統：** 先檢查共用 storyboard 資料夾內是否存在
`storyboard_style.json`（由 storyboard-style 技能產生）。若存在，直接讀取其
`global_style_prompt`、`color_palette`、`typography` 作為本技能的全局風格，
**不再自行判斷風格**——這避免了本技能與 storyboard-video 各自決策而互相衝突
（例如本技能想走寫實 HUD、video 卻套用扁平插畫前綴）。若檔案不存在（使用者
未執行 storyboard-style），才依下列規則自行判斷，並可在完成後提醒使用者：
「建議先執行 storyboard-style 統一設計系統，讓圖卡與影片風格一致。」

**找不到 storyboard_style.json 時的備援邏輯：**

依據主題與第一個分鏡的描述，以繁體中文建立一段全局風格描述，確保所有分鏡圖卡視覺一致。

**重要：ART_STYLE 不可一律套用「flat 2D vector / 扁平插畫」風格。** 文字指令的權重高於參考圖片——只要 prompt 裡出現
`flat illustration`、`2D vector style`、`minimal shading` 之類的詞，即使同時附上真實場景照片作為 image+text
條件輸入，模型仍會把整個畫面重畫成扁平插畫／漫畫感，導致與參考照片的實際場景、光影、質感脫節。
應依「該分鏡是否附參考照片」分兩種模式決定 ART_STYLE：

| 模式 | 適用情境 | ART_STYLE 描述方向 |
|---|---|---|
| **半寫實 HUD 疊加**（分鏡有參考照片時） | 分鏡構圖中標註了實景參考照片路徑 | 保留參考照片的真實光影、材質、構圖與物件外觀；HUD 元素（偵測框、面板、標籤、光暈）以半透明科技疊加層方式加在真實影像之上，類似 AR 介面疊加於實景。**禁用** `flat`、`cartoon`、`2D vector`、`minimal shading` 等字眼 |
| **科技概念插畫**（分鏡無參考照片時） | 純概念／總覽畫面（如模組總覽、資料流程圖） | 可用科技感半寫實插畫或 3D 風格渲染呈現，但同樣避免拉向漫畫感的字眼；改用 `semi-realistic tech illustration`、`glossy 3D-style rendering` 等描述 |

**Style Prompt 結構（以英文撰寫，傳入 API）：**
```
[ART_STYLE] semi-realistic sci-fi HUD tech aesthetic (依上表判斷該分鏡模式，避免 flat/cartoon/2D vector 用詞)
[COLOR_PALETTE] consistent warm/cool palette (derived from topic — education: blue/orange; business: navy/gold; story: earthy tones)
[CHARACTER] same protagonist design across all frames if applicable (when recurring characters/objects are detected, Step 3.5 builds dedicated consistency-anchor reference images that are attached per-scene in addition to this text description — see Step 3.5)
[TEXT_LANGUAGE] all visible text labels must be written in Traditional Chinese characters (繁體中文), never Simplified Chinese
[COMPOSITION] image-dominant layout, minimal text overlay, clear visual hierarchy
[TEXT_STYLE] any text rendered inside the image must be short title/label words only (2-6 characters per label), large and legible; never render descriptive sentences, captions, or small-font paragraphs inside the image — narration and detailed description belong only in the storyboard script text, not on the image itself
[QUALITY] high detail, 2K resolution, sharp edges
[REALISM] when reference photo(s) are attached: preserve the real scene's lighting, materials, and object appearance faithfully; HUD graphics are a semi-transparent overlay layer on top, not a full repaint into illustration/cartoon style
```

在生成每個分鏡的個別 Prompt 時，**前綴加入全局 Style Prompt**，再接續該分鏡的畫面構圖與重點動作描述（翻譯為英文）。
畫面內若需要文字（如 HUD 標籤、面板標題），僅能以精簡標題式詞彙呈現（如「偵測完成」「資料同步中」），字體須夠大且清晰；
**禁止**在圖片中生成敘述性的完整句子或小字體說明文字，詳細描述只存在於分鏡腳本文字中，不得畫入圖面。
若該分鏡附有參考照片，另外附加一段指示：「以參考照片為場景、構圖與物件位置基礎，真實感優先，HUD 僅作為疊加層，不得將整個場景重繪成插畫」；
若該分鏡沒有參考照片，則附加「維持半寫實科技渲染，避免扁平插畫/漫畫感」的提示。

---

### Step 3.5：建立角色／物品一致性基準圖（Character & Object Consistency Anchors）

**目的：** 文字描述（如 `[CHARACTER] same protagonist design across all frames`）無法保證模型
每次生成時畫出相同的臉部特徵、服裝顏色與物件外觀比例。本步驟為每個跨分鏡重複出現的角色／
關鍵物品建立一張**基準參考圖**，之後每個出現該角色/物品的分鏡都會把此基準圖一併作為
image+text 條件輸入，讓模型「照著畫」而不是每次重新詮釋。

**檢查是否已有基準圖庫：** 先確認共用 storyboard 資料夾內是否存在 `character_bible.json`。
若存在（可能是先前執行已建立，或待其他分鏡技能共用），直接讀取並沿用其中的 `characters`
清單與 `ref_image` 路徑，**不重新生成**，以維持跨多次執行、跨多次重繪分鏡的一致性。

**若不存在，依下列規則為 Step 2 整理出的清單逐一建立：**

1. **優先使用使用者提供的實景參考照片**：若該角色/物品在任一分鏡的 `references` 中已有
   對應的實景照片，直接以該照片作為基準圖（最高保真度，不需另外生成）。
2. **否則生成一張專屬基準圖**：以該角色/物品的外觀描述（翻譯為英文）呼叫圖片生成 API，
   套用與 Step 3 相同的 ART_STYLE／COLOR_PALETTE，但背景改為簡潔中性背景
   （`plain neutral studio background, single consistent pose, front-facing, full body or full object clearly visible, no text, no HUD overlay, no other characters`），
   確保基準圖只聚焦在角色/物品本身的外觀特徵，不受場景干擾。
3. 將基準圖存至共用資料夾內的 `character_refs/` 子資料夾，檔名以角色/物品的英文代稱命名
   （如 `character_refs/engineer_chen.jpg`、`character_refs/ai_robot.jpg`）。

**寫入 `character_bible.json`**（存於共用 storyboard 資料夾根目錄）：
```json
{
  "characters": [
    {
      "name": "工程師小陳",
      "description": "Young male engineer, short black hair, navy blue uniform with ID badge, confident posture",
      "ref_image": "character_refs/engineer_chen.jpg",
      "source": "generated"
    },
    {
      "name": "AI助手機器人",
      "description": "Compact white-and-blue spherical robot assistant with a single glowing cyan optical sensor",
      "ref_image": "character_refs/ai_robot.jpg",
      "source": "user_photo"
    }
  ]
}
```

- `source` 為 `"user_photo"` 表示基準圖取自使用者提供的實景照片；`"generated"` 表示由本技能生成。
- 每個分鏡資料的 `characters` 欄位（見 Step 5）以此處的 `name` 引用對應基準圖；Step 4 腳本
  會在生成該分鏡時自動把對應的 `ref_image` 併入 image+text 條件輸入。
- 若清單中沒有任何重複出現的角色/物品（例如每個分鏡都是獨立場景），可跳過本步驟，
  不建立 `character_bible.json`；Step 4 腳本偵測不到此檔案時會自動退回純文字一致性描述
  （僅靠 `[CHARACTER]` 欄位），不影響既有功能。

---

### Step 4：產出 Python 生成腳本

生成以下 Python 腳本，儲存至**共用 storyboard 資料夾**內（命名為 `generate_storyboard.py`），並執行之。
腳本開頭會 `os.chdir()` 至自身所在目錄，因此所有輸出檔案都會落在該資料夾內：

```python
import os
import sys
import re
import json
import base64
import time
import datetime
from io import BytesIO
from pathlib import Path
from PIL import Image, ImageDraw, ImageFont
import math

# --- 切換至腳本自身所在目錄（即共用 storyboard 資料夾），確保輸出落在同一資料夾 ---
os.chdir(Path(__file__).resolve().parent)

# --- 設定：輸出直接落在共用資料夾（腳本所在目錄） ---
OUTPUT_DIR = Path(".")

# --- 引擎選擇：優先 Gemini，退回 OpenAI ---
GEMINI_API_KEY = os.environ.get("GEMINI_API_KEY") or os.environ.get("GOOGLE_API_KEY")
OPENAI_API_KEY = os.environ.get("OPENAI_API_KEY", "")

if GEMINI_API_KEY:
    ENGINE = "gemini"
    from google import genai
    from google.genai import types
    client = genai.Client(api_key=GEMINI_API_KEY)
    print("[Engine] Using Gemini (gemini-3.1-flash-image)")
elif OPENAI_API_KEY:
    ENGINE = "openai"
    from openai import OpenAI
    client = OpenAI(api_key=OPENAI_API_KEY)
    print("[Engine] Using OpenAI (gpt-image-2)")
else:
    print("[Error] No API key found. Set GEMINI_API_KEY or OPENAI_API_KEY.")
    sys.exit(1)

MAX_RETRY = 3

# --- 生成紀錄 Log：每次執行以 append 方式寫入 generation_log.jsonl，記錄每個分鏡的
# 時間、引擎/模型、是否附參考照片、重試次數、繁中驗證結果、成功與否與輸出檔名，
# 方便後續查核與統計。採 append 模式，不會覆蓋先前執行留下的歷史紀錄。 ---
LOG_PATH = Path("generation_log.jsonl")


def append_log(record: dict):
    record = {"timestamp": datetime.datetime.now().isoformat(timespec="seconds"), **record}
    with open(LOG_PATH, "a", encoding="utf-8") as f:
        f.write(json.dumps(record, ensure_ascii=False) + "\n")


# --- Design system: load storyboard_style.json produced by the storyboard-style
# skill (single source of truth shared with storyboard-video). Falls back to the
# original hardcoded defaults when the file is absent (skill was skipped). ---
STYLE_SPEC_PATH = Path("storyboard_style.json")
STYLE_SPEC = None
if STYLE_SPEC_PATH.exists():
    try:
        STYLE_SPEC = json.loads(STYLE_SPEC_PATH.read_text(encoding="utf-8"))
        print(f"[Style] Loaded storyboard_style.json (family={STYLE_SPEC['art_style']['family']})")
    except Exception as e:
        print(f"  [WARN] Failed to load storyboard_style.json ({e}), using fallback style")
        STYLE_SPEC = None
else:
    print("  [WARN] storyboard_style.json not found. Run storyboard-style first for "
          "consistent image/video styling. Falling back to local defaults.")

if STYLE_SPEC:
    typo = STYLE_SPEC["typography"]
    TITLE_BAR_HEIGHT = typo.get("title_bar_height", 60)
    TITLE_FONT_SIZE = typo.get("title_font_size", 28)
    TITLE_BAR_BG_COLOR = tuple(
        int(typo.get("title_bar_bg_color", "#1E1E28").lstrip("#")[i:i + 2], 16)
        for i in (0, 2, 4)
    )
    TITLE_BAR_TEXT_COLOR = tuple(
        int(typo.get("title_bar_text_color", "#FFFFFF").lstrip("#")[i:i + 2], 16)
        for i in (0, 2, 4)
    )
    FONT_CANDIDATES = typo.get("title_font_candidates")
    GLOBAL_STYLE = STYLE_SPEC["global_style_prompt"]
    IS_HUD_FAMILY = STYLE_SPEC["art_style"]["family"] == "semi_realistic_hud"
else:
    TITLE_BAR_HEIGHT = 60
    TITLE_FONT_SIZE = 28
    TITLE_BAR_BG_COLOR = (30, 30, 40)
    TITLE_BAR_TEXT_COLOR = (255, 255, 255)
    FONT_CANDIDATES = None
    IS_HUD_FAMILY = True
    # NOTE: keep ART_STYLE neutral -- do NOT add "flat", "2D vector", "cartoon" or
    # "minimal shading" here. Those words outweigh any reference photo passed to the
    # model and will repaint the whole scene into flat illustration, even in
    # image+text (reference-conditioned) mode. See Step 3 for the rationale.
    GLOBAL_STYLE = (
        "Semi-realistic sci-fi HUD tech aesthetic, consistent color palette, "
        "image-dominant composition with minimal text overlay, clear visual hierarchy, "
        "all visible text labels in Traditional Chinese characters (繁體中文) only, "
        "never use Simplified Chinese, high detail, 2K resolution, sharp edges, "
        "16:9 aspect ratio. Any text rendered inside the image must be short title/label "
        "words only (2-6 characters), large and legible; never render descriptive full "
        "sentences, captions, or small-font paragraphs inside the image."
    )

# Appended when a scene has reference photo(s): keeps the real scene's realism and
# treats HUD graphics as an overlay layer instead of letting the model repaint the
# whole frame into illustration/cartoon style. Only meaningful for the HUD family;
# non-HUD families (flat/corporate/narrative/data-viz) skip this because their
# base style already differs from "preserve the real photo verbatim".
REFERENCE_INSTRUCTION = (
    " Use the attached reference photo(s) as the layout, camera angle, environment "
    "and object-placement basis for this scene: preserve the real scene's lighting, "
    "materials and object appearance faithfully, and add HUD graphics (detection "
    "boxes, panels, labels, glows) as a semi-transparent overlay layer on top. Do "
    "NOT repaint the scene into flat illustration, cartoon, or 2D vector art."
) if IS_HUD_FAMILY else (
    " Use the attached reference photo(s) as the layout, camera angle and "
    "composition basis for this scene, reinterpreted in the project's art style "
    "described above."
)

# Appended when a scene has no reference photo (pure concept/overview frame).
CONCEPT_STYLE_NOTE = (
    " No reference photo for this scene: render as semi-realistic tech "
    "illustration or glossy 3D-style rendering; avoid flat 2D vector, cartoon, or "
    "minimal-shading looks."
) if IS_HUD_FAMILY else (
    " No reference photo for this scene: render as a pure concept/overview frame "
    "in the project's art style described above."
)

# --- Character/object consistency anchors: load character_bible.json produced in
# Step 3.5 (shared across storyboard-image reruns, same spirit as storyboard_style.json
# above). Maps a recurring character/object name to its anchor reference image, so the
# same face/prop design is attached as image+text conditioning to every scene that
# mentions it, instead of being re-interpreted per frame from text alone. ---
CHARACTER_BIBLE_PATH = Path("character_bible.json")
CHARACTER_REFS = {}
if CHARACTER_BIBLE_PATH.exists():
    try:
        bible = json.loads(CHARACTER_BIBLE_PATH.read_text(encoding="utf-8"))
        for entry in bible.get("characters", []):
            ref_path = Path(entry["ref_image"])
            if ref_path.exists():
                CHARACTER_REFS[entry["name"]] = entry
            else:
                print(f"  [WARN] Character ref image missing, skipping: {ref_path}")
        if CHARACTER_REFS:
            print(f"[Character] Loaded {len(CHARACTER_REFS)} consistency anchor(s) from character_bible.json")
    except Exception as e:
        print(f"  [WARN] Failed to load character_bible.json ({e}), skipping character anchors")
else:
    print("  [WARN] character_bible.json not found. Run Step 3.5 first for consistent "
          "character/object appearance across frames. Falling back to text-only "
          "[CHARACTER] description.")


def build_character_instruction(scene):
    names = scene.get("characters", [])
    resolved = [CHARACTER_REFS[n] for n in names if n in CHARACTER_REFS]
    if not resolved:
        return ""
    descs = "; ".join(f"{c['name']} ({c['description']})" for c in resolved)
    return (
        f" The following character(s)/object(s) must keep EXACTLY the same face, "
        f"clothing, colors, proportions and distinguishing features as shown in "
        f"their attached reference image(s): {descs}. Do not redesign, restyle, or "
        f"reinterpret their appearance -- only change their pose and context to fit "
        f"this scene."
    )


def build_prompt(scene):
    text = (
        f"{GLOBAL_STYLE} "
        f"Scene: {scene['composition']} "
        f"Action: {scene['action']} "
        f"Style notes: image-centric storyboard panel, no narration text, "
        f"if any label or sign appears in the image use Traditional Chinese only, "
        f"keep it to a short title word (2-6 characters), never a descriptive sentence "
        f"or small-font caption. Panels, screens and HUD elements must show only icons, "
        f"lines and shapes apart from those few large labels: no tiny text and no "
        f"text-like filler marks."
    )
    text += build_character_instruction(scene)
    if scene.get("references"):
        text += REFERENCE_INSTRUCTION
    else:
        text += CONCEPT_STYLE_NOTE
    return text


def extract_inline_image_bytes(response):
    for cand in getattr(response, "candidates", []) or []:
        content = getattr(cand, "content", None)
        if not content:
            continue
        for part in getattr(content, "parts", []) or []:
            inline = getattr(part, "inline_data", None)
            if inline is not None and getattr(inline, "data", None):
                data = inline.data
                if isinstance(data, str):
                    return base64.b64decode(data)
                return data
    return None


# --- 分鏡資料（由技能自動填入） ---
# "references": 該分鏡構圖中標註的實景參考照片絕對路徑列表；無參考照片則給 []
# "characters": 該分鏡出現的角色/物品名稱列表，須對應 character_bible.json 裡的 "name"；
#               無重複出現的角色/物品則給 []
TOPIC = "{TOPIC}"
STORYBOARDS = {STORYBOARDS_JSON}

# --- 字型設定（Windows 繁體中文字型） ---
def get_font(size):
    # Uses the design system's font candidates when storyboard_style.json was
    # loaded above; otherwise falls back to the same hardcoded list as before.
    candidates = FONT_CANDIDATES or [
        "C:/Windows/Fonts/msjh.ttc",
        "C:/Windows/Fonts/mingliu.ttc",
        "C:/Windows/Fonts/kaiu.ttf",
        "/usr/share/fonts/truetype/noto/NotoSansCJK-Regular.ttc",
        "/System/Library/Fonts/PingFang.ttc",
    ]
    for path in candidates:
        if os.path.exists(path):
            try:
                return ImageFont.truetype(path, size)
            except Exception:
                continue
    return ImageFont.load_default()


# --- 生成單一分鏡（依引擎分流，支援參考照片 image+text 條件生成） ---
# NOTE: the google-genai SDK has no `client.images.generate()` for the
# gemini-*-image models (that call raises AttributeError). Image generation goes
# through `client.models.generate_content()` with response_modalities=["IMAGE"],
# exactly like the Vision verification call below -- this also doubles as the
# entry point for passing reference photos (image+text conditioning).
def generate_frame(index, title, scene, retry=0):
    prompt = build_prompt(scene)

    # Character/object anchors first, so the model locks onto their fixed design
    # before blending in the scene's own background reference photo(s), if any.
    character_ref_paths = [
        Path(CHARACTER_REFS[n]["ref_image"])
        for n in scene.get("characters", [])
        if n in CHARACTER_REFS
    ]
    scene_ref_paths = [Path(p) for p in scene.get("references", [])]
    for missing in scene.get("references", []):
        if not Path(missing).exists():
            print(f"  [WARN] Reference image not found, skipping: {missing}")
    ref_paths = character_ref_paths + [p for p in scene_ref_paths if p.exists()]

    print(f"[Frame {index}] Generating (attempt {retry + 1}/{MAX_RETRY}): {title}")
    if character_ref_paths:
        print(f"  [INFO] {len(character_ref_paths)} character/object consistency anchor(s) attached")
    if ref_paths:
        print(f"  [INFO] image+text mode, {len(ref_paths)} reference image(s)")
    else:
        print(f"  [INFO] text-only mode (no reference image)")

    if ENGINE == "gemini":
        gen_config = types.GenerateContentConfig(
            response_modalities=["IMAGE"],
            image_config=types.ImageConfig(aspect_ratio="16:9", image_size="2K"),
        )
        if ref_paths:
            contents = [prompt] + [Image.open(p).convert("RGB") for p in ref_paths]
            try:
                response = client.models.generate_content(
                    model="gemini-3.1-flash-image", contents=contents, config=gen_config
                )
                image_bytes = extract_inline_image_bytes(response)
                if image_bytes is None:
                    raise RuntimeError("No inline image data in response")
            except Exception as e:
                print(f"  [RETRY] Reference-image generation failed ({e}), retrying text-only")
                response = client.models.generate_content(
                    model="gemini-3.1-flash-image", contents=[prompt], config=gen_config
                )
                image_bytes = extract_inline_image_bytes(response)
                if image_bytes is None:
                    raise RuntimeError("No inline image data in text-only fallback response")
        else:
            response = client.models.generate_content(
                model="gemini-3.1-flash-image", contents=[prompt], config=gen_config
            )
            image_bytes = extract_inline_image_bytes(response)
            if image_bytes is None:
                raise RuntimeError("No inline image data in response")

    else:  # openai
        if ref_paths:
            files = [open(p, "rb") for p in ref_paths]
            try:
                response = client.images.edit(
                    model="gpt-image-2",
                    image=files,
                    prompt=prompt,
                    size="2048x1152",
                    quality="high",
                    n=1,
                )
                image_bytes = base64.b64decode(response.data[0].b64_json)
            finally:
                for f in files:
                    f.close()
        else:
            response = client.images.generate(
                model="gpt-image-2",
                prompt=prompt,
                size="2048x1152",
                quality="high",
                output_format="jpeg",
                n=1,
            )
            image_bytes = base64.b64decode(response.data[0].b64_json)

    img = Image.open(BytesIO(image_bytes)).convert("RGB")
    return img


# --- Vision 驗證繁體中文（依引擎分流） ---
def encode_jpeg(img):
    buffer = BytesIO()
    img.save(buffer, format="JPEG", quality=90)
    return base64.b64encode(buffer.getvalue()).decode()


def zoom_tiles(img):
    """Four overlapping quadrants at 2x, so that small text becomes readable."""
    w, h = img.size
    tw, th = int(w * 0.55), int(h * 0.55)
    return [
        img.crop((x, y, x + tw, y + th)).resize((tw * 2, th * 2), Image.LANCZOS)
        for y in (0, h - th)
        for x in (0, w - tw)
    ]


def parse_verdict(text):
    found = re.findall(r"VERDICT\W*(PASS|FAIL)", (text or "").upper())
    if not found:
        raise RuntimeError("verifier reply has no VERDICT line")
    return found[-1] == "PASS"


def verify_traditional_chinese(img):
    images_b64 = [encode_jpeg(i) for i in [img] + zoom_tiles(img)]

    verify_prompt = (
        "The first image is a storyboard frame; the other four are zoomed quadrants "
        "of the same frame. Inspect EVERY piece of text, especially small text on "
        "panels, screens and HUD elements. List each one as you actually see it. "
        "Mark it BAD if it is Simplified Chinese, or is garbled: malformed or "
        "invented characters, meaningless letter sequences, or text-like marks that "
        "cannot be read. Do not guess what unreadable text was meant to say. "
        "Text merely cut off at the edge of a zoomed image is not BAD. "
        "The last line must be exactly VERDICT: FAIL if anything is BAD, otherwise "
        "VERDICT: PASS."
    )

    if ENGINE == "gemini":
        # Reuse the same image model for Vision verification (image+text input,
        # text output) instead of a separate text-only model id.
        response = client.models.generate_content(
            model="gemini-3.1-flash-image",
            contents=[verify_prompt] + [
                {"inline_data": {"mime_type": "image/jpeg", "data": b64}}
                for b64 in images_b64
            ],
        )
        verdict = response.text

    else:  # openai
        check_response = client.chat.completions.create(
            model="gpt-4o",
            messages=[
                {
                    "role": "user",
                    "content": [
                        {"type": "text", "text": verify_prompt},
                    ] + [
                        {
                            "type": "image_url",
                            "image_url": {"url": f"data:image/jpeg;base64,{b64}"},
                        }
                        for b64 in images_b64
                    ],
                }
            ],
            max_tokens=1000,
        )
        verdict = check_response.choices[0].message.content

    return parse_verdict(verdict)


def safe_verify(img):
    """Return True/False, or None if the check itself keeps failing. An API
    error here must not stop the whole run or force a paid regeneration."""
    for attempt in range(MAX_RETRY):
        try:
            return verify_traditional_chinese(img)
        except Exception as e:
            print(f"  [WARN] Verification call failed (attempt {attempt + 1}/{MAX_RETRY}): {e}")
            time.sleep(2 * (attempt + 1))
    return None


# --- 加入標題列 ---
def add_title_bar(img, frame_number, title):
    w, h = img.size
    new_img = Image.new("RGB", (w, h + TITLE_BAR_HEIGHT), color=TITLE_BAR_BG_COLOR)
    new_img.paste(img, (0, TITLE_BAR_HEIGHT))

    draw = ImageDraw.Draw(new_img)
    font = get_font(TITLE_FONT_SIZE)
    label = f"分鏡 {frame_number}｜{title}"

    try:
        bbox = draw.textbbox((0, 0), label, font=font)
        text_w = bbox[2] - bbox[0]
        text_h = bbox[3] - bbox[1]
    except AttributeError:
        text_w, text_h = draw.textsize(label, font=font)

    x = (w - text_w) // 2
    y = (TITLE_BAR_HEIGHT - text_h) // 2
    draw.text((x, y), label, fill=TITLE_BAR_TEXT_COLOR, font=font)
    return new_img


# --- 拼接 N-Grid ---
def build_grid(images, cols=3):
    rows = math.ceil(len(images) / cols)
    cell_w, cell_h = images[0].size
    grid = Image.new("RGB", (cell_w * cols, cell_h * rows), color=(20, 20, 30))

    for i, img in enumerate(images):
        row = i // cols
        col = i % cols
        grid.paste(img, (col * cell_w, row * cell_h))

    return grid


# --- 主流程 ---
def main():
    run_started = time.time()
    framed_images = []
    total = len(STORYBOARDS)
    frame_results = []
    model_name = "gemini-3.1-flash-image" if ENGINE == "gemini" else "gpt-image-2"

    for sb in STORYBOARDS:
        idx = sb["index"]
        title = sb["title"]

        img = None
        candidate = None
        verification_history = []
        last_error = None
        for attempt in range(MAX_RETRY):
            try:
                candidate = generate_frame(idx, title, sb, retry=attempt)
            except Exception as e:
                last_error = str(e)
                print(f"[Frame {idx}] Generation failed (attempt {attempt + 1}/{MAX_RETRY}): {e}")
                verification_history.append("ERROR")
                continue

            print(f"[Frame {idx}] Verifying Traditional Chinese text...")
            passed = safe_verify(candidate)
            if passed is None:
                print(f"[Frame {idx}] Could not verify. Keeping the image; check it manually.")
                verification_history.append("UNVERIFIED")
                last_error = "verification call failed"
                img = candidate
                break
            if passed:
                print(f"[Frame {idx}] Verification PASSED.")
                verification_history.append("PASS")
                img = candidate
                break
            else:
                print(f"[Frame {idx}] Verification FAILED (attempt {attempt + 1}). Retrying...")
                verification_history.append("FAIL")

        if img is None and candidate is not None:
            print(f"[Frame {idx}] Max retries reached. Using last generated image.")
            img = candidate

        if img is None:
            print(f"[Frame {idx}] All {MAX_RETRY} attempts failed. Skipping this frame.")
            append_log({
                "run_topic": TOPIC,
                "frame_index": idx,
                "frame_title": title,
                "engine": ENGINE,
                "model": model_name,
                "has_reference": bool(sb.get("references")),
                "has_characters": bool(sb.get("characters")),
                "attempts": len(verification_history),
                "verification_history": verification_history,
                "success": False,
                "panel_file": None,
                "titled_file": None,
                "error": last_error,
            })
            frame_results.append({"index": idx, "status": "failed"})
            continue

        # Clean panel (no title bar): this is the file downstream storyboard-video
        # consumes as the image-to-video reference. A title bar must NOT be baked
        # into it, otherwise the generated video would inherit the text banner.
        panel_path = OUTPUT_DIR / f"storyboard_panel_{idx:02d}.jpg"
        img.save(panel_path, format="JPEG", quality=92)
        print(f"[Frame {idx}] Saved clean panel: {panel_path}")

        # Titled version (for human viewing and the Grid overview).
        img_titled = add_title_bar(img, idx, title)
        framed_images.append(img_titled)

        out_path = OUTPUT_DIR / f"frame_{idx:02d}_{title}.jpg"
        img_titled.save(out_path, format="JPEG", quality=92)
        print(f"[Frame {idx}] Saved titled frame: {out_path}")

        append_log({
            "run_topic": TOPIC,
            "frame_index": idx,
            "frame_title": title,
            "engine": ENGINE,
            "model": model_name,
            "has_reference": bool(sb.get("references")),
            "has_characters": bool(sb.get("characters")),
            "attempts": len(verification_history),
            "verification_history": verification_history,
            "success": verification_history[-1] == "PASS",
            "panel_file": panel_path.name,
            "titled_file": out_path.name,
            "error": last_error,
        })
        status = "passed" if verification_history[-1] == "PASS" else "review"
        frame_results.append({"index": idx, "status": status})
        time.sleep(1)

    # 拼接 Grid
    cols = 3
    grid_path = None
    if framed_images:
        grid_img = build_grid(framed_images, cols=cols)
        grid_path = OUTPUT_DIR / f"storyboard_grid_{total}frames.jpg"
        grid_img.save(grid_path, format="JPEG", quality=92)
        print(f"[Grid] Saved: {grid_path}")

    succeeded = sum(1 for r in frame_results if r["status"] == "passed")
    review = [r["index"] for r in frame_results if r["status"] == "review"]
    failed = [r["index"] for r in frame_results if r["status"] == "failed"]
    append_log({
        "run_topic": TOPIC,
        "event": "run_summary",
        "total_frames": total,
        "succeeded": succeeded,
        "needs_review": len(review),
        "failed": len(failed),
        "review_frames": review,
        "failed_frames": failed,
        "elapsed_seconds": round(time.time() - run_started, 1),
        "grid_file": grid_path.name if grid_path else None,
    })
    print(f"[Done] {succeeded}/{total} passed, {len(review)} need review, {len(failed)} failed. "
          f"Output directory: {OUTPUT_DIR.resolve()}")
    if review:
        print(f"[Review] Check these frames by eye: {review}")
    print(f"[Log] Generation log appended to: {LOG_PATH.resolve()}")


if __name__ == "__main__":
    main()
```

---

### Step 5：填入分鏡資料並執行

在執行前，將腳本中的佔位符替換為實際值：

**替換 `{TOPIC}`**：填入分鏡腳本的主題文字。

**替換 `{STORYBOARDS_JSON}`**：將解析出的分鏡腳本轉為 JSON 陣列，結構如下：
```json
[
  {
    "index": 1,
    "title": "開場引導",
    "composition": "（畫面構圖英文翻譯）",
    "action": "（重點動作英文翻譯）",
    "references": [],
    "characters": ["工程師小陳"]
  },
  {
    "index": 3,
    "title": "場域偵測",
    "composition": "（畫面構圖英文翻譯）",
    "action": "（重點動作英文翻譯）",
    "references": [
      "C:/path/to/reference_photo_1.jpg",
      "C:/path/to/reference_photo_2.jpg"
    ],
    "characters": ["工程師小陳", "AI助手機器人"]
  },
  ...
]
```

> `composition` 與 `action` 欄位必須翻譯為英文再填入，因為圖片生成 API 對英文提示詞的理解效果最佳。
> `references`：若該分鏡的「畫面構圖」文字中標註了實景參考照片路徑（如「參考 "xxx.jpg"」），將這些路徑（絕對路徑）填入此陣列；
> 沒有參考照片的分鏡填 `[]`。有 `references` 的分鏡會以 image+text 條件生成（保留參考照片的真實場景與構圖），
> 沒有的分鏡則以純文字 prompt 生成——兩者的 ART_STYLE 差異見 Step 3。
> `characters`：若該分鏡出現了 Step 3.5 建立的任一角色/物品，將其 `name`（須與 `character_bible.json`
> 中的 `name` 完全一致）填入此陣列；沒有重複出現角色/物品的分鏡填 `[]`。有 `characters` 的分鏡會把對應的
> 基準圖一併作為 image+text 條件輸入，強制模型維持相同外觀（見 Step 3.5）。

執行腳本（`generate_storyboard.py` 位於共用 storyboard 資料夾內，例如 `storyboard/`、`storyboard001/`）：

**Gemini 引擎（預設）：**
```bash
pip install google-genai pillow -q
python storyboard/generate_storyboard.py
```

**OpenAI 引擎（備選）：**
```bash
pip install openai pillow -q
python storyboard/generate_storyboard.py
```

> 請將上方路徑中的 `storyboard/` 替換為本次實際使用的資料夾名稱。

---

### Step 6：輸出結果說明

執行成功後，共用 storyboard 資料夾（例如 `storyboard/`、`storyboard001/`）將包含：

| 檔案 | 說明 |
|---|---|
| `storyboard_panel_01.jpg` | 第 1 個分鏡的**乾淨圖卡**（無標題列，供 storyboard-video 作為 image-to-video 參考圖） |
| `storyboard_panel_02.jpg` | 第 2 個分鏡的乾淨圖卡 |
| … | … |
| `frame_01_標題.jpg` | 第 1 個分鏡圖卡（**含標題列**，供人工檢視與 Grid） |
| `frame_02_標題.jpg` | 第 2 個分鏡圖卡（含標題列） |
| … | … |
| `storyboard_grid_Nframes.jpg` | N 個分鏡拼接的完整總覽圖 |
| `character_bible.json` | **角色/物品一致性基準清單**（Step 3.5 產出，若有跨分鏡重複角色/物品才會存在） |
| `character_refs/` | 基準圖資料夾，內含每個角色/物品的 `.jpg` 基準參考圖 |
| `generation_log.jsonl` | **生成紀錄**，每個分鏡一行 JSON，另含每次執行的總結行；採 append 模式累積歷史，供後續查核與統計（詳見下方「生成紀錄 Log」章節） |

Grid 排列規則：**由上到下、由左至右**，每列 3 張（3、6、9、12、15 張均適配）。

---

### 生成紀錄 Log（generation_log.jsonl）

每次執行腳本時，`generate_storyboard.py` 會以**附加（append）**方式將紀錄寫入共用
storyboard 資料夾內的 `generation_log.jsonl`——每行一筆 JSON，不會覆蓋先前執行留下的
歷史，方便跨多次執行查核與統計（例如哪個分鏡最常驗證失敗、哪次執行耗時最長）。

**每個分鏡一行，欄位如下：**

| 欄位 | 說明 |
|---|---|
| `timestamp` | 該分鏡完成處理的時間（ISO 8601，本機時間） |
| `run_topic` | 本次執行的主題（對應分鏡腳本 `TOPIC`） |
| `frame_index` | 分鏡編號 |
| `frame_title` | 分鏡標題 |
| `engine` | 使用的引擎（`gemini` 或 `openai`） |
| `model` | 實際呼叫的模型名稱（`gemini-3.1-flash-image` 或 `gpt-image-2`） |
| `has_reference` | 該分鏡是否附有場景參考照片（image+text 條件生成） |
| `has_characters` | 該分鏡是否附有角色/物品一致性基準圖（來自 `character_bible.json`） |
| `attempts` | 本分鏡實際嘗試次數（含生成失敗與驗證失敗的重試，上限 `MAX_RETRY`=3） |
| `verification_history` | 每次嘗試的結果列表，依序為 `PASS`／`FAIL`（繁中驗證未通過）／`ERROR`（生成本身失敗）／`UNVERIFIED`（驗證呼叫失敗，圖片保留待人工檢查） |
| `success` | 最終是否成功（最後一次嘗試通過繁中驗證），`false` 代表該分鏡被跳過，或圖片需人工檢查 |
| `panel_file` | 輸出的乾淨圖卡檔名（`storyboard_panel_XX.jpg`），全部嘗試失敗時為 `null` |
| `titled_file` | 輸出的含標題圖卡檔名（`frame_XX_標題.jpg`），全部嘗試失敗時為 `null` |
| `error` | 若曾發生生成例外，記錄最後一次的錯誤訊息；否則為 `null` |

**每次執行結尾額外寫入一行總結（`event: "run_summary"`）：**

| 欄位 | 說明 |
|---|---|
| `event` | 固定為 `"run_summary"`，用以和逐分鏡紀錄區分 |
| `total_frames` | 本次執行的分鏡總數 |
| `succeeded` / `needs_review` / `failed` | 驗證通過／有圖但未通過或無法驗證／沒有產出圖片的分鏡數 |
| `review_frames` / `failed_frames` | 對應的分鏡編號 |
| `elapsed_seconds` | 本次執行總耗時（秒） |
| `grid_file` | 輸出的 Grid 總覽圖檔名；若全部分鏡失敗則為 `null` |

> 查詢範例（PowerShell）：`Get-Content storyboard/generation_log.jsonl | ConvertFrom-Json | Where-Object { $_.success -eq $false }` 可列出所有失敗紀錄。

> **檔名對接約定：** 每個分鏡會輸出**兩個**檔案 ——
> `storyboard_panel_XX.jpg`（無標題列的乾淨圖，storyboard-video 的輸入）與
> `frame_XX_標題.jpg`（含標題列，供人工檢視／Grid）。
> storyboard-video 只讀取 `storyboard_panel_XX.jpg`，故編號 `XX` 必須與分鏡 index 一致（兩位補零）。

---

## 引擎比較

| 項目 | Gemini（預設） | OpenAI（備選） |
|---|---|---|
| 模型 | `gemini-3.1-flash-image` | `gpt-image-2` |
| 驗證模型 | `gemini-3.1-flash-image`（Vision） | `gpt-4o`（Vision） |
| API Key 環境變數 | `GEMINI_API_KEY`（或 `GOOGLE_API_KEY`） | `OPENAI_API_KEY` |
| Python 套件 | `google-genai` | `openai` |
| 輸出解析度 | 2K（16:9） | 2K（2048×1152，16:9） |
| 輸出格式 | JPEG | JPEG |
| 成本 | 較低 | 較高 |

> 使用者可於對話中指定「用 OpenAI」或「用 Gemini」切換引擎。腳本內以環境變數自動判斷，
> 優先使用 `GEMINI_API_KEY`／`GOOGLE_API_KEY`（Gemini），若無則退回 `OPENAI_API_KEY`（OpenAI）。

---

## 品質保證規則

| 規則 | 說明 |
|---|---|
| 設計系統優先 | 優先讀取共用資料夾內的 `storyboard_style.json`（storyboard-style 技能輸出），與 storyboard-video 共用同一份 GLOBAL_STYLE／色票／標題樣式；找不到才退回本技能的局部判斷 |
| 全局風格一致 | 所有分鏡使用相同 GLOBAL_STYLE 前綴，確保畫風、色調統一 |
| 角色/物品一致性 | 跨分鏡重複出現的角色/物品，於 Step 3.5 建立 `character_bible.json` + 基準圖；該分鏡標記 `characters` 後，基準圖會作為 image+text 條件輸入並在 prompt 中明確要求「維持與基準圖完全相同的臉部/服裝/顏色/比例」，避免每格各自重新詮釋外觀 |
| 參考照片保真 | 有 `references` 的分鏡以 image+text 條件生成；當設計系統為 `semi_realistic_hud` 家族時，prompt 禁用 `flat`/`cartoon`/`2D vector` 等字眼，避免真實場景被重畫成扁平插畫，確保與參考照片的場景/構圖/物件一致 |
| 標題不遮圖 | 標題列附加於圖片上方，不覆蓋畫面內容 |
| 旁白不入圖 | Prompt 明確要求 no narration text，旁白僅存於腳本文字 |
| 繁體中文驗證 | 每張圖連同四張放大局部由 Vision 模型逐一檢查文字，含簡體字或亂碼則重新生成，至多 3 次 |
| 圖以圖為主 | Prompt 強調 image-dominant，僅允許畫面內自然出現的標籤/標示以繁體中文呈現 |
| 文字以標題為主 | 畫面內文字僅限精簡標題/標籤詞彙（2-6字），字體大且清晰；禁止生成敘述性完整句子或小字體說明文字，詳細描述僅存於分鏡腳本文字 |
| 無 Emoji 日誌 | Python 腳本所有 print 輸出不含 Emoji 字元 |
| JPEG 輸出 | 所有圖片以 JPEG 格式儲存，quality=92 |
| 檔名對接 | 每個分鏡輸出乾淨圖 `storyboard_panel_XX.jpg`（供 storyboard-video）與含標題圖 `frame_XX_標題.jpg`（供檢視／Grid）；panel 不含標題列 |
| 生成紀錄留存 | 每次執行以 append 方式寫入 `generation_log.jsonl`（時間、引擎/模型、重試次數、繁中驗證結果、成功與否、輸出檔名），供後續查核與統計，詳見「生成紀錄 Log」章節 |

---

## 錯誤處理

| 錯誤情境 | 處理方式 |
|---|---|
| API Key 無效 | 停止並提示使用者重新提供 |
| 分鏡腳本不存在 | 提示先執行 storyboard-design |
| 角色/物品基準圖生成失敗 | 印出警告，該角色/物品不寫入 `character_bible.json`，對應分鏡自動退回純文字 `[CHARACTER]` 描述繼續生成，不中斷流程 |
| 圖片生成 API 失敗 | 印出錯誤訊息，跳過該分鏡，繼續處理其餘分鏡；該分鏡於 `generation_log.jsonl` 中記為 `success: false`，`error` 欄位記錄錯誤訊息 |
| 驗證 API 呼叫失敗 | 只重試驗證（不重新生圖）；仍失敗則保留圖片、記為 `UNVERIFIED`，繼續下一個分鏡 |
| 驗證 3 次仍失敗 | 使用第 3 次生成的圖，並在終端機警告；`generation_log.jsonl` 中該分鏡 `success: false`，`verification_history` 記錄每次嘗試結果 |
| 字型找不到 | 退回 PIL 預設字型，不中斷流程 |
| Pillow 未安裝 | 腳本開頭自動提示安裝指令 |
| `google-genai` 未安裝 | 提示 `pip install google-genai` |

---

## 完成後

輸出完整路徑並詢問使用者：
> 「分鏡圖卡已生成完畢（使用 {引擎名稱}），個別圖卡與 Grid 總覽圖均儲存於共用 storyboard 資料夾（例如 storyboard/、storyboard001/）。本次生成紀錄已附加寫入 `generation_log.jsonl`（含每個分鏡的時間、模型、繁中驗證結果與成功與否），方便日後查核統計。是否需要調整畫風、色調、或重新生成特定分鏡？」

若生成時發現共用資料夾內沒有 `storyboard_style.json`（本技能是以局部判斷邏輯生成），
額外提醒使用者：
> 「這次圖卡是用本技能內建的風格判斷生成的。若接下來要生成 storyboard-video 影片，
> 建議先執行 storyboard-style 技能建立共用設計系統，避免圖卡與影片風格不一致。」

若本次有建立或沿用 `character_bible.json`（即腳本中偵測到跨分鏡重複出現的角色/物品），
額外提醒使用者：
> 「本次已為重複出現的角色/物品（{角色/物品名稱列表}）建立一致性基準圖
> （`character_bible.json` + `character_refs/`），後續重新生成或補拍分鏡時會自動沿用，
> 以維持外觀一致。若基準圖本身畫得不理想，可刪除 `character_bible.json` 讓下次執行重新生成，
> 或直接替換 `character_refs/` 內對應的圖片檔案。」

保留 `generate_storyboard.py` 於共用 storyboard 資料夾內，方便使用者日後修改參數後重新執行。
