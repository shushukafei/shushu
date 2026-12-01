# See100 photo

视百年眼科术后复查案例海报 Skill。按固定的蓝白黄纸张拼贴风格，将本次真实患者照片置于左侧，术前与复查数据排在右侧；人物、手持牌和所有病例文字须独立校验。

当前模板已包含：顶部视百年原图 Logo、与海报相同的浅蓝白纸张底纹、上提且有拼贴字形的“睛益求精 无忧高清”标题、蓝色术式条、黄色姓名贴、倾斜纸卡、底部蓝白弧线和视百年地址。默认尺寸 2400×3430 px。角膜厚度不提供就不显示；提供时固定在术前卡片底部第三行。

## 安装与使用

把整个 `see100-photo` 文件夹交给支持 Skill 的 AI 助手；不要只复制 SKILL.md。GitHub 版可这样请求：

> 请从 https://github.com/shushukafei/shushu 安装 `see100-photo` Skill，读取并检查 SKILL.md，安装整个文件夹（包括 assets），并报告安装位置。

支持 skills CLI 的环境可用 `npx skills add shushukafei/shushu --skill see100-photo`。能否直接安装取决于对方平台的文件访问与安装能力。

每次制作先填写 [输入模板](input-template.md)，附原始患者照片和本次确认的病例文案，再请求使用 `$see100-photo` 制作海报。以 [无患者模板](assets/see100-blank-layout.png) 为版式起点，按 [照片流程](patient-photo-workflow.md) 抠图合成，在编辑器中准确排字，并按 [质量清单](quality-control-checklist.md) 独立复核。图像模型不能保证中文、数字、人物或手持牌文字准确。

## 文件

| 文件 | 用途 |
| --- | --- |
| SKILL.md | 核心设计、照片保护与制作规则 |
| input-template.md | 每次替换的原照片与病例数据 |
| generation-prompt-template.md | 底图、合成、文字核对提示词 |
| quality-control-checklist.md | 独立验收清单 |
| layout-reference.md | 新版 2400×3430 位置表 |
| patient-photo-workflow.md | 非生成式抠图与手持牌保护 |
| reference-notes.md | 风格来源与案例边界 |
| assets/see100-blank-layout.png | 无患者、无病例数据的当前模板 |
| assets/see100-logo.png | 用户提供的原图 Logo |
| assets/see100-title-overlay.png | 标题设计图层参考 |
| assets/approved-background.png | 旧版无字纸张底图 |

本包不含患者照片或固定病例数据，也不提供医疗诊断。Logo 与地址属于当前品牌默认内容；若本次用户明确提供新版本，以本次输入为准。
