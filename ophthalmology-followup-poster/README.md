# 眼科术后复查海报 Skill

用于反复制作蓝白黄、年轻精致的纸张拼贴海报：左侧真实患者，右侧术前/复查数据，小而较细的标题，保留顶部空间。

已加入直接复用的无字底图和位置表，固定蓝色笔刷条、黄色姓名贴与倾斜双卡版式。角膜厚度：**不提供就不显示，提供就放在术前卡片底部第三行**，不单独新增卡片。

## 使用

发给支持 Skill 安装的 AI 助手：

> 请从 https://github.com/shushukafei/shushu 安装 `ophthalmology-followup-poster` Skill。读取并检查 SKILL.md 后安装整个文件夹（包括 assets），完成后报告安装位置。

支持 skills CLI 的助手可用 `npx skills add shushukafei/shushu --skill ophthalmology-followup-poster`。安装器已验证能识别此 Skill 并复制全部资源。是否能直接安装取决于对方平台是否提供文件系统与安装权限。

1. 保持整个文件夹完整，交给支持读取 Skill 的助手；如需自动发现，按所用应用的 Skill 安装方式安装整个文件夹。本包仅交付，未自动安装。
2. 复制并填写 [input-template.md](input-template.md)，附本次原始患者照片及参考海报。不要只提供旧海报代替原照片。
3. 请求：“使用 ophthalmology-followup-poster，依据附件与已填写输入模板制作复查案例海报；先保留原图并排版，再完成独立文字校验。”
4. 修改可说：“仅将标题缩小、变细并增加上方留白，其余已确认内容保持。”

## 文件

| 文件 | 用途 |
| --- | --- |
| SKILL.md | 核心规则、制作及验收流程 |
| input-template.md | 每次替换的照片与病例文案 |
| generation-prompt-template.md | 无字底图生成、合成排字及独立校验提示词 |
| quality-control-checklist.md | 最终质量检查与核对记录表 |
| reference-notes.md | 原对话来源、示例与已知局限 |
| layout-reference.md | 固定版式坐标及可选厚度行规则 |
| patient-photo-workflow.md | 患者与手持牌的抠图、蒙版及左侧合成步骤 |
| assets/approved-background.png | 不含人物和文字的已确认风格底图 |

图像模型不能保证中文或身份保真。可靠终稿需要原始照片图层、单独排字及逐字复核；手持牌必须使用原照片，不能重画或覆盖文字。本包不附患者照片或固定病例数据，不提供医疗判断，也不自动发布海报。

本包沿用标准 SKILL.md 结构，无安装脚本或外部依赖。生成海报时需使用当前环境可用的图像生成工具及支持图层/中文排字的编辑器。
