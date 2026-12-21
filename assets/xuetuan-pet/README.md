# 雪团桌宠（9/9 完整版 · v2）

参考提供的 5 岁英短银点猫咪照片重新生成的第二版桌宠：银白色蓬松绒毛、圆脸、粉鼻、大而清澈的蓝眼睛，表情更生动，动作更顺滑。已包含 `pet.json`、完整 `spritesheet.webp`、57 帧透明动作图、总览接触表和动态预览。

## 动作清单

| 行 | 状态 | 帧数 | 动作说明 |
| --- | --- | --- | --- |
| 0 | idle | 6 | 发呆：眨眼、呼吸、轻微歪头 |
| 1 | running-right | 8 | 向右小跑：轻快迈步、尾巴翘起 |
| 2 | running-left | 8 | 向左小跑：由右跑逐帧镜像，保持时间顺序 |
| 3 | waving | 4 | 抬爪挥挥：歪头招手、开心张嘴 |
| 4 | jumping | 5 | 开心跳跃：下蹲、起跳、落地回弹 |
| 5 | failed | 8 | 委屈垂耳：闭眼皱脸、眼泪挂在脸上 |
| 6 | waiting | 6 | 等你指令：期待地抬起一只前爪 |
| 7 | running | 6 | 工作专注：端坐并用双爪轮流轻拍 |
| 8 | review | 6 | 认真检查：歪头、托腮、闭眼思考 |

## 文件说明

- `pet.json`：Codex 桌宠配置文件，已与 `spritesheet.webp` 一起安装到 `~/.codex/pets/xuetuan/`。
- `spritesheet.webp`：1536×1872 无损透明图集，8 列 × 9 行，单格 192×208；未使用格完全透明。
- `frames/<state>/`：57 张 192×208 透明逐帧 PNG。
- `contact-sheet.png`：9 行全部动作的总览接触表。
- `previews/<state>.gif`：9 个动作的动态预览 GIF。
- `preview.html`：本地交互预览页。
- `qa/review.json`：逐帧结构检查结果（无错误）。
- `qa/validation.json`：图集格式与透明像素校验（通过）。
- `qa/edge-validation.json`：最终图集去边校验（通过，绿色溢出像素为 0）。
- `qa/edge-despill.json`：逐帧去绿边处理记录。
- `qa/visual-qa.txt`：最终接触表与 9 个 GIF 预览的视觉质检结论（通过）。
- `qa/run-summary.json`：本次 v2 运行摘要。

## 平滑与去边处理

- 全部动作采用 `stable-slots` 固定槽位抽取，避免逐帧缩放造成的跳帧和大小弹跳；坐姿动作保持稳定基线与中心位置，跳跃动作保持水平中心稳定与完整起落轨迹。
- 使用 `#00FF00` 纯绿幕生成，并对原始条带做一次去绿边，再在分帧后做第二次逐像素去绿溢色：所有可见像素均满足 `G <= max(R, B)`，最终图集最大绿色溢出为 0。
- 清除近零透明度的重采样边缘噪点，并将低透明度异色边缘从邻近不透明毛色回填；GIF 预览也不再出现红/青/黄/品红等彩点。
- 透明像素统一归一化为 `(0, 0, 0, 0)`，不存在隐藏 RGB 残留；蓝眼睛保留原有蓝色，没有蓝边或绿边光晕。

## 本地预览

在包目录下启动静态服务后访问 `preview.html`：

```bash
python3 -m http.server 8765 --bind 127.0.0.1 --directory "/Users/dingjia/Documents/ChatGPT/规则/output/xuetuan-pet"
```

打开 `http://127.0.0.1:8765/preview.html`，可切换全部 9 个动作或开启自动循环。

## 安装位置

```text
~/.codex/pets/xuetuan/
├── pet.json
└── spritesheet.webp
```

若 Codex 仍显示缓存中的旧版桌宠，重启 Codex 即可加载新版雪团。
