---
name: storyboard-bgm
description: |
  根據 storyboard-design 輸出的分鏡腳本分析情緒與主題，呼叫 Gemini Lyria 3 API 生成配合影片長度的純器樂背景音樂，
  再以 ffmpeg 將 BGM 混入 storyboard-narration 輸出的完整影片（storyboard_final.mp4），輸出含背景音樂的最終影片。

  當使用者提到「背景音樂」、「BGM」、「配樂」、「幫影片加音樂」、「生成背景樂」、「add background music」、
  「Lyria」、「音樂生成」，或分鏡影片/旁白影片完成後要求加入背景配樂時，務必使用此技能。
  即使使用者只說「幫我加音樂」或「讓影片有背景音樂」也應觸發。
---

# 分鏡背景音樂生成技能（Storyboard BGM Generation Skill）

## 任務概述

解析對話中的 storyboard-design 分鏡腳本，提取情感基調與敘事情境，
以 Gemini Lyria 3 API 生成純器樂背景音樂（無人聲）。
音樂總長略長於 `storyboard_final.mp4`，確保結尾不截斷。
最後以 ffmpeg 將 BGM 低音量混入 `storyboard_final.mp4`，輸出 `storyboard_final_bgm.mp4`。

---

## 輸出目錄規則（所有 storyboard 技能共用）

本技能產生的**所有檔案**（`storyboard_bgm.py`、`bgm_raw.*`、
`storyboard_bgm.wav`、`storyboard_final_bgm.mp4`…）以及讀取的輸入影片
（`storyboard_final.mp4`），都位於與 storyboard-design 相同的**共用資料夾**內。

- 基底名稱為 `storyboard`；若已存在則以連號尾數區分：`storyboard001`、`storyboard002`、…
- 本技能屬於**下游技能**，沿用**最新**的既有資料夾（`create_new=False`）。
- 作法：將 `storyboard_bgm.py` 寫入該資料夾，腳本開頭 `os.chdir()`
  至自身所在目錄，之後所有相對路徑（音檔、影片）都會落在該資料夾內。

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

---

## 步驟流程

### Step 1：確認環境

確認以下兩項：
1. `GEMINI_API_KEY` 環境變數已設定（未設定時讀 `GOOGLE_API_KEY`）
2. `storyboard_final.mp4` 存在於工作目錄（storyboard-narration 的輸出）

若任一項缺失，停止並提示：

```
錯誤：GEMINI_API_KEY（或 GOOGLE_API_KEY）環境變數未設定。
請設定後再執行：export GEMINI_API_KEY="AIza..."
```

```
錯誤：找不到 storyboard_final.mp4。
請先執行 storyboard-narration 技能，生成含旁白的完整影片。
```

---

### Step 2：解析分鏡腳本，建立音樂描述 Prompt

從對話中讀取 storyboard-design 的分鏡腳本，分析以下維度：

**2a. 識別主題類型**

| 主題類型 | 判斷依據 | 音樂風格方向 |
|---|---|---|
| 教育／科普 | 說明性構圖、步驟示範、圖表 | 輕快正向的器樂，鋼琴＋輕弦樂 |
| 商業／行銷 | 品牌色彩、產品特寫、成果展示 | 現代感企業配樂，動感節奏＋輕電子元素 |
| 歷史／敘事 | 場景全景、時間軸、人物情感 | 情感豐富的管弦樂，緩慢鋪陳 |
| 技術／數據 | 資料視覺化、程式碼、系統圖 | 科技感電子氛圍樂，中性沉穩 |
| 社會／人文 | 情感場景、人際關係、社會議題 | 溫暖感人的鋼琴＋弦樂，引發共鳴 |

**2b. 分析情緒曲線**

逐一檢視分鏡的旁白與構圖描述，判斷整體情緒走向：
- 開場是否需要引人入勝的序奏？
- 中段有無需要張力的轉折？
- 結尾是否需要昇華或號召？

**2c. 建立音樂 Prompt**

將分析結果組合成英文 Prompt，格式如下：

```
Instrumental background music only, absolutely no vocals or singing.
[風格描述：e.g., Warm and uplifting orchestral piece with piano and strings]
[情緒走向：e.g., Opens gently, builds emotional depth in the middle, and ends with a sense of hope and resolution]
[禁止項目：] No lyrics, no voice, no spoken words, purely instrumental.
[時長：] Approximately [N+5] seconds long.
Suitable as background music for an educational/corporate/documentary video.
```

> **[N+5] 秒**：N 為影片總時長（秒），+5 秒確保音樂略長於影片。

---

### Step 3：確認音樂長度（單次呼叫）

每支影片只呼叫 Lyria 3 Pro **一次**，整首生成，避免多段各自作曲造成曲風與節奏不連貫。
目標長度為影片時長 + 5 秒，寫在 Prompt 中。實際長度不一定符合要求：
過長則裁切，過短則由同一首循環補足，不再追加 API 呼叫。

---

### Step 4：生成 Python 腳本並儲存為 storyboard_bgm.py

**程式碼生成規則：**
- 所有 `print()` 日誌不得含有 Emoji，使用 `[OK]`、`[FAIL]`、`[ERROR]`、`[DONE]`、`[START]`、`[INFO]`
- 程式碼註解不得含有 Emoji
- 生成後 `storyboard_bgm.py` 不得刪除

**完整程式碼範本：**

```python
import os
import sys
import json
import base64
import subprocess
import requests
from pathlib import Path

sys.stdout.reconfigure(encoding="utf-8")

# Switch to the script's own directory (the shared storyboard folder) so the
# input video and all output audio/videos live in the same folder.
os.chdir(Path(__file__).resolve().parent)

# -------------------------------------------------------------------
# Configuration
# -------------------------------------------------------------------
GEMINI_API_KEY = os.environ.get("GEMINI_API_KEY") or os.environ.get("GOOGLE_API_KEY")
if not GEMINI_API_KEY:
    print("[ERROR] GEMINI_API_KEY / GOOGLE_API_KEY is not set.")
    sys.exit(1)

LYRIA_URL = (
    "https://generativelanguage.googleapis.com/v1beta"
    "/models/lyria-3-pro-preview:generateContent"
)

INPUT_VIDEO = "storyboard_final.mp4"
BGM_OUTPUT  = "storyboard_bgm.wav"
FINAL_OUTPUT = "storyboard_final_bgm.mp4"

# -------------------------------------------------------------------
# Music prompt (filled in by storyboard-bgm skill based on script)
# -------------------------------------------------------------------
MUSIC_PROMPT = """
Instrumental background music only, absolutely no vocals or singing.
[FILL_IN_MUSIC_DESCRIPTION]
No lyrics, no voice, no spoken words, purely instrumental.
Approximately [FILL_IN_DURATION] seconds long.
Suitable as background music for a video presentation.
"""

BGM_VOLUME = 0.18  # BGM volume relative to narration (0.0 - 1.0)
FADE_OUT_SECONDS = 3.0  # BGM fades out over the end of the video
PEAK_LIMIT = 0.85  # about -1.4 dBFS, leaves headroom for AAC encoding


# -------------------------------------------------------------------
# Utilities
# -------------------------------------------------------------------

def get_duration(path):
    cmd = [
        "ffprobe", "-v", "quiet",
        "-print_format", "json",
        "-show_streams", path
    ]
    out = subprocess.check_output(cmd)
    data = json.loads(out)
    for stream in data.get("streams", []):
        if "duration" in stream:
            return float(stream["duration"])
    return 0.0


def generate_bgm(prompt):
    print("  [INFO] Calling Lyria API...")
    headers = {
        "x-goog-api-key": GEMINI_API_KEY,
        "Content-Type": "application/json",
    }
    payload = {
        "contents": [{
            "parts": [{"text": prompt}]
        }],
        "generationConfig": {
            "responseModalities": ["AUDIO", "TEXT"]
        }
    }
    resp = requests.post(LYRIA_URL, headers=headers, json=payload, timeout=180)
    resp.raise_for_status()
    data = resp.json()

    candidates = data.get("candidates", [])
    for candidate in candidates:
        parts = candidate.get("content", {}).get("parts", [])
        for part in parts:
            inline = part.get("inlineData", {})
            mime = inline.get("mimeType", "")
            if mime.startswith("audio/"):
                audio_bytes = base64.b64decode(inline["data"])
                ext = mime.split("/")[-1].split(";")[0]
                raw_path = f"bgm_raw.{ext}"
                Path(raw_path).write_bytes(audio_bytes)
                print(f"  [OK] Raw BGM saved -> {raw_path} ({len(audio_bytes)} bytes)")
                return raw_path
    raise RuntimeError("No audio found in Lyria response")


def fit_audio(input_path, output_path, target_duration):
    """Trim to target_duration; loop the same track if it is shorter."""
    cmd = [
        "ffmpeg", "-y",
        "-stream_loop", "-1",
        "-i", input_path,
        "-t", str(target_duration),
        "-c:a", "pcm_s16le",
        output_path
    ]
    subprocess.run(cmd, check=True, capture_output=True)
    print(f"  [OK] Fitted to {target_duration:.2f}s -> {output_path}")


def mix_bgm_into_video(video_path, bgm_path, output_path, bgm_volume, video_duration):
    fade = min(FADE_OUT_SECONDS, video_duration)
    filter_complex = (
        f"[1:a]volume={bgm_volume:.4f},apad,atrim=end={video_duration:.6f},"
        f"afade=t=out:st={video_duration - fade:.6f}:d={fade:.6f}[bgm];"
        f"[0:a][bgm]amix=inputs=2:duration=first:normalize=0,"
        f"alimiter=limit={PEAK_LIMIT}:level=disabled[aout]"
    )
    cmd = [
        "ffmpeg", "-y",
        "-i", video_path,
        "-i", bgm_path,
        "-filter_complex", filter_complex,
        "-map", "0:v",
        "-map", "[aout]",
        "-c:v", "copy",
        "-c:a", "aac",
        "-pix_fmt", "yuv420p",
        output_path
    ]
    subprocess.run(cmd, check=True)
    print(f"[OK] BGM mixed into video -> {output_path}")


# -------------------------------------------------------------------
# Main
# -------------------------------------------------------------------

def main():
    if not Path(INPUT_VIDEO).exists():
        print(f"[ERROR] {INPUT_VIDEO} not found. Run storyboard-narration first.")
        sys.exit(1)

    print(f"[START] Reading video duration: {INPUT_VIDEO}")
    video_duration = get_duration(INPUT_VIDEO)
    print(f"  [INFO] Video duration: {video_duration:.2f}s")

    target_bgm_duration = video_duration + 5.0
    print(f"  [INFO] Target BGM duration: {target_bgm_duration:.2f}s")

    # One Lyria call for the whole video, so style and tempo stay consistent
    print("[START] Generating BGM via Lyria API...")
    try:
        raw_bgm = generate_bgm(MUSIC_PROMPT)
    except Exception as e:
        print(f"[ERROR] BGM generation failed, aborting: {e}")
        sys.exit(1)

    print("[START] Fitting BGM to target length...")
    fit_audio(raw_bgm, BGM_OUTPUT, target_bgm_duration)

    actual_bgm_duration = get_duration(BGM_OUTPUT)
    print(f"  [INFO] Final BGM duration: {actual_bgm_duration:.2f}s")

    # Mix into video
    print("[START] Mixing BGM into video...")
    mix_bgm_into_video(INPUT_VIDEO, BGM_OUTPUT, FINAL_OUTPUT, BGM_VOLUME, video_duration)

    # Verify output
    final_duration = get_duration(FINAL_OUTPUT)
    verify = json.loads(subprocess.check_output([
        "ffprobe", "-v", "quiet", "-show_streams", "-select_streams", "v:0",
        "-print_format", "json", FINAL_OUTPUT
    ]))
    pix_fmt = verify["streams"][0].get("pix_fmt", "unknown")

    print(f"\n[DONE] {FINAL_OUTPUT}")
    print(f"[DONE] duration={final_duration:.2f}s | pix_fmt={pix_fmt} | bgm_volume={BGM_VOLUME}")
    print(f"[DONE] BGM file preserved: {BGM_OUTPUT}")
    print(f"[DONE] Script preserved: storyboard_bgm.py")


if __name__ == "__main__":
    main()
```

---

### Step 5：填入腳本資料並執行

**5a. 根據 Step 2 的分析填入 `MUSIC_PROMPT`**

從分鏡腳本提取主題、情緒與敘事走向，替換 `MUSIC_PROMPT` 中的佔位符。

完整的 `MUSIC_PROMPT` 範例（教育類）：
```python
MUSIC_PROMPT = """
Instrumental background music only, absolutely no vocals or singing.
Warm and uplifting orchestral piece featuring piano and strings.
Opens with a gentle, curious melody; builds emotional warmth and clarity in the middle
as concepts are explained; ends with an inspiring, hopeful resolution.
No lyrics, no voice, no spoken words, purely instrumental.
Approximately 65 seconds long.
Suitable as background music for an educational documentary video.
"""
```

**5b. 設定 `BGM_VOLUME`**

依旁白影片是否有明顯旁白來調整比例：

| 情境 | 建議 BGM_VOLUME |
|---|---|
| 有清晰旁白（storyboard_final.mp4 含 TTS） | `0.15` ~ `0.20` |
| 無旁白、僅影像 | `0.60` ~ `0.80` |
| 旁白較少 | `0.25` ~ `0.35` |

**5c. 儲存並執行**

將 `storyboard_bgm.py` 儲存至**共用 storyboard 資料夾**內後執行
（`storyboard/` 替換為實際資料夾名稱）：

```bash
python storyboard/storyboard_bgm.py
```

若缺少套件：
```bash
pip install requests
```

---

## 輸出檔案

| 檔案 | 說明 |
|---|---|
| `bgm_raw.*` | Lyria API 生成的原始音檔（副檔名依回傳格式） |
| `storyboard_bgm.wav` | 裁切至目標長度的最終 BGM |
| `storyboard_final_bgm.mp4` | 含旁白＋背景音樂的最終完整影片（yuv420p） |
| `storyboard_bgm.py` | 保留的程式碼，不自動刪除 |

---

## 輸出原則

1. **無人聲**：MUSIC_PROMPT 明確要求 `no vocals`、`no voice`、`no spoken words`，禁止任何人聲元素
2. **略長於影片**：BGM 目標長度為影片時長 + 5 秒，防止結尾音樂截斷感
3. **音量平衡**：BGM 以低音量（預設 0.18）混入，不遮蓋旁白，使用 `amix` 保留原始旁白動態
4. **單次生成**：整支影片只呼叫一次 Lyria；長度不足時以同一首循環補足
5. **yuv420p**：最終輸出影片視訊流以 `-c:v copy` 保留原始編碼，僅重新編碼音軌
6. **保留程式碼**：`storyboard_bgm.py` 執行後不刪除
7. **無 Emoji 日誌**：所有 `print()` 與程式碼註解一律使用純文字標籤
8. **共用資料夾**：輸入影片與所有輸出音檔、影片、程式碼均存放於共用 storyboard 資料夾（`storyboard`／`storyboardNNN`）內

---

## 注意事項

### Lyria API 行為

- `lyria-3-pro-preview` 一次可生成整首曲子，實際長度依 Prompt 而異，不一定等於要求秒數
- 回傳格式：`candidates[0].content.parts[N].inlineData.mimeType` 為 `audio/wav` 或 `audio/mp3`，`data` 欄位為 base64 編碼
- 若回傳中無音訊，檢查是否觸發安全過濾（含人聲關鍵詞或不當主題）
- API 呼叫 timeout 建議設為 180 秒（生成耗時較長）

### ffmpeg 音訊混合

- `amix=inputs=2:duration=first` 確保輸出長度等於影片長度
- 必須保留 `normalize=0`，否則 `amix` 會把旁白音量壓低約 6 dB；`alimiter` 上限 0.85 用於防止疊加與 AAC 編碼後爆音
- `afade` 讓 BGM 在影片最後 3 秒淡出（`FADE_OUT_SECONDS`），避免硬切；旁白不受影響
- BGM 以 `apad` 補長至影片長度（當 BGM 生成長度不足時備援）

### 錯誤處理

- 若 Lyria API 呼叫失敗，輸出錯誤訊息並中止，不修改原始影片
- 若 `storyboard_final.mp4` 不存在，明確提示先執行 storyboard-narration 技能

---

## 完成後

輸出完成後，向使用者說明：
> 「背景音樂已生成並混入影片！最終影片為 `storyboard_final_bgm.mp4`，BGM 音量設為旁白的 18%。若需要調整音量比例、更換音樂風格，或重新生成特定段落，請告訴我。」
