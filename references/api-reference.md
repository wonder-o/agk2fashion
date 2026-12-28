# Aigokey 视频 API 参考

固定网关 `https://llm.aigokey.com`，请求使用 `Authorization: Bearer <API_KEY>`。除五个 Seedance 型号外，视频请求使用 `POST /v1/videos`。`doubao-seedance-2-0-fast`、`doubao-seedance-2-0`、`doubao-seedance-2-0-mini`、`doubao-seedance-2-5-flash` 和 `doubao-seedance-2-5` 使用火山方舟任务接口 `POST /api/v3/contents/generations/tasks`。所有模型都传原始 `model` ID，不拼日期后缀，不切换供应商。可用权限取决于平台和 API key 分组。

## 使用 duration 的视频模型

未设置型号时默认使用下文的 Muse，采用单独的参数格式。

通用字段：`model`、`prompt`、`resolution`、`duration`（整数秒）、`ratio`、`images`（别名 `image_urls`）。有参考素材时按型号追加 `videos`、`audios` 等。`--seconds` / `--duration` 均写入 `duration`，JSON 文件请直接用 `duration`。分辨率输入不区分大小写，客户端按表中拼写提交。除特别说明外不主动发送可选参数，使用平台默认值。

| `model` | `resolution` | 秒数 | 图片 / 视频 / 音频上限 |
| --- | --- | --- | --- |
| `doubao-seedance-2-0` | 480p、720p、1080p、4k | 4–15 或 -1 | 9 / 3 / 3 |
| `doubao-seedance-2-0-fast`、`doubao-seedance-2-0-mini` | 480p、720p | 4–15 或 -1 | 9 / 3 / 3 |
| `doubao-seedance-2-5` | 480p、720p、1080p、4k | 4–30 或 -1 | 30 / 10 / 10 |
| `doubao-seedance-2-5-flash` | 480p、720p | 按 2.5 处理 | 按 2.5 处理 |
| `magi-2` | 1080p | 4–30，默认 5 | 10 / 5 / 5 |
| `wan3.0-video`、`wan3.0-video-prime` | 480P、720P、1080P | 正整数，默认 5 | 文档未指定 |
| `kling-4.0` | 720p、1080p、4k | 3–15 | 图片上限未指定；不传视频或音频 |
| `happywan`、`happywan-prime` | 480P、720P、1080P | 2–45 或 -1，默认 -1 | 50 / 10 / 10 |
| `MiniMax-H3` | 720p、1080p、2K、4k | 4–15 | 9 / 3 / 3 |
| `MiniMax-H3-Max` | 540p、720p、1080p、2K、4k | 4–15 | 9 / 3 / 3 |

`-1` 为智能时长。常规画幅为 `16:9`、`9:16`、`1:1`、`4:3`、`3:4`、`21:9`。豆包、HappyWan、MiniMax 还支持 `adaptive`；WAN 不支持 `21:9`，Kling 只支持前三种。

### 素材及角色

- 使用服务端可下载的公网 HTTP(S) URL，Magi 仅限 HTTPS。`--image-url`、`--video-url`、`--audio-url` 可重复；复杂数组可用 `--images-json`、`--videos-json`、`--audios-json` 或 `--body-file`。Seedance 任务还接受文档规定的 `asset://` 素材 ID 和图片、音频 Data URL。客户端不下载参考素材检查可访问性或时长。
- `images` 的元素可以是 URL 或 `{"url":"https://example.com/a.png","role":"reference_image"}`，可用 `type` 代替 `role`。`--first-frame`、`--last-frame`、`--reference-image` 显式生成 `first_frame`、`last_frame`、`reference_image` 对象。需要一两张参考图而非首尾帧时，优先使用 `--reference-image`。
- 普通 URL 单图默认为首帧。豆包、WAN、MiniMax、Kling 的双图按首尾帧处理；Magi 与 HappyWan 双图默认参考图。三张及以上按参考图处理，Kling 多图能力需实测。HappyWan 有视频、音频或非 `auto` 任务时单图也按参考图处理。
- `videos` 和 `audios` 分别对应 `reference_video`、`reference_audio`。豆包的 CLI 会将裸视频、音频 URL 包装为角色对象。WAN、MiniMax、HappyWan 不允许首尾帧与参考素材混用。豆包 2.0、WAN、MiniMax 不允许只用音频作参考。
- 布尔开关为 `--字段名` / `--no-字段名`，将下划线改成短横线，如 `--generate-audio` / `--no-generate-audio`。其余字段也用短横线，如 `--return-last-frame`、`--output-format mov`。`--body-file`、`--extra-json`、CLI 参数按此顺序覆盖；同一 JSON 中不要同时传字段名与别名。

### 豆包 Seedance

这五个型号使用火山方舟任务接口。创建请求的路径是 `/api/v3/contents/generations/tasks`，查询路径是 `/api/v3/contents/generations/tasks/{id}`。请求体使用 `content` 数组，文本元素为 `{"type":"text","text":"..."}`，图片元素为 `{"type":"image_url","image_url":{"url":"..."},"role":"first_frame|last_frame|reference_image"}`，视频和音频元素分别使用 `video_url`、`audio_url` 及 `reference_video`、`reference_audio` 角色。客户端会把原有 CLI 参数转换成这种请求体，因此调用者仍可使用 `--prompt`、`--image-url`、`--video-url` 和 `--audio-url`。

顶层仍可传 `resolution`、`ratio`、`duration`、`generate_audio`、`watermark`、`return_last_frame`、`callback_url`、`execution_expires_after` 等字段。2.0 仅支持在线服务，`priority` 与 `tools=[{"type":"web_search"}]` 只对 `doubao-seedance-2-0` 开放。2.5 支持 `service_tier`，标准版支持 `output_format=mp4|mov`。2.0 系列只输出 MP4，Flash 不支持 MOV。首帧或首尾帧用 `ratio=adaptive`，可以仅参考音频。实际能力以平台为准。

`--reference-task-type` 或 `--omni-reference-task-type` 写入 `omni_reference_task_type`。`auto` 由平台判断；`edit`、`extend` 需要参考视频及 `ratio=adaptive`，编辑另需 `duration=-1`，缺省时客户端自动补齐。提示词应明确说明修改或延长意图。

```json
{
  "model": "doubao-seedance-2-5",
  "content": [
    {"type": "text", "text": "延续原镜头，帆船驶入远处的海湾。"},
    {"type": "video_url", "video_url": {"url": "https://example.com/clip.mp4"}, "role": "reference_video"}
  ],
  "omni_reference_task_type": "extend",
  "ratio": "adaptive", "duration": 8, "output_format": "mov"
}
```

2.5 样片：`--draft` 只支持 480p，按普通 480p 计费。转正片用 7 天内的 `--draft-task-id <ID> --resolution 1080p`，无需重传提示词、素材、比例或种子。转正片是新的生成请求，不是下载样片。

### Magi、WAN、Kling

- **Magi**：`prompt` 最多 15000 字符，视频和音频各自总长不超过 30 秒。支持 `generate_audio`、`enhance_prompt`、`seed`（-1 或 0–4294967295），不要传 `watermark`，即使为 `false`。
- **WAN**：支持 `files`（`--file-url`，角色 `file`）及 `links`（`--link-url`，角色 `link`），它们不能与首尾帧混用，也不能代替参考图或视频与音频搭配。`size` 为 `resolution` 别名。
- **Kling**：`prompt` 最多 2000 字符，支持 `negative_prompt`、`generate_audio`、`camera_control` 对象（如 `{"zoom":1}`），图片可用 `middle_frame`。附件分辨率表写 `kling4.0`，样例写 `kling-v3-omni`；客户端按指定 ID `kling-4.0` 提交，不自动改名。参考图角色 `refer_image` 和 `reference_image` 均可原样传入，实际支持需平台确认。视频参考被标注为 v3-omni 独有，不向 4.0 发送。

### HappyWan 与 MiniMax

- **HappyWan**：有图片、视频或音频时可以省略 `prompt`，建议明确描述。`--reference-task-type` 写入 `reference_task_type`，支持 `auto`、`reference`、`edit`、`extend`；编辑和延长与豆包有相同的比例和编辑时长要求，延长只能传视频素材。支持 `generate_audio`（别名 `audio`）、`size`（等价 `resolution`）、`output_format=mp4|mov`、`return_last_frame`、`watermark`、`seed`。
- **MiniMax**：所有请求必须显式传 `resolution` 和 `duration`。文生必须传固定比例；首尾帧由输入图决定比例，参考生默认 `adaptive`。参考视频单段约 2–15 秒，总长不超过 15 秒。支持 `watermark`（别名 `aigc_watermark`）、`callback_url`。

## Muse 模型

- `muse-video` 使用字符串 `seconds`（1–10，默认 `"10"`）；`muse-video-20s`、`muse-video-30s`、`muse-video-40s`、`muse-video-50s`、`muse-video-60s` 使用对应的固定时长字符串。使用 `aspect_ratio`（不含 21:9 和 adaptive），不传分辨率。可传 `camera_motion`、`first_frame`、`last_frame`、`images`（最多 4 张）、单个 `video_url`。帧图可用 HTTP(S) 或 Data URL，`images` 还可用 Base64。
- 当当前模型为 `muse-video` 且请求时长超过 10 秒时，客户端会按目标时长自动选择可覆盖它的固定时长型号。10–20 秒选择 `muse-video-20s`，超过 20–30 秒选择 `muse-video-30s`，超过 30–40 秒选择 `muse-video-40s`，超过 40–50 秒选择 `muse-video-50s`，超过 50–60 秒选择 `muse-video-60s`。当前模型是其他型号时不会触发这项切换。

## 上传、查询与下载

图片参考素材使用 `POST /v1/uploads/images`。请求使用 Bearer API Key 和 multipart 的 `file` 字段，不再发送 `kind`。服务端只接受 PNG、JPEG、WebP、GIF，整个请求不超过 20 MiB。成功响应是包含 `url`、`filename`、`content_type` 和 `size` 的 JSON 对象，后续请求应读取 `url`，不要依赖返回 URL 的域名、对象 Key 或 query 参数格式。音频仍使用 `POST /v1/media/uploads`，multipart 字段为 `kind=audio` 与 `file`，单文件不超过 50 MiB。本地视频不支持上传。旧协议使用 `GET /v1/videos/{task_id}`，Seedance 使用 `GET /api/v3/contents/generations/tasks/{task_id}`。旧协议的成功状态是 `completed`，Seedance 的成功状态是 `succeeded`。轮询默认每 5 秒一次，失败、取消和超时均返回非零。超时后使用原 ID 查询，不自动重新提交。

图片上传可能返回 `401`（API Key 缺失或无效）、`503`（用户参考图片存储未启用或配置不完整）、`400`（缺少 `file` 或文件为空）、`413`（请求或文件超过 20 MiB）、`415`（图片格式不受支持）或 `502`（对象存储写入或 URL 生成失败）。

旧协议完成后优先从 `data[0].url` 下载，Seedance 成功后从 `content.video_url` 下载。产物直链不携带 API key。旧任务缺少直链时兼容 `GET /v1/videos/{task_id}/content`。`--download` 保存视频本身，尾帧链接和 `usage` 等信息保留在响应 JSON 中。
