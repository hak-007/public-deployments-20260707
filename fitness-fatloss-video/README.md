# Fitness Fat Loss Myths

Remotion 横屏科普动画项目，主题为「减脂误区」。

Composition:

- id: `FitnessFatLossMyths`
- width: `1920`
- height: `1080`
- fps: `30`
- duration: `1350` frames / `45s`

## Project Files

- `src/FitnessFatLossMyths.tsx`: 五段场景动画组件
- `src/data/scenes.ts`: 场景时间、标题、旁白、关键词
- `src/data/captions.json`: 字幕 JSON，字段遵循 `@remotion/captions` 的 `Caption` 结构
- `public/scene-art/*.png`: GPT image 生成的 5 张场景底图，已接入 Remotion
- `docs/voiceover-script.txt`: 纯文本旁白稿，不包含 AI 配音
- `renders/FitnessFatLossMyths.mp4`: 已导出的 45 秒横屏视频
- `renders/frame-030.png`, `renders/frame-450.png`, `renders/frame-1050.png`: 验收 still 帧检查图
- `renders/frame-1320-summary.png`: 结尾总结画面检查图

## Install

```bash
npm i
```

## Start Remotion Studio

```bash
npm run dev
```

在 Studio 中选择 `FitnessFatLossMyths` Composition。

## Render Still Frames

This Windows machine used installed Google Chrome for rendering:

```bash
npx remotion still src/index.ts FitnessFatLossMyths renders/frame-030.png --frame=30 --browser-executable="C:\Program Files\Google\Chrome\Application\chrome.exe"
npx remotion still src/index.ts FitnessFatLossMyths renders/frame-450.png --frame=450 --browser-executable="C:\Program Files\Google\Chrome\Application\chrome.exe"
npx remotion still src/index.ts FitnessFatLossMyths renders/frame-1050.png --frame=1050 --browser-executable="C:\Program Files\Google\Chrome\Application\chrome.exe"
npx remotion still src/index.ts FitnessFatLossMyths renders/frame-1320-summary.png --frame=1320 --browser-executable="C:\Program Files\Google\Chrome\Application\chrome.exe"
```

## Export Final Video

```bash
npx remotion render src/index.ts FitnessFatLossMyths renders/FitnessFatLossMyths.mp4 --browser-executable="C:\Program Files\Google\Chrome\Application\chrome.exe" --codec=h264
```

## Verify

```bash
npm run lint
ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate,duration,nb_frames -of default=noprint_wrappers=1:nokey=0 renders/FitnessFatLossMyths.mp4
```
