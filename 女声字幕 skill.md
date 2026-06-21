---
name: female-voice-subtitle-video
description: "女声(AriaNeural)字幕视频自动生成：海景背景+缓慢平移+商业级多层BGM+字幕语音同步。全流程参数配置，新电脑直接用。"
version: 1.0.0
---

# 女声字幕视频 Skill — 完整配置文档

在任意一台 Mac 上从零配置到出片，按这个文档一步步走。

---

## 一、环境安装（新电脑只做一次）

### 1. Node.js v18+
```bash
brew install node
node --version  # 确认 v18+
```

### 2. FFmpeg
```bash
brew install ffmpeg
ffmpeg -version
```

### 3. Python 3.11 + edge-tts
```bash
brew install python@3.11
pip3 install edge-tts
python3 -c "import edge_tts; print('OK')"
```

### 4. Remotion（不需要全局装，项目内自动拉）
首次渲染时会自动下载 Chromium（约200MB），耐心等。

---

## 二、项目搭建（复制这套结构）

### 目录结构
```
my-video/
├── package.json
├── tsconfig.json
├── remotion.config.ts
├── gen_voice.py          ← 女声配音+时间戳生成
├── gen_bgm.py            ← 商业级BGM生成
├── src/
│   ├── Root.tsx
│   ├── Composition.tsx
│   └── timings.json      ← 脚本自动生成
├── public/
│   └── bg/
│       └── seascape.png  ← 背景图（换成你自己的）
├── audio/
│   └── bgm/              ← BGM输出目录
└── out/                  ← 视频输出
```

### package.json
```json
{
  "name": "female-voice-video",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "render": "npx remotion render src/Root.tsx WordVideo out/video.mp4 --codec=h264 --crf=20 --concurrency=4 --timeout=60000",
    "dev": "npx remotion studio src/Root.tsx"
  },
  "dependencies": {
    "remotion": "latest",
    "@remotion/cli": "latest",
    "react": "18.3.1",
    "react-dom": "18.3.1"
  },
  "devDependencies": {
    "@types/react": "18.3.3"
  }
}
```

安装依赖：
```bash
npm install
```

### tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "node",
    "jsx": "react-jsx",
    "esModuleInterop": true,
    "skipLibCheck": true,
    "strict": false,
    "noEmit": true
  },
  "include": ["src/**/*"]
}
```

### remotion.config.ts
```ts
import {Config} from '@remotion/cli/config';
Config.setVideoImageFormat('jpeg');
Config.setOverwriteOutput(true);
Config.setConcurrency(4);
```

---

## 三、核心代码文件

### src/Root.tsx
```tsx
import {registerRoot, Composition} from 'remotion';
import {WordVideo} from './Composition';
import timingsData from './timings.json';

registerRoot(() => {
  return (
    <Composition
      id="WordVideo"
      component={WordVideo}
      durationInFrames={timingsData.total_frames}
      fps={timingsData.fps}
      width={1080}
      height={1920}
    />
  );
});
```

### src/Composition.tsx
```tsx
import {AbsoluteFill, useCurrentFrame, useVideoConfig, interpolate, Img, staticFile} from 'remotion';
import timingsData from './timings.json';

const SENTENCES = timingsData.sentences;

// ========== 背景：海景图缓慢上下平移 ==========
const CinematicBackground: React.FC<{frame: number; fps: number}> = ({frame, fps}) => {
  const currentTime = frame / fps;
  const totalDur = timingsData.total_duration;
  const progress = currentTime / totalDur;

  // 正弦曲线平移：先下后上，平滑无缝
  const translateY = -80 + Math.sin(progress * Math.PI) * 160;
  const scale = 1.12; // 固定放大，保证平移时边缘不露白

  return (
    <AbsoluteFill>
      <div style={{
        position: 'absolute',
        inset: '-12%',
        transform: `scale(${scale}) translateY(${translateY}px)`,
      }}>
        <Img
          src={staticFile('bg/seascape.png')}
          style={{width: '100%', height: '100%', objectFit: 'cover'}}
        />
      </div>
      {/* 暗化层：保证白色字幕清晰可读 */}
      <div style={{
        position: 'absolute',
        inset: 0,
        background: 'linear-gradient(180deg, rgba(0,0,0,0.5) 0%, rgba(0,0,0,0.15) 30%, rgba(0,0,0,0.15) 60%, rgba(0,0,0,0.65) 100%)',
      }} />
    </AbsoluteFill>
  );
};

// ========== 字幕：整句出现/消失，与语音同步 ==========
const Subtitle: React.FC<{frame: number; fps: number}> = ({frame, fps}) => {
  const currentTime = frame / fps;

  // 从真实时间戳找当前句子
  let currentSent = SENTENCES[0];
  for (let i = SENTENCES.length - 1; i >= 0; i--) {
    if (currentTime >= SENTENCES[i].start) {
      currentSent = SENTENCES[i];
      break;
    }
  }

  // 淡入：句子开始后0.15秒内
  const fadeIn = interpolate(
    currentTime - currentSent.start,
    [0, 0.15],
    [0, 1],
    {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'}
  );
  // 淡出：句子结束前0.15秒内
  const fadeOut = interpolate(
    currentSent.end - currentTime,
    [0, 0.15],
    [0, 1],
    {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'}
  );
  const opacity = Math.min(fadeIn, fadeOut);

  return (
    <AbsoluteFill style={{
      justifyContent: 'center',
      alignItems: 'center',
      padding: '0 60px',
      zIndex: 10,
    }}>
      <div style={{opacity, textAlign: 'center'}}>
        <span style={{
          display: 'inline-block',
          color: '#FFFFFF',
          fontSize: '72px',
          fontWeight: 900,
          fontFamily: 'Impact, "Arial Black", sans-serif',
          letterSpacing: '1px',
          lineHeight: 1.3,
          textShadow: '4px 4px 12px rgba(0,0,0,0.95), 0 0 30px rgba(0,0,0,0.5)',
        }}>
          {currentSent.text.toUpperCase()}
        </span>
      </div>
    </AbsoluteFill>
  );
};

// ========== 底部CTA ==========
const CTABar: React.FC<{frame: number}> = ({frame}) => {
  const fadeIn = interpolate(frame, [0, 20], [0, 1], {extrapolateRight: 'clamp'});
  return (
    <div style={{
      position: 'absolute',
      bottom: 140,
      left: '50%',
      transform: `translateX(-50%)`,
      opacity: fadeIn,
      textAlign: 'center',
      zIndex: 10,
    }}>
      <div style={{
        width: 80,
        height: 3,
        background: '#FFFFFF',
        borderRadius: 2,
        margin: '0 auto 12px',
        opacity: 0.7,
      }} />
      <div style={{
        color: '#BBBBBB',
        fontSize: '26px',
        fontFamily: 'Helvetica, Arial, sans-serif',
        fontWeight: 700,
        letterSpacing: '2px',
        textShadow: '2px 2px 4px rgba(0,0,0,0.9)',
      }}>
        ALL 50 MODELS — LINK IN BIO
      </div>
    </div>
  );
};

// ========== 主组件 ==========
export const WordVideo: React.FC = () => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  return (
    <AbsoluteFill style={{backgroundColor: '#000'}}>
      <CinematicBackground frame={frame} fps={fps} />
      <Subtitle frame={frame} fps={fps} />
      <CTABar frame={frame} />
    </AbsoluteFill>
  );
};
```

---

## 四、女声配音 + 时间戳生成

### gen_voice.py
```python
#!/usr/bin/env python3
"""
女声配音 + 时间戳生成
声音：en-US-AriaNeural（自信/有感情/美式女声）
"""
import asyncio, edge_tts, os, json, subprocess, math

# ====== 在这里改你的文案 ======
sentences = [
    "The most powerful person in the room",
    "is not the one who speaks first",
    "is not the one who speaks loudest",
    "is the one who speaks last",
    "While everyone else competes to be heard",
    "you sit back and observe",
    "Every word they say reveals their fears",
    "Their desires",
    "Their weaknesses",
    "Silence makes people uncomfortable",
    "So they fill it with truth",
    "When you finally speak",
    "your words carry the weight of everything you learned",
    "That is not patience",
    "That is strategy",
    "Most people talk because they are nervous",
    "You listen because you are calculating",
    "The person who asks the questions controls the conversation",
    "The person who answers reveals their hand",
    "Be the one who asks",
    "Never be the one who overshares",
    "Your silence is your weapon",
    "Your attention is your ammunition",
    "Use both wisely",
]
cta = "All 50 models. Link in bio."
# ====== 文案结束 ======

# ====== 声音配置 ======
VOICE = "en-US-AriaNeural"  # 自信女声
# 其他可选：
# en-US-AvaNeural     — Expressive/Caring 女声（温柔有感情）
# en-US-EmmaNeural    — Cheerful/Clear 女声（开朗清晰）
# en-US-JennyNeural   — Friendly/Comfort 女声（亲和力强）
# en-US-MichelleNeural — Pleasant 女声（平稳大气）
# en-GB-SoniaNeural   — 英式女声
# zh-CN-XiaoxiaoNeural — 中文女声（用这个时去掉.toUpperCase()）
# zh-CN-XiaoyiNeural   — 中文女声（活泼）

async def gen():
    audio_dir = "audio"
    os.makedirs(audio_dir, exist_ok=True)

    clips = []
    timings = []
    offset = 0.0

    for i, sent in enumerate(sentences):
        out = os.path.join(audio_dir, f"s_{i:03d}.mp3")
        await edge_tts.Communicate(sent, VOICE).save(out)
        r = subprocess.run(
            ["ffprobe", "-v", "quiet", "-show_entries", "format=duration",
             "-of", "default=noprint_wrappers=1:nokey=1", out],
            capture_output=True, text=True
        )
        dur = float(r.stdout.strip())

        timings.append({
            "text": sent,
            "words": sent.split(),
            "start": round(offset, 3),
            "end": round(offset + dur, 3),
            "duration": round(dur, 3),
            "word_timings": []
        })
        clips.append(out)
        offset += dur

    # CTA
    cta_out = os.path.join(audio_dir, "cta.mp3")
    await edge_tts.Communicate(cta, VOICE).save(cta_out)
    r = subprocess.run(
        ["ffprobe", "-v", "quiet", "-show_entries", "format=duration",
         "-of", "default=noprint_wrappers=1:nokey=1", cta_out],
        capture_output=True, text=True
    )
    cta_dur = float(r.stdout.strip())
    clips.append(cta_out)
    timings.append({
        "text": cta,
        "words": cta.split(),
        "start": round(offset, 3),
        "end": round(offset + cta_dur, 3),
        "duration": round(cta_dur, 3),
        "word_timings": []
    })
    offset += cta_dur

    # 合并音频
    cl = os.path.join(audio_dir, "concat.txt")
    with open(cl, "w") as f:
        for c in clips:
            f.write(f"file '{c}'\n")
    full = os.path.join(audio_dir, "narration.mp3")
    subprocess.run(
        ["ffmpeg", "-y", "-f", "concat", "-safe", "0", "-i", cl, "-c", "copy", full],
        capture_output=True
    )

    # 保存时间戳
    data = {
        "sentences": timings,
        "total_duration": round(offset, 3),
        "fps": 30,
        "total_frames": math.ceil(offset * 30)
    }
    with open("src/timings.json", "w") as f:
        json.dump(data, f, indent=2, ensure_ascii=False)

    print(f"声音: {VOICE}")
    print(f"时长: {offset:.1f}s | 帧数: {data['total_frames']}")
    print(f"音频: {full}")
    print(f"时间戳: src/timings.json")

asyncio.run(gen())
```

运行：
```bash
python3 gen_voice.py
```

---

## 五、商业级BGM生成

### gen_bgm.py
```python
#!/usr/bin/env python3
"""
商业级多层BGM生成（FFmpeg合成，零版权风险）
3种风格可选
"""
import subprocess, os

out_dir = "audio/bgm"
os.makedirs(out_dir, exist_ok=True)
DUR = 72  # 秒，跟视频时长一致

def gen_bgm(name, freqs, vols, extra_fx, master_vol):
    inputs = []
    for f in freqs:
        inputs.extend(["-f", "lavfi", "-i", f"sine=frequency={f}:duration={DUR}"])

    parts = []
    for i in range(len(freqs)):
        fx = extra_fx[i] if i < len(extra_fx) else ""
        parts.append(f"[{i}:a]volume={vols[i]}{fx}[l{i}]")

    amix = "".join(f"[l{i}]" for i in range(len(freqs)))
    parts.append(f"{amix}amix=inputs={len(freqs)}:duration=longest[mix]")
    parts.append(
        f"[mix]aecho=0.8:0.9:40|90|150:0.3|0.2|0.1,"
        f"bass=g=3:f=80,treble=g=-2:f=3000,"
        f"afade=t=in:st=0:d=3,"
        f"afade=t=out:st={DUR-4}:d=4,"
        f"volume={master_vol}[bgm]"
    )

    fc = ";".join(parts)
    out = os.path.join(out_dir, f"bgm_{name}.m4a")
    subprocess.run(["ffmpeg", "-y", *inputs, "-filter_complex", fc,
                    "-map", "[bgm]", "-c:a", "aac", "-b:a", "192k", out],
                   capture_output=True, text=True)
    if os.path.exists(out):
        print(f"  ✅ bgm_{name}.m4a ({os.path.getsize(out)//1024}KB)")

# ===== 风格1：深沉电影感（D小调）=====
print("1. Cinematic Authority (D minor)")
gen_bgm("cinematic_authority",
    [36.7, 73.4, 110, 146.8, 220],          # D1, D2, A2, D3, A3
    [0.45, 0.25, 0.15, 0.10, 0.06],          # 各层音量
    ["", ",aecho=0.7:0.6:60:0.3",
     ",tremolo=f=0.15:d=0.2",
     ",tremolo=f=0.12:d=0.15",
     ",tremolo=f=0.1:d=0.1"],
    0.55)

# ===== 风格2：神秘奢华（F#小调）=====
print("2. Dark Luxury (F# minor)")
gen_bgm("dark_luxury",
    [46.25, 92.5, 138.6, 185, 277.2],       # F#1, F#2, C#3, F#3, C#4
    [0.40, 0.22, 0.14, 0.10, 0.05],
    ["", ",aecho=0.6:0.5:80:0.25",
     ",tremolo=f=0.12:d=0.25",
     ",tremolo=f=0.1:d=0.2",
     ",tremolo=f=0.1:d=0.08"],
    0.50)

# ===== 风格3：史诗上升（A小调）=====
print("3. Epic Triumph (A minor)")
gen_bgm("epic_triumph",
    [27.5, 55, 82.4, 110, 164.8, 220],      # A0, A1, E2, A2, E3, A3
    [0.35, 0.30, 0.15, 0.12, 0.08, 0.05],
    ["", ",aecho=0.7:0.6:50:0.2",
     ",tremolo=f=0.2:d=0.3",
     ",tremolo=f=0.15:d=0.25",
     ",tremolo=f=0.12:d=0.2",
     ",tremolo=f=0.1:d=0.15"],
    0.50)
```

运行：
```bash
python3 gen_bgm.py
```

---

## 六、渲染 + 合成（最终出片）

### Step 1：渲染无声视频
```bash
npx remotion render src/Root.tsx WordVideo out/video.mp4 \
  --codec=h264 --crf=20 --concurrency=4 --timeout=60000
```

### Step 2：合成女声 + BGM
```bash
# 选一个BGM风格（cinematic_authority / dark_luxury / epic_triumph）
BGM=cinematic_authority

ffmpeg -y \
  -i out/video.mp4 \
  -i audio/narration.mp3 \
  -i audio/bgm/bgm_${BGM}.m4a \
  -filter_complex "[1:a]volume=1.0[voice];[2:a]volume=0.18[bgm];[voice][bgm]amix=inputs=2:duration=first:dropout_transition=0[aout]" \
  -map 0:v:0 -map "[aout]" \
  -c:v copy -c:a aac -b:a 192k \
  -shortest \
  out/final.mp4

echo "完成: out/final.mp4"
```

---

## 七、可调参数速查

### 女声声音
| 声音ID | 风格 | 改哪里 |
|--------|------|--------|
| en-US-AriaNeural | 自信有力量（默认） | gen_voice.py → VOICE |
| en-US-AvaNeural | 温柔有感情 | 同上 |
| en-US-EmmaNeural | 开朗清晰 | 同上 |
| en-US-JennyNeural | 亲和力强 | 同上 |
| zh-CN-XiaoxiaoNeural | 中文女声 | 同上，并去掉Composition.tsx里的.toUpperCase() |

### 字幕
| 参数 | 在哪里改 | 默认值 |
|------|---------|--------|
| 字体大小 | Composition.tsx Subtitle fontSize | 72px |
| 字体 | Composition.tsx fontFamily | Impact |
| 颜色 | Composition.tsx color | #FFFFFF |
| 字重 | Composition.tsx fontWeight | 900 |
| 字间距 | Composition.tsx letterSpacing | 1px |
| 淡入速度 | Composition.tsx fadeIn [0, 0.15] | 0.15秒 |
| CTA文案 | Composition.tsx CTABar | ALL 50 MODELS... |

### 背景
| 参数 | 在哪里改 | 默认值 |
|------|---------|--------|
| 背景图路径 | public/bg/ 目录 + Composition.tsx staticFile | bg/seascape.png |
| 平移幅度 | Composition.tsx translateY | -80 ~ +80px |
| 放大倍数 | Composition.tsx scale | 1.12 |
| 暗化强度 | Composition.tsx gradient rgba | 0.5/0.15/0.65 |

### BGM
| 参数 | 在哪里改 | 默认值 |
|------|---------|--------|
| BGM音量 | 合成命令 volume=0.18 | 0.18（18%） |
| 配音音量 | 合成命令 volume=1.0 | 1.0（100%） |
| BGM风格 | gen_bgm.py 调用不同的gen_bgm() | 3种可选 |
| 淡入时间 | gen_bgm.py afade t=in d=3 | 3秒 |
| 淡出时间 | gen_bgm.py afade t=out d=4 | 4秒 |

---

## 八、完整一键流程

把以上文件全部放好后，每次做新视频只需：

```bash
# 1. 改文案（编辑 gen_voice.py 的 sentences 列表）
# 2. 生成配音+时间戳
python3 gen_voice.py

# 3. 生成BGM（如果还没生成过就跳过）
python3 gen_bgm.py

# 4. 渲染视频
npx remotion render src/Root.tsx WordVideo out/video.mp4 \
  --codec=h264 --crf=20 --concurrency=4 --timeout=60000

# 5. 合成配音+BGM
BGM=cinematic_authority
ffmpeg -y \
  -i out/video.mp4 \
  -i audio/narration.mp3 \
  -i audio/bgm/bgm_${BGM}.m4a \
  -filter_complex "[1:a]volume=1.0[voice];[2:a]volume=0.18[bgm];[voice][bgm]amix=inputs=2:duration=first:dropout_transition=0[aout]" \
  -map 0:v:0 -map "[aout]" \
  -c:v copy -c:a aac -b:a 192k \
  -shortest \
  out/final.mp4

# 6. 打开看效果
open out/final.mp4
```

---

## 九、中文视频适配

如果做中文内容：

1. gen_voice.py 的 VOICE 改成：
   ```python
   VOICE = "zh-CN-XiaoxiaoNeural"  # 中文女声
   ```

2. Composition.tsx 的 Subtitle 里改：
   ```tsx
   fontFamily: '"PingFang SC", "STHeitiMedium.ttc", sans-serif',
   // 删掉 .toUpperCase()
   fontSize: '64px',  // 中文比英文宽，略小
   letterSpacing: '2px',
   ```

3. 文案改成中文列表：
   ```python
   sentences = [
       "房间里最有权力的人",
       "不是第一个说话的人",
       "不是说话最大声的人",
       "而是最后一个说话的人",
   ]
   ```

---

## 十、常见问题

**Q: 提示 "delayRender timeout"**
A: 渲染命令加 `--timeout=60000`。首次运行需下载Chromium。

**Q: 背景图不显示**
A: 图片必须放 `public/bg/` 目录，代码里用 `staticFile('bg/文件名')`。

**Q: 中文显示方块**
A: fontFamily 改成中文字体（见第九节），去掉 `.toUpperCase()`。

**Q: 渲染太慢**
A: `--concurrency` 设为2，或 `--crf` 调到28。

**Q: 换背景图**
A: 把新图片丢进 `public/bg/`，改 Composition.tsx 里的 `staticFile('bg/你的图片名')`。

**Q: 换声音**
A: 改 gen_voice.py 的 VOICE 变量，重新跑 `python3 gen_voice.py`。
