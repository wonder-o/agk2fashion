# agk2fashion

从样衣照到上新短片。上传一张平铺照或挂拍图，先看模特上身效果，选好图后直接用它做视频首帧。

agk2fashion 是面向服装设计、电商和内容团队的 Agent Skill，也可以作为 Python 命令行工具使用。它通过 AIGOKEY 串联创意规划、图片生成与编辑、视频制作，支持按款号批量出图，也能只给主推款做视频。当前版本为 `0.4.0`。

[安装与配置](#安装与配置) · [第一次使用](#第一次使用) · [服装工作流](#服装工作流) · [命令行用法](#命令行用法) · [模型支持与设置](#模型支持与设置) · [输出文件](#输出文件) · [中断恢复](#中断恢复)

## 第一次使用

在已启用技能的 Codex 对话中附上样衣正面照，输入 `$agk2fashion`。以一件针织衫为例，分两次发送下面的指令，就可以先检查衣服，再决定是否制作视频。

**第一步，先做一张上身图。**

> 用 $agk2fashion。图 1 是燕麦色圆领针织衫的平铺照。做 1 张 1024x1536 的窗边上身图，成年模特正对镜头，取景从下巴到大腿，两手自然下垂。保留落肩线和宽罗纹袖口，背景用灰白墙，光从左侧进来。只出图，发给我选，先不做视频。

放大对照原衣的领口、肩线和袖口。竖图从 2:3 转成 9:16 视频时，左右可能被裁切，确认两只袖口都离画面边缘有些距离。

**第二步，直接用选中的图拍 5 秒。**

> 用 $agk2fashion。跳过规划和生图，直接用刚确认的上身图作首帧。用 muse-video 生成 1 条 5 秒、9:16 的视频。固定机位，人物抬起左前臂展示袖口罗纹，再自然放下。下载成片，给我文件路径和任务号。

如果已经确定拍法，也可以**一次交付图片和视频**。

> 用 $agk2fashion。参考 S08_正面.jpg 的奶油黄方领连衣裙，保留腰节位置和双层裙摆。清晨的玻璃温室里，成年模特站在门边，整条裙子入画。先规划并出 1 张竖图，再用它作首帧生成 1 条 muse-video、8 秒、9:16 的短片。模特提起一侧裙摆跨过浅水，镜头缓慢后退。直接交付图、视频和最终提示词。

## 安装与配置

需要 **Python 3.10 或更高版本**。仓库已包含 `agk2llm`、`agk2img` 和 `agk2video` 三个客户端，无需分别安装。以下以 Windows PowerShell 和 Codex 用户级安装为例。

```powershell
python --version
git clone https://github.com/wonder-o/agk2fashion.git "$env:USERPROFILE\.codex\skills\agk2fashion"
Set-Location "$env:USERPROFILE\.codex\skills\agk2fashion"
python -X utf8 scripts/agk2fashion.py --version
```

也可以从 GitHub 下载 ZIP，解压后将含 `SKILL.md`、`scripts/` 和 `references/` 的目录命名为 `agk2fashion`，放入 `~/.codex/skills/`。新开 Codex 对话，输入 `$` 查找技能。若找不到，检查目录是否多嵌套了一层。

通过 Git 安装后，可在技能目录运行 `git pull --ff-only` 更新，再新开对话加载。其他支持 `SKILL.md` 和本地 Python 脚本的 Agent，可按各自的技能目录规则安装。

只用命令行时，将仓库下载到任意目录即可。下文命令均在仓库根目录执行。macOS 和 Linux 可将 `python` 换成 `python3`。使用图片标注层或本地缩放时，另运行 `python -m pip install Pillow`。

### 配置共享 API Key

在 [AIGOKEY 官网](https://www.aigokey.com) 创建有相应模型权限的 API Key。三个客户端共用一个 Key，网关固定为 `https://llm.aigokey.com`。

```powershell
python -X utf8 scripts/agk2fashion.py configure --prompt-key
python -X utf8 scripts/agk2fashion.py doctor
```

`--prompt-key` 在终端隐藏输入，默认保存到 `~/.agk2fashion/config.json`。配置中没有 Key 时，客户端会读取环境变量 `AGK2FASHION_API_KEY`。运行 `configure --clear` 可移除共享配置中保存的 Key。

`doctor` 返回 `api_key_configured: true` 表示本地找到了 Key。它不联网检查余额或模型权限。实际调用远程规划、图片或视频服务会向 AIGOKEY 发送提示词及相关素材，可能产生费用。

## 服装工作流

多图任务先说明**每张图的用途**，再写清要保留的细节、允许修改的部分、交付数量和暂停位置。以下指令可单独复制，文件名换成自己的素材即可。

### 指定模特换装

> 用 $agk2fashion。图 1 是已获授权的成年模特底图，图 2 是要换上的短风衣，图 3 只参考街角的光线。保留图 1 的姿态和发型，按图 2 还原挡风片、双排扣和腰带。只做 1 张半身图，等我确认。

### 一款三色，保留同一构图

> 用 $agk2fashion。以 K21_米白.png 为底图，绿样.jpg 和灰样.jpg 只提供颜色。只改衣身与罗纹，保留珍珠扣、针路、背景和裁切。先出 1 张深苔绿版，等我确认后再从米白原图做炭灰版。

两张配色图都从原图出发，便于并排核对肩宽、衣长和扣数。上架前请对照实物确认颜色和结构。

### 三款上新，只给主推款做视频

> 用 $agk2fashion。A.jpg 是衬衫，B.jpg 是短外套，C.jpg 是半裙。每款独立做 1 张上身图，统一暖灰墙、午后侧光和全身景别。只有 B 用自己的上身图作首帧，做 1 条 6 秒、9:16 的跟拍视频。按款号保存，共 3 图 1 片，附任务清单。

### 先选创意，再决定拍哪一镜

> 用 $agk2fashion。只在对话里拟稿，不调用 AIGOKEY，不上传文件。为一件双翻盖袋、铜扣的靛蓝短夹克写两种开场，分别是车站候车和夜间滑板。每种给一段图片提示词和一段视频提示词，说明哪个动作最看得清袋盖。

同一件衣服还可以拆成全身、拉链特写、侧面行走三个镜头。分别指定首帧并单独生成，返工时只重做有问题的镜头。多段拼接、配乐和字幕可在剪辑软件中完成。

## 命令行用法

| 想完成的任务 | 使用的命令 |
| --- | --- |
| 先检查参数，不上传素材 | `agk2fashion.py run --dry-run` |
| 一次生成一张图和一条视频 | `agk2fashion.py run` |
| 只做远程规划、分析参考图或复核样图 | `agk2llm.py plan`、`analyze`、`review` |
| 只做图片，或先生成候选图 | `agk2img.py generate`、`edit`、`img2img`、`batch` |
| 已有首帧，只做视频 | `agk2video.py upload`、`create`、`wait` |

### 本地预演与完整生成

没有样衣照也可以先试。下面的命令会在本地组装三个阶段的请求，无需 API Key。尚未生成的提示词和上传地址会显示为占位值。

```powershell
python -X utf8 scripts/agk2fashion.py run --prompt "白衬衫挂在窗边，微风吹动下摆，镜头缓慢推近珍珠扣" --size 1024x1024 --video-model muse-video --duration 6 --ratio 1:1 --out-dir output/shirt/v01 --dry-run
```

有样衣照时，把 `S08_正面.jpg` 换成实际路径。确认预演参数后，去掉 `--dry-run` 即可提交。

```powershell
python -X utf8 scripts/agk2fashion.py run --image "S08_正面.jpg" --prompt "保留方领和双层裙摆。模特在玻璃温室门前提裙跨过浅水，镜头缓慢后退" --size 1024x1536 --quality medium --video-model muse-video --duration 8 --ratio 9:16 --out-dir output/S08/v01 --dry-run
```

**实际执行 `run` 会连续完成规划、出图、上传生成图、制作和下载视频。** 在提示词里写“等我选图”不会让命令暂停。需要选图时请分步调用，或直接在对话里要求 Agent 分步执行。

| 参数 | 用法 |
| --- | --- |
| `--prompt` 或 `--prompt-file` | 输入需求，二选一。长文可保存为 UTF-8 文本文件 |
| `--image` | 可重复传入本地图片，按顺序用于规划和图片编辑。省略时使用文生图 |
| `--image-prompt`、`--video-prompt` | 指定对应阶段的定稿，覆盖规划结果。完整流程仍会调用规划模型 |
| `--size`、`--quality` | 图片尺寸和质量，例如 `1024x1536`、`medium` |
| `--video-role` | 生成图用作首帧 `first_frame`（默认）、参考图 `reference_image` 或尾帧 `last_frame` |
| `--duration`、`--ratio`、`--resolution` | 视频秒数、画幅和分辨率。按型号选用，提示词中的数字不会自动变成参数 |
| `--out-dir` | 必填。每次新生成用新目录，已有同名交付文件时程序会停止 |

### 已有首帧，只制作视频

直接调用视频客户端可以跳过远程规划和生图。先上传选定的上身图，再把返回的图片 URL 填入第二条命令。上传和创建都会联网，`--download` 会等待任务完成并保存视频。

```powershell
python -X utf8 scripts/agk2video.py upload image "K21_上身.png"
python -X utf8 scripts/agk2video.py create --model muse-video --first-frame "https://example.com/K21.png" --prompt "固定机位，人物抬起左前臂展示袖口罗纹，再自然放下" --duration 5 --ratio 9:16 --download output/K21/video.mp4
```

需要比较两种运镜时，可复用同一首帧 URL，保持模型、时长和画幅一致，分别更改镜头描述与输出文件名。每次 `create` 都会新建任务。

### 批量制作商品图

将以下两行保存为 UTF-8 文件 `jobs.jsonl`，把原图放在该文件旁边。每行是一项独立任务，避免多款衣服混入同一张图。

```jsonl
{"operation":"edit","images":["A.jpg"],"prompt":"白底正面商品图，保留衬衫的细条纹、门襟和袖扣","out":"A_白底.png"}
{"operation":"edit","images":["B.jpg"],"prompt":"白底正面商品图，保留短外套的衣长、拉链和袋位","out":"B_白底.png"}
```

```powershell
python -X utf8 scripts/agk2img.py batch --input jobs.jsonl --out-dir output/catalog --manifest output/catalog/manifest.json --skip-existing --dry-run
```

去掉 `--dry-run` 后只执行图片任务。`--skip-existing` 跳过已有完整输出的项目。更多选项见[批量字段](references/api-contract.md#batch-and-inspection)。

## 模型支持与设置

完整流程按**本次指定的型号 → 已保存的型号 → 内置默认型号**选择模型。以下为客户端支持的型号示例，实际可用范围取决于账号权限。

| 环节 | 内置默认型号 | 其他可选型号举例 | 单次切换 |
| --- | --- | --- | --- |
| 规划 | `gpt-6.2-sol` | `gpt-6.3-astra` | `--llm-model` |
| 图片 | `gpt-image-flash` | `gpt-image-pro`、`gpt-image-ultra`、`gpt-image-2.6-sunburst` | `--image-model` |
| 视频 | `muse-video` | `doubao-seedance-2-5`、`magi-2`、`wan3.0-video`、`kling-4.0`、`happywan`、`MiniMax-H3` | `--video-model` |

需要长期使用某个型号时，按需运行对应的一行。用 `python -X utf8 scripts/agk2fashion.py run --help` 可查看完整型号列表。

```powershell
python -X utf8 scripts/agk2llm.py model set gpt-6.2-sol
python -X utf8 scripts/agk2img.py configure --model gpt-image-2.6-sunburst
python -X utf8 scripts/agk2video.py model set muse-video
```

- **Muse 视频**支持 `9:16`、`16:9`、`1:1`、`3:4`、`4:3`，不传 `--resolution`。`muse-video` 默认 10 秒，可指定 1–10 秒。超过 10 秒至 60 秒时会向上选择固定时长型号，例如请求 12 秒会按 20 秒提交。
- **其他视频型号**对素材角色和参数有不同要求。例如 `doubao-seedance-2-5` 用首帧或首尾帧时选 `--ratio adaptive`。原片编辑、续拍和音视频参考见[视频 API 参考](references/api-reference.md)。
- **局部修图和特殊格式**可直接用图片客户端。GPT Image 2.6 支持透明 PNG 标注层、原生 GIF 和文生 SVG，详见[图片 API 说明](references/api-contract.md#gpt-image-26-controls)。

## 输出文件

完整流程将文件写到 `--out-dir` 指定的目录。分步执行时以各命令指定的路径为准。

| 文件 | 内容 |
| --- | --- |
| `plan.json` | 原始需求、模型、生成图用途和实际使用的两段提示词 |
| `image.png` | 生成或编辑后的图片 |
| `image.manifest.json` | 图片请求和执行状态 |
| `video-task.json` | 视频任务号与型号，收到任务号时写入 |
| `video.mp4` | 下载完成的视频 |

## 中断恢复

本地等待超时后，服务端可能仍在处理。**已有任务号时，先续查原任务**，避免重复提交。把示例中的任务号替换成实际值，按需选择图片或视频命令。

```powershell
# 图片任务记录通常保存在 ~/.agk2img/tasks/
python -X utf8 scripts/agk2img.py status --task-id IMAGE_TASK_ID
python -X utf8 scripts/agk2img.py wait --task-id IMAGE_TASK_ID

# 视频任务号可从 video-task.json 读取
python -X utf8 scripts/agk2video.py get VIDEO_TASK_ID
python -X utf8 scripts/agk2video.py wait VIDEO_TASK_ID --download output/S08/v01/video.mp4
```

如果图片已经生成但视频尚未提交，可以直接复用 `image.png`。如果提交时断线且没有拿到编号，先核对本地清单、任务回执和平台记录，再决定是否重新提交。

## 项目资料

[技能说明](SKILL.md) · [调用说明](references/run.md) · [图片 API 说明](references/api-contract.md) · [视频 API 参考](references/api-reference.md) · [agk2img 组件许可](LICENSE-agk2img.txt)
