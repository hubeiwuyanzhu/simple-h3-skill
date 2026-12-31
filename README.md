# H3 出片助理 · 安装说明

「H3 出片助理」是一个智能体技能（Skill）：装进**豆包、WorkBuddy、扣子**等支持技能的 AI 客户端后，
由智能体用对话操作你自己部署的视频工作台软件——出视频、出图、配音。

直接将地址发给智能体让他安装即可
- 技能仓库：https://github.com/hubeiwuyanzhu/simple-h3-skill

## 包里有什么

```
SKILL.md                       技能主文件（YAML 头：name / description / version）
README.md                      本安装说明
references/
  01-video-prompt-spec.md      视频提示词规范（格式唯一权威）
  02-media-setup-spec.md       人物 / 素材 / 音色 / 出图操作指南
  03-api-reference.md          接口速查 + 调用顺序 + 常见错误 + 页面速查
```

整个 `H3出片助理/` 目录就是一个技能（`SKILL.md` 必须在根目录）；
同级的 `H3出片助理-skill.zip` 是同一份内容的压缩包，方便上传。

## 安装到豆包（PC 客户端，约 1 分钟）

1. 打开**豆包 PC 客户端**（手机端不行）
2. 左侧栏「插件 · 技能 · 伙伴」→ 切到**【技能】**标签
3. 右上角「+ 添加」→「上传技能」
4. 把 `H3出片助理-skill.zip` 拖进去（或点「选择文件夹」选 `H3出片助理` 目录）
5. 传完在【我安装的】里启用「H3 出片助理」

## 安装到 WorkBuddy

把 `H3出片助理` 整个文件夹放进 WorkBuddy 的技能目录即可（二选一）：

| 范围 | 放哪里 |
|---|---|
| 项目级（只在这个项目可用） | `<项目>/.workbuddy/skills/H3出片助理/` |
| 全局（所有项目可用） | `~/.workbuddy/skills/H3出片助理/` |

放好后结构是 `<目录>/H3出片助理/SKILL.md` + `references/`，新开对话即可识别。

也可以直接把下面这句发给 WorkBuddy 让它帮你装：

```
把 https://github.com/hubeiwuyanzhu/simple-h3-skill 安装成技能，放到 ~/.workbuddy/skills/H3出片助理 下
```

## 安装到扣子 / 其他客户端

- **扣子（Coze）**：在平台技能管理里上传 `H3出片助理-skill.zip`（与豆包同款技能包）。
- **其他支持 Agent Skills（SKILL.md）的客户端**：把 `H3出片助理` 文件夹放进对应的 skills 目录，常见位置：
  - Claude Code：`<项目>/.claude/skills/H3出片助理/` 或 `~/.claude/skills/H3出片助理/`
  - OpenCode：`<项目>/.opencode/skills/H3出片助理/` 或 `~/.config/opencode/skills/H3出片助理/`

## 怎么用

对话里选中「H3 出片助理」，第一句话把软件访问地址发给它：

```
软件地址是 https://xxxx，做个 15 秒竖屏的早餐店宣传视频，人物要有台词
```

它会先体检（地址通不通、生成服务起没起来）：没激活会引导你去激活页**自己填**激活码；缺什么一次只让你处理一件。
之后：你描述要什么 → 它写提示词 → 提交 → 报进度 → 给成片链接。

- 客户端能在对话里发 HTTP 请求：全流程自动跑（写提示词 → 提交 → 轮询 → 交付链接）。
- 发不了请求：它会输出可整段复制的成品（视频提示词、人物/音色描述）并告诉你去哪个页面贴。

## 更新

仓库发布新版本时：豆包在技能管理里删掉旧的重新上传新 zip；WorkBuddy 等客户端直接覆盖 `skills/H3出片助理/` 目录即可。
