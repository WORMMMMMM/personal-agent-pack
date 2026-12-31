# Project map

这里记录项目与工作领域的入口。最新进度、业务记录和详细上下文留在原处；开始工作前从入口读取。路径与会话 ID 是定位线索，不保证每台设备都能访问。

## 个人 Skill Hub

- 用途：维护个人信息、偏好、工作流与本地图。
- 主库：https://github.com/WORMMMMMM/personal-agent-pack （私有）
- 本地位置：当前克隆目录；不固定某台设备的绝对路径。
- 工作约定：[AGENTS.md](AGENTS.md)；维护方式：[维护技能](skills/maintain-personal-hub/SKILL.md)。

## 工作领域与资料入口

### AI 空间（SER8）

- 用途：AI 服务器与个人 NAS；AI 团队的常驻执行锚点（角色分工见 [TEAM.md](TEAM.md)）。
- 入口：实验室内的固定 IP 主机 SER8；实验室外经 WireGuard 接入内网后访问。
- NAS：数据在 `C:\Users\ziming\NAS`（SER8 个人工作空间内）；SMB 共享名 `NAS` 自 2026-10-19 起指向 `C:\Users\ziming`（用户目录），Mac 挂载于 `/Volumes/NAS` 即用户目录，NAS 资料位于其下 `NAS/` 子目录；手机经 WireGuard 接入。2026-10-16 从 `C:\NAS` 迁入工作空间。
- NAS 分区按用户在做的事情：`Robomaster`、`辅导员`、`学校课程`、`科研`、`生活`、`阅读`；课程资料在 `学校课程`、论文与书在 `阅读`，Mac 本地对应资料已于 2026-10-15 迁入。
- lookup: 部署与运行现状以主机实际状态为准，不在主库记录进度。
- 主机身份：本机 Windows 台式机（DESKTOP-7F43U5M）提供 SMB 共享 `NAS`（2026-10-19 起指向 `C:\Users\ziming`，NAS 数据在其 `NAS` 子目录），即 SER8 工作空间所在的那台常开主机（2026-10-18 核实）。

### 个人财务系统（SER8）
- 用途：汇总微信、支付宝和中国银行储蓄卡流水，按月对账；现阶段只记流水，长期目标包括资产管理。
- 财务记录与日常记账入口：SER8 上 T3 Code「个人财务」项目中的同一线程。2026-12-31 用户指定该项目，已核对 main 分支与 Mac 财务源码一致。
- 原开发入口：Mac 上 T3 Code「财务系统」项目，根目录 README.md 记录开发状态，ledger/ 存放源码。运行入口：SER8 用户目录下的 ledger/，部署说明见其中的 README.md。凭据和账本留在运行环境。（2026-12-15 用户交接并核实）

### 语音收件箱（SER8）

- 入口：NAS 资料目录下 `VoiceInbox/incoming/`，仅放待转写的录音。手机端（vivo X80）已通过 FolderSync 单向上传 `/sdcard/Recordings/Record/`（即时同步 + 每 5 分钟定时，允许 Wi-Fi 与 5G 计量连接，排除 2026-12-13 前旧录音及 `Call`/`SmartAnswer` 等子目录，已开允许后台耗电与自启动）。
- 处理：SER8 Windows 计划任务 `VoiceInbox` 每分钟检查，`workspace/voice-inbox/inbox.py` 调用 `video-pipeline` 本地 Qwen3 ASR。`VoiceInbox/notes/<音频 SHA256>/` 保留原音、`note.txt` 和带时间戳的 `transcript.json`。错误见 `VoiceInbox/state/errors.log`。
- 分发：采用半自动整理（2026-12-15 用户确认），规则在 [schedule-and-diary](skills/schedule-and-diary/SKILL.md) 第五节，并接入每晚回顾；只处理无 `triaged.json` 的新条目，确认后再写入 Notion Diary / 目标进展 / 日历并写入 `triaged.json` 标记。
- 验证：2026-12-14 至 2026-12-15 已完成 vivo X80 真实录音经 5G + WireGuard 自动上传与本地 Qwen3 ASR 转写全链路实测。

### GLM（TsingYun 中转站）

- 用途：给批量、重复、可并行的工程活与常驻任务提供便宜额度；对应 [TEAM.md](TEAM.md) 的中级工程师。
- service: OpenAI 兼容中转站，`https://39.96.77.156/v1`。联网即可直连，不绑定某台机器。
- models: `glm-5.2`、`glm-5.3`、`glm-5.3-flash`。三者都是推理模型，正文可能只出现在 `reasoning_content`；调用要给足 `max_tokens`，并同时读取 `content` 与 `reasoning_content`。
- 已接入: Windows/SER8 主机的 Command Code —— BYOK provider id `tsingyunglm`，定义在 `~/.commandcode/providers.json`；密钥存在 `~/.commandcode/auth.json` 的 `tsingyunglm.key`（0600），不进主库。
- lookup: 在 Command Code 里用 `/connect` 查看该 provider、用 `/model` 选用 `tsingyunglm/*`。切成 BYOK 模型后，会话内的压缩、子代理、标题生成也一并走它，不会回落到主计划额度。脚本或其他 agent 直接按 OpenAI 兼容调用：

  ```bash
  curl -s https://39.96.77.156/v1/chat/completions \
    -H "Authorization: Bearer $GLM_API_KEY" -H "Content-Type: application/json" \
    -d '{"model":"glm-5.3-flash","messages":[{"role":"user","content":"..."}],"max_tokens":2048}'
  ```

- 派活（其他 agent 让 GLM 动手改文件、跑命令）：先切到任务目录，再无头启动 Command Code，`--local-only` 保证只走中转站、不耗 Command Code 额度：

  ```powershell
  commandcode --no-auto-update --local-only --skip-onboarding --trust --no-session -m tsingyunglm/glm-5.3-flash --yolo --max-turns 10 -p "<任务>"
  ```

  `-p` 无头模式默认扣下写文件与 shell 工具，不加 `--yolo` 只能读不能写（accept-edits 加 `--tools-all` 也不行）；`--no-auto-update` 防止调用时自行升级。yolo 下它可在当前目录随意读写执行，工作目录只给任务文件夹。Claude Code 侧在 `~/.claude/settings.json` 用一条匹配上述命令前缀（到 `-m tsingyunglm/` 为止）的 PowerShell allow 规则免确认（2026-10-18 用户确认采用 yolo）。
- caution: 第三方中转站，提示词与回复都经过它。辅导员资料里的学生个人信息、涉密科研数据不得经此发送。
- verified_on: 2026-10-18
- verification: `GET /v1/models` 返回上述三个模型；`POST /v1/chat/completions`（`glm-5.3-flash`）实测正常返回；Claude Code 经上述无头命令调起 `tsingyunglm/glm-5.3-flash`，在临时目录完成读文件、求和、写文件并回读核对（2026-10-18）。

### RoboMaster 哨兵导航

- 用途：TsingYun 战队哨兵的感知与导航。
- 仓库：https://github.com/TsingYun-RoboMaster/RM_Vision_Sentry
- 开发入口（2026-12-17 核对）：SER8 上 T3 Code「哨兵导航」主目录为 `~/workspace/T3/RM_Vision_Sentry/`。Mac 原项目保留历史会话，目录为 `~/RM_Vision_Sentry/`，地图工具另在 `~/workspace/navigation_map_tool/`。SER8 上的 `~/workspace/RM_Vision_Sentry/` 与 Mac 可能处于不同分支，续开发前核对工作树、提交和部署版本。
- 历史讨论：T3 项目下按地形感知与过洞、实车与地图、定位规划与脱困、学习式感知、仿真性能与调研、早期仓库与适配分为六个线程。首条消息有本地会话来源编号。
- 硬件：Jetson Thor 与 NUC，在实验室内网（见 [个人信息](profile/about.md)）。
- lookup: 先读仓库内的 AGENTS.md／AI_CONTEXT.md 等上下文文件，以仓库和实机现状为准。

### 光谱偏振

- 用途：光谱偏振重建、相机采集与机器狗验证、论文图制作。
- 开发入口（2026-12-17 核对）：SER8 上 T3 Code「光谱偏振」主目录为 `~/workspace/T3/Spectral-Polarization-Robot-Demo/`。Mac 原项目保留历史会话，目录为 `~/Spectral-Polarization-Robot-Demo/`。分析与作图材料在 `~/workspace/偏振分析/` 和 `~/workspace/论文Fig6/`。SER8 上的研究资料在 `~/workspace/spectro-polarimetric-robot/`，训练代码和权重需按实验记录核对所在机器与版本。
- 历史讨论：T3 项目下按重建网络与训练、相机与机器狗及论文图分为两个线程，首条消息有本地会话来源编号。

### 课程

- local: Mac 上 `~/School/<课程名>/`，每门课一个文件夹。
- lookup: 用户给出课程或文件夹时先读其中资料；作业要求以资料原文为准。

### 辅导员事务

- 用途：所带本科班级与学生事务。目录即事务分类：成绩与排名、学生信息（班级名单、摸排与搬家统计）、奖学金评选、发展对象、助学金谈话材料、全球胜任力涵评、心理危机重点案例汇报。
- local: 本机 `C:\Users\ziming\NAS\辅导员`（NAS 同步目录）。
- lookup: 用户问及某位同学、某个班级或辅导员相关事务时，先遍历该目录定位文件，读原文再作答；同一主题常同时有原始版与"已填写／整理"版，按文件名与日期取最新；答案要能指出依据的文件。
- tooling: xlsx 用 openpyxl、旧版 xls 用 xlrd、docx 用 python-docx、pdf 用 pypdf（本机 Python312 已装）。m4a 谈话录音本机无转写能力，需要时如实说明。
- freshness: 以目录内文件实际内容为准；学生个人信息不回写到主库。
- verified_on: 2026-10-16
- verification: 已列出目录树（深度 3）；成功读取 `学生信息\无45班级名单_待定.xlsx`（31 人、10 字段），确认可读。

### 视频 → 文字稿 → 报告

- 用途：给一个视频链接（B 站、YouTube 等 yt-dlp 支持的站点），产出带时间戳文字稿，再据此写报告。
- local: `C:\Users\ziming\workspace\video-pipeline`（SER8 本机）。
- 用法: `powershell -ExecutionPolicy Bypass -File pipe.ps1 -Url "<链接>"`；术语密集内容加 `-Model medium`；无视平台字幕强制转写加 `-ForceAsr`。
- 产物: `jobs\<BV号>[_p分P]\` 下的 `metadata.info.json`、`audio.wav`、`transcript.srt`、`transcript.timed.txt`、`transcript.json`、`report.md`。
- 策略: 平台中文字幕优先（不占 CPU）；没有字幕才下载音频并本地转写。
- tooling: yt-dlp（Python 模块）、ffmpeg（WinGet 包目录，不在 PATH）、faster-whisper 1.2.1 + PyAV 18（**PyAV 19 会报 `metadata_errors` 错，需 `<19`**）；模型走 `HF_ENDPOINT=https://hf-mirror.com`，CPU int8。
- 报告: 按 `report_template.md` 的九段结构写，逐条附时间戳；只在幻灯片里的图表/代码需要按时间抽帧另看。
- verified_on: 2026-10-19
- verification: `BV1i88A65E7r`（25:08）实测跑通：下载音频 → 16k 单声道 wav → 转写 395 段，RTF 0.149（225 秒）。同一音频换 `medium`：432 段、RTF 0.448（676 秒），「哨兵 / Mid-360 / 仿真」等同音错误消失，但专业术语（闭式求解、麦轮）仍会错；术语密集的内容可再给 `asr.py --initial-prompt` 塞领域词表。产出 SRT/时间戳文本/JSON，并生成 `report.md`。

### 阅读

- local: Mac 上 `~/Readings`（论文、书籍与批注整理）；阅读笔记见下方 My readings。

### 发票与报销

- local: Mac 上 `~/发票`。
- lookup: 按 [个人偏好](preferences/core.md) 的报销规则整理；明细不进主库。

### calendar

- service: Google Calendar（主日历，唯一真相源；2026-10-13 起）
- calendar_id: zzm3312@outlook.com
- timezone: Asia/Shanghai
- access: 当前环境有 Google Calendar 连接器/MCP 就用连接器/MCP（如 SER8 上 T3 Code 的 `google-calendar` MCP `@cocal/google-calendar-mcp`，或 claude.ai 连接器）；没有就用服务账号 calendar-bot@my-calendar-509705.iam.gserviceaccount.com，已被授予该日历“更改活动”权限，密钥在各设备 `~/.config/gcal-service-account.json`。服务账号模式下（含 SER8 T3 Code MCP）须显式传 `calendarId: zzm3312@outlook.com`。两者都没有时如实说明尚未读写。
- tooling: SER8 T3 Code 已配置 `google-calendar` MCP（`@cocal/google-calendar-mcp` + 服务账号密钥 + `127.0.0.1:7897` 代理，2026-12-11 起；同时已配置官方远程 `notion` MCP `https://mcp.notion.com/mcp`，待首次 OAuth 授权）；无连接器/MCP 的设备仍可用 my-calendar 技能 `scripts/gcal.py`（list / add / delete / free；默认走 127.0.0.1:7897 代理）。该脚本不在主库，只有没有连接器的设备需要。
- lookup: 用当前可用的方式按绝对日期查询与写入；写入前先查冲突，写入后回读核对。
- freshness: 以日历实时内容为准；旧会话只帮助消歧，不能证明事件仍存在。
- sync: 写入后自动同步到手机系统日历与 Notion Calendar（用户侧已连接同一账户）。
- retired: 旧 Notion「日程」库（database_id 8ee00760-8cab-4ee3-afba-39d5ad76725b）同日退役，勿再写入。
- verified_on: 2026-12-11
- verification: 2026-10-13 服务账号脚本在 Mac 与 SER8 两端完成读写实测；2026-10-14 claude.ai 连接器只读核实主日历与时区；2026-12-11 SER8 `@cocal/google-calendar-mcp` 服务账号模式完成 `list-events` 实测（返回真实日程）。

### Diary

- service: Notion
- title: Diary
- url: https://www.notion.so/7045a496edab4b9b896586b6aff25a53
- data_source: collection://34a17deb-ccf7-4166-a1c1-b95246357d1a
- action_view: view://3701d33e-29f7-817a-ae1f-000c1f8f6563
- fields: title: 标题；datetime: 时间；date: 日期；type: 类型；original: 原文
- lookup: 读取 schema，按行动发生日期查询；读取原文和起止时间查重、校正。
- freshness: 以 Notion 实时记录和视图过滤为准；导航只保存定位信息。
- verified_on: 2026-10-09
- verification: 本会话成功读取数据源 schema；未读取或复制日记条目。
- source_thread: 019e7913-0c15-7082-8813-681ebd27d93e

### 目标和工作计划

- service: Notion
- title: 目标和工作计划
- url: https://app.notion.com/p/1f21d33e29f780f5ae6dfeef083cf174
- data_source: collection://1f21d33e-29f7-801c-98a3-000b951aed27
- lookup: 读取当前 schema，查询目标状态和目标页，再找相应子页面、每日记录及提醒约定。
- freshness: 活跃目标、目标数值、周期起点和提醒资格均从目标页读取；不在 Hub 固定。
- verified_on: 2026-10-09
- verification: 本会话成功读取数据源 schema。
- source_thread: 019e9d92-b463-7eb3-b29e-195acdc0507a

### 减脂每日记录

- service: Notion
- title: 减脂每日记录
- data_source: collection://6780d0cf-4f44-4204-9d8f-78e8cb218cac
- lookup: 从当前目标页核实子数据库关联，按当地日期查询；一个目标一天一条结构化记录。
- freshness: 此位置来自现有技能，运行时重新核实。当前体重、目标值和饮食周期不复制进 Hub。

### 思维场

- service: Notion
- title: 思维场
- url: https://app.notion.com/p/15cc3a98bd1a4c9d93d37127ff308a05
- lookup: 先读取页面原文，再讨论其中的认知点、思维链、信任边界和现实锚点。
- freshness: 以页面最新内容为准；区分用户模型、外部理论与助手建议。
- verified_on: 2026-10-09
- verification: 成功读取页面；正文仍在 Notion。
- source_thread: 019fd6b7-4d63-7ef1-b5f3-612293aa522c

### My readings

- service: Notion
- title: My readings
- data_source: collection://1dd1d33e-29f7-80b4-9078-000bc143de98
- lookup: 按论文或主题查询现有阅读笔记；保留作者摘录与用户批注的来源。
- verified_on: 2026-10-09
- verification: 成功读取数据源 schema。

### 文章输出

- source_thread: 01a08b48-481b-7d91-858e-59d23efe5365
- title: 文章输出
- lookup: 优先用本次提供的原文、论文和批注；历史文章按会话或本地路径检索，仅在相关时读取。
- local_readings: /Volumes/NAS/NAS/阅读（SER8 NAS；Mac 经 SMB 挂载用户目录，NAS 数据在其 `NAS/` 子目录；原 ~/Readings 已迁入）
- freshness: 当前任务的资料优先，旧文不作为新论文事实证据。

### 早报

- source_thread: 019ffe20-06b3-7713-b445-5b09f664db15
- title: 早报
- scheduler: SER8（`DESKTOP-7F43U5M`）T3 Code 定时任务（项目 `personal-agent-pack`，默认模型 `antigravity / gemini-4-neon` High，2026-12-11 起接管）：「每日早报」`scheduled-task:024a1d8f-633d-4486-8b7f-28d0723c584b`，每天北京时间 05:55（含周六），只跑每日简报分支；「每周深读」`scheduled-task:37d7dc07-8f2f-4b9f-a6e8-df0201d719e3`，每周六北京时间 11:55，只跑每周深读分支。两项均由 `gemini-4-neon`（High）与 `codex / gpt-6.3-astra`（2026-12-13 由 `gpt-6.2-sol` 切换）分别独立执行后由 `gemini-4-neon` 合并核验（规则写在 `skills/fact-first-briefing/SKILL.md`）。结果在每次新建的 T3 Code 线程中输出。定时任务提示词只负责触发并指向主库技能原件。原 Claude Code 定时任务（`trig_01X5AHczQFhXsv2QRrty2LFU`、`trig_01HQN7vyTPSv7x6e36eJoeyT`）待用户停用。
- lookup: 用网络一手来源核实新闻；每个分支按周期只触发一次，不需查找往期去重。
- freshness: 调度时间以 SER8 T3 Code 定时任务为准，修改时同步本条。

### 每周回顾

- source_thread: 019fff53-320a-75e2-aa55-132bff7dfc8c
- title: 每周回顾
- scheduler: SER8（`DESKTOP-7F43U5M`）T3 Code 定时任务「每周回顾」`scheduled-task:2f34c848-c127-4673-8848-04e26204c9fd`（项目 `personal-agent-pack`，默认模型 `antigravity / gemini-4-neon` High，2026-12-11 起接管），每周日北京时间 20:55，只读不写，结果在每次新建的 T3 Code 线程中输出。提示词只负责触发，规则在 `skills/weekly-review/SKILL.md` 里。原 Claude Code 定时任务（`trig_01P9W8nRKDQ7vvLxvb3PyPwi`）待用户停用。
- lookup: 读当前 Notion 目标、本周 Diary 与日历；读不到的会话来源在结果中说明。
- freshness: 按自然周；配置变更、讨论或失败运行不算完成回顾。

### daily_review

- scheduler: SER8（`DESKTOP-7F43U5M`）T3 Code 定时任务「每晚回顾」`scheduled-task:d39ea6f2-7570-41a4-a8cf-4ddde9796634`（项目 `personal-agent-pack`，默认模型 `antigravity / gemini-4-neon` High，2026-12-11 起接管），每天北京时间 22:55，按 `skills/schedule-and-diary/SKILL.md` 第三节执行，结果在每次新建的 T3 Code 线程中输出，补充直接回复该线程。提示词只负责触发，规则在技能原件里。原 Claude Code 定时任务（`trig_01MrqzJ3ALN5PTavdF3GJSry`）待用户停用。
- context_reference: ~/Documents/Dariy/AI_CONTEXT.md
- lookup: 日历预约为输入，Notion Diary 为输出；按所回顾日期读取当天事件与现有记录。
- freshness: 被明确要求回顾或上述定时任务触发时才执行。

## 添加项目

发现用户明确的新项目，或已知项目入口发生变化时，补充：项目名称、用途、仓库或页面入口、最新状态／上下文文件位置。只写已经核实的内容；不要从旧会话推断项目仍活跃，也不要复制任务日志。
