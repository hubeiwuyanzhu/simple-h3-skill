# 接口速查

> 调用形式：`{软件地址}/api/...`。地址由技能启动时向用户询问；重建实例地址会变。
> 写接口多为**表单参数**；涉及文件的用 **multipart**（文件 + 文本字段一个请求）。
> 错误返回两种风格：
> - 业务接口：`{ "error": "人话原因" }`，状态码 400/404/409/500；
> - 授权拦截：`{ "success": false, "forbidden": true, "msg": "..." }`，状态码 403。
>
> **拿到报错先读文案、照着改，不要盲目重试。**

## 体检 / 生成服务

| 方法与路径 | 参数 | 关键返回 |
|---|---|---|
| GET /api/comfyui/status | — | `running`（生成服务在线）`restarting` `banned`（软件被禁用）`uptimeMinutes` `url` `port`。**拿到地址后第一件事就是它** |
| POST /api/comfyui/start | — | `{started, message}`。`running:false` 时手动拉起（首次启动要加载模型，慢，耐心等） |
| POST /api/comfyui/restart | — | `{started, message}`。服务异常时用；**停任务别用它**（那是杀服务，代价大） |

## 视频生成

| 方法与路径 | 参数 | 关键返回 |
|---|---|---|
| GET /api/video/options | — | `tiers[]`（档位名/label/分组：快速档、细节档）、`defaultTier` `defaultSteps` `minSteps` `maxSteps` `defaultSoundscape` `defaultDuration` `minDuration` `maxDuration`。**参数取值以它为准** |
| POST /api/video/generate | multipart：`prompt`（必填）`summary?` `aspectRatio?` `resolution?` `steps?` `durationSeconds?` `soundscape?` `dialogueLang?` `firstFrame?`（首帧图文件，锚定第 0 帧）`refVideo?`（参考视频文件）`firstFrameRel?` `refVideoRel?`（复用历史任务里的原文件，值取该任务同名字段） | 任务对象（立即 `status:"queued"`），后台串行生成 |
| GET /api/video/task/{id} | — | 单任务详情（含 prompt 原文，「重新生成」回填用） |
| GET /api/video/queue | `limit?`（默认 50，最大 200） | 任务数组，最新在前 |
| POST /api/video/task/{id}/retry | — | 失败任务重新入队 |
| POST /api/video/task/{id}/stop | — | 停止运行中任务（收尾为 failed「已手动停止生成」，可重试） |
| POST /api/video/task/{id}/remove | — | 移除还没开始（queued）的任务；已开始的返 409 |
| POST /api/video/queue/remove-queued | — | `{removed: n}` 批量移除排队中 |
| POST /api/video/queue/clear | — | `{deleted: n}` 清掉已完成/失败记录（**资产不动**） |

### 任务对象关键

`id` `summary` `prompt`（原文）`aspectRatio` `resolution` `steps` `durationSeconds` `firstFrame` `refVideo`（相对路径，空=没有）`status`（**queued → running → done / failed**）`progress`（0~100）`stageLabel`（阶段文案）`stepText`（如「采样 3/12」）`errorMsg`（失败原因）`soundscape` `dialogueLang` `assetId`（完成后的关联资产）`createdAt` `startedAt` `finishedAt` `elapsedSeconds`（运行中任务已耗时）

### aspectRatio 取值（必须逐字一致）

`16:9 (Widescreen)`（默认）· `9:16 (Portrait Widescreen)` · `1:1 (Square)` · `4:3 (Standard)` · `3:4 (Portrait Standard)` · `21:9 (Ultrawide)`

## 人物 / 素材 / 资产

| 方法与路径 | 参数 | 关键返回 |
|---|---|---|
| GET /api/characters | — | 全部人物：`id` `name` `description` `imagePath` `audioPath`（空=没配） |
| GET /api/characters/page | `page?` `size?` `name?`（关键字） | 分页 |
| POST /api/characters | multipart：`name`（必填，唯一）、`description?`、`image?`（文件）、`audio?`（文件） | 人物对象；名称重复 → 409 |
| PUT /api/characters/{id} | 同创建（**传文件=替换，不传=保持**） | 人物对象 |
| DELETE /api/characters/{id} | — | 空 body |
| GET /api/materials | — | 全部素材：`id` `name` `imagePath` |
| GET /api/materials/page | `page?` `size?` `name?` | 分页 |
| POST /api/materials | multipart：`name`（必填，唯一）、`image?` | 素材对象；名称重复 → 409 |
| PUT /api/materials/{id} | 同创建 | 素材对象 |
| DELETE /api/materials/{id} | — | 空 body |
| GET /api/assets | — | 全部成片：`id` `taskId` `title`（简介）`videoPath` `aspectRatio` `resolution` `steps` `createdAt` |
| GET /api/assets/page | `page?` `size?`（默认 8） | 分页 |
| DELETE /api/assets/{id} | — | 删除成片（**文件一起删，先跟用户确认**） |

**成片 / 图片 / 音频的播放与下载**：`{地址}/media/{任意接口返回的相对路径}`（直出，视频支持拖进度条）。

## 音色设计 / 音频克隆

| 方法与路径 | 参数 | 关键返回 |
|---|---|---|
| GET /api/voice-design/options | — | `languages[]` `defaultLanguage` |
| POST /api/voice-design/generate | 表单：`voiceDescription`（必填，≤200 字）、`text`（必填，≤300 字）、`language?` | `{taskId}` 异步 |
| GET /api/voice-design/status | `taskId` | `id` `time` `desc` `text` `language` `status`（generating/success/failed）`relPath`（成功后的音频相对路径）`error` |
| GET /api/voice-design/history | `limit?`（默认 20） | 记录数组 |
| POST /api/voice-design/apply-to-character | 表单：`recordId`（记录 id）、`characterId` | `{ok:true}`；尚未生成成功 → 400 |
| POST /api/voice-design/delete | 表单：`id` | `{ok}` |
| GET /api/audio-clone/options | — | `emotions[]` `dialects[]` |
| POST /api/audio-clone/generate | multipart：`text`（必填）、`refFile?`（参考音频文件）或 `characterId?`（已有人物，二选一必填）、`emotion?` `control?` | `{taskId}` |
| GET /api/audio-clone/status | `taskId` | `id` `time` `text` `emotion` `control` `refName` `status` `relPath` `error` |
| GET /api/audio-clone/history | `limit?` | 记录数组 |
| POST /api/audio-clone/apply-to-character | 表单：`recordId` `characterId` | `{ok:true}` |
| POST /api/audio-clone/delete | 表单：`id` | `{ok}` |

## 出图 / 改图

| 方法与路径 | 参数 | 关键返回 |
|---|---|---|
| GET /api/image-edit/status | — | `alive`（生成服务在线）`defaultWidth` `defaultHeight` `maxRefs`（9）`maxCount`（6）`styles[]` `framings[]` |
| POST /api/image-edit/generate | multipart：`prompt`（必填）、`files?`（参考图 ≤9）、`width?` `height?` `seed?` `count?`（1~6）`style?` `framing?` `transparent?`（透明底）`refRes?`（每张图分辨率参考，与 files 同序逗号分隔）`refRole?`（同序：`person`=人物参考 / `scene`=场景参考） | `{taskId, count, refs[]}` |
| GET /api/image-edit/progress | `taskId` | `state`（queued/running/done/failed）`stage` `percent` `elapsedMs` `message` `images[]`（成品图 URL 列表）`record` |
| GET /api/image-edit/tasks | `finished?` | 队列 + 最近结束的任务（含 `imageUrl` / `imageUrls`） |
| GET /api/image-edit/history | `page?` `size?` `q?`（关键字）`type?`（all/refs/t2i）`status?`（all/done/failed） | `{total, page, size, items[]}` |
| GET /api/image-edit/image | `id`、`download?`（true=附件下载） | 图片字节 |
| GET /api/image-edit/prompt | `id` | `{prompt}` 该图的提示词 |
| POST /api/image-edit/save-as | 表单：`imageId`、`kind`（`character`=人物 / `material`=素材）、`name`、`desc?`（存人物时不传则默认用该图提示词） | `{ok, kind, id}`；名称冲突 → 409 |
| POST /api/image-edit/delete | 表单：`id` | `{ok}` |

## 页面速查（引导用户手动操作用）

| 页面 | 地址 |
|---|---|
| 视频（首页） | `{地址}/` |
| 人物 | `{地址}/characters` |
| 素材 | `{地址}/materials` |
| 成片资产 | `{地址}/assets` |
| 出图 / 改图 | `{地址}/image-edit` |
| 音色设计 | `{地址}/voice-design` |
| 音频克隆 | `{地址}/audio-clone` |
| 激活 | `{地址}/activate` |

## 调用顺序速记

```
comfyui/status                      体检（403 → 引导用户去 /activate 自行激活）
  → [缺人物] characters 创建
  → [缺音色] voice-design / audio-clone generate → status 轮询 → 试听 → apply-to-character
  → [要立绘/场景图] image-edit generate → progress → save-as
video/options → 写提示词（01 规范）→ video/generate
  → video/queue 轮询（每 30~60 秒）
     → done：assets 按 assetId 匹配 → /media/{videoPath} 链接交付
     → failed：errorMsg 原样转告 → 用户确认改提示词后 task/{id}/retry
```

## 常见错误

| 返回 | 含义 | 你怎么办 |
|---|---|---|
| 403 `forbidden:true`，msg「软件已被禁用，请先激活」 | 未激活 / 已被禁用 | 引导用户打开 `{地址}/activate` 自行填激活码（**绝不代要码**） |
| 403，msg 含「校验进行中」 | 软件刚启动还没就绪 | 等十几秒重试 |
| 409「视频提示词不能为空」 | prompt 没传 | 补上再提 |
| 409「提示词里 @ 到的人物/素材不存在：xxx…」 | @ 的名字库里没有 | 先建人物/素材，或检查是否打错字 |
| 409「未知画幅：xxx」 | aspectRatio 字符串不对 | 用上面取值表逐字复制 |
| 报错文案含 ComfyUI 未就绪 / 已取消 | 生成服务没起来 / 正在启动 | 等 `comfyui/status` 的 `running:true` 再提交 |
| 409「软件已被禁用，请先激活后再提交生成」 | 禁用态 | 同激活引导 |
| 409 名称类提示（人物/素材） | 名称已存在 | 换个名，或改已有那条 |
| 404 任务不存在 | 任务 id 错 / 记录被清 | 重新查 `video/queue` |
| 400「音色描述过长（最多 200 字）」等 | 参数超长 | 按文案提示精简 |
| 400「请上传参考音频或选择已有的人物」 | 克隆缺参考来源 | 向用户要音频，或选已有人物 |
| 400「该音色尚未生成成功」 | 没等生成完就绑定 | 等 `status=success` 再绑 |
| 400「参考图最多 9 张」 | 参考图超上限 | 精简到上限内 |
| 500「提交失败：…」 | 服务端异常 | 原样转告用户，别盲目重试 |