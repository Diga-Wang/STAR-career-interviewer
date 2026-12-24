# star-career-interviewer
关键词：STAR法则、职业采访、面试准备、JD匹配、简历定制、Claude Skill、求职。
一个用于求职的Skill：像资深猎头/深度采访记者一样，用STAR法则挖掘求职者的真实职业经历，并在过程中主动核实数字、拒绝编造好看但站不住脚的成果，最终产出一份“经得起面试官追问”的经历素材库，再对照目标岗位JD做匹配度分析和定制简历。

## 下载

- **Claude 直接安装**：到 [Releases](https://github.com/Diga-Wang/STAR-career-interviewer/releases) 下载 `star-career-interviewer.skill`
- **任意 AI 粘贴即用**：下载 `star-career-interviewer-full.md`（单文件全量版）
- **看源码 / 二次开发**：下载 `star-career-interviewer-source.zip`，或直接 clone 本仓库

## 这个Skill解决什么问题

大部分“AI写简历”工具的思路是：让AI把你的经历“包装”得更好看，往往会鼓励使用夸张、凑整的数字（“效率提升50%”“带领团队突破200%增长”），这些数字一旦被面试官追问来源，很容易露馅。

这个Skill反过来做：

1. 像深度采访一样逐段追问你的经历，而不是让你自己总结几句话了事
2. 主动核实数字，遇到凑整、模糊、或用户自己也说不清楚来源的数字，直接指出问题，而不是照单全收
3. 要求上传截图/文件作为证据，和口述内容比对，发现不一致的地方明确指出
4. 最终产出的经历素材库，每一条关键数据都标注了依据
5. 支持第二阶段：粘贴目标岗位JD，逐条拆解匹配度，诚实标注缺口，只用已核实的经历生成定制简历，不为了凑关键词编数据

## 安装方式

### 方式一：Claude.ai（网页/App）

1. 下载本仓库Release中的 star-career-interviewer.skill 文件
2. 打开Claude.ai，把这个文件发送到对话框
3. 界面会出现一张“Save skill”卡片，点击安装
4. 之后在对话中提出“帮我做职业深度采访”“模拟面试挖掘经历”“帮我分析这个岗位匹配度”等类似请求，会自动触发

需要账号/组织开启了Skill安装权限，如果没看到安装入口，说明尚未开放该功能。

### 方式二：Claude Code / 本地环境

将本仓库整个 star-career-interviewer/ 文件夹放入Claude Code读取 Skill 的目录（具体路径请参考 Claude Code 官方文档），或直接 git clone 本仓库到该目录下。

```bash
git clone https://github.com/Diga-Wang/STAR-career-interviewer.git
```

### 方式三：直接粘贴使用（无需安装）

不使用 Claude 的用户，直接下载仓库根目录下的star-career-interviewer-full.md这一个文件。它把 SKILL.md 和所有 references/ 参考文件合并成了单个文件，不用再分别复制多份内容。

根据你用的工具，选一种方式：

ChatGPT（有Projects/ 自定义GPT功能的账号）：新建一个Project，把这个 .md 文件作为知识库文件上传，或粘贴进“Instructions”自定义指令框。之后这个 Project 里的每次对话都会自动带上这份说明。
Gemini（Gems）：新建一个Gem，把文件内容粘贴进Gem的说明/指令框，保存后即可复用。
其他任意AI工具（包括不支持自定义指令的简单聊天界面）：直接打开这个 .md 文件，全选复制，粘贴到对话最开头，接一句“请按照这份说明帮我做深度职业采访”，即可在当前对话中使用完整功能。缺点是不支持“自定义指令/知识库”的工具，每开一个新对话都要重新粘贴一次。

## 使用方式

阶段一：深度采访

直接说“我想做一次模拟面试/深度职业采访，帮我梳理经历”，Claude会按时间线，每次问2-3个问题，逐步深挖你的每段经历。过程中如果你上传相关的截图或文件（工作记录、数据后台、公开信息等），Claude会主动核实数字是否一致。

阶段二：JD匹配

采访完成后（或已有整理好的经历），直接把目标岗位的JD文本或截图发给Claude，说“帮我分析这个岗位和我的匹配度”，会得到：

逐条JD要求的拆解与匹配证据
硬性门槛是否满足的诚实判断
综合匹配度评估（附理由，不是孤立打分）
一版只使用已核实经历、未编造数据的定制简历

## 核心原则

贯穿整个Skill的唯一底线：诚实优先于好看。产出一份朴素但每个细节都能被追问到底的经历。

## 文件结构

```
star-career-interviewer/
├── SKILL.md                              # 主文件，定义触发条件与两阶段流程
└── references/
    ├── opening_questions.md              # 无简历时的开场提问模板
    ├── education_and_tools_checklist.md  # 教育背景与工具/软件清单核对表（强制环节）
    ├── probing_techniques.md             # 追问技巧库
    ├── verification_workflow.md          # 数字核查具体流程
    ├── experience_bank_template.md       # 阶段一产出文档结构模板
    └── jd_matching_template.md           # 阶段二JD拆解对照表模板
```

## License

MIT
