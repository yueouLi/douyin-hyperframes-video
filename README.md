# Douyin HyperFrames Video

> 把抖音/小红书脚本变成可渲染的 HyperFrames HTML 合成视频。

## 包含内容

### 竖屏动效（9:16，720×1280）

| 动效 | 时长 | 说明 |
|------|------|------|
| `assets/effects/spinner/` | 5s | 加载转圈动效 |
| `assets/effects/typing/` | 5s | 中文打字揭示 |
| `assets/effects/sineball/` | 6s | 正弦路径弹球 |
| `assets/effects/sailboat/` | 6s | 构图引导/帆船揭示 |

### 知识讲解模板（16:9，1920×1080）

`assets/shilao-template/` — "时老师风格"完整知识视频模板，50 秒，含：

- 深色背景 + 品牌黄网格
- 持久品牌 overlay（Logo / 系列标题 / 免责声明）
- B-roll 视频轨道（替换 `clip1.mp4 ~ clip3.mp4`，或直接删除轨道）
- 数字过渡卡片（Impact 字体，大字冲击感）
- 底部字幕条 + `.srt` 字幕示例

配色方案见 `references/shilao-design.md`。

## 快速开始

### 使用 Claude Codex Skill

在支持 Codex Skill 的对话中直接输入脚本：

```
用 $douyin-hyperframes-video 把这个脚本做成一个抖音知识视频
```

### 手动使用模板

```bash
# 1. 复制模板到你的项目目录
cp -r assets/shilao-template/ ~/my-video/

# 2. 编辑 index.html，替换文案和 B-roll 路径

# 3. 预览
cd ~/my-video && npx hyperframes preview --port 3461

# 4. 渲染输出
npx hyperframes render --output output.mp4
```

### 使用单个动效

```bash
cp -r assets/effects/typing/ ~/my-effect/
cd ~/my-effect
# 编辑 index.html 中的文字和颜色
npx hyperframes render --output typing.mp4
```

## 工程规范

- 所有动画走 **GSAP paused timeline**，注册到 `window.__timelines[compositionId]`，确保 HyperFrames seeking 可重放
- 避免独立运行的 CSS animation（会破坏 seek 逻辑）
- GSAP 和 Noto Sans SC 从 CDN 加载；离线环境需本地化依赖

## 依赖

- [HyperFrames](https://hyperframes.dev)（`npx hyperframes`）
- [GSAP](https://gsap.com)（CDN，已内嵌在模板中）
- Noto Sans SC（Google Fonts CDN，已内嵌在模板中）

## 许可

MIT
