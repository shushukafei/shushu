# See100 photo

视百年眼科术后复查案例海报 Skill。按固定的蓝白黄纸张拼贴风格，将本次真实患者照片置于左侧，术前与复查数据排在右侧；人物、手持牌和所有病例文字须独立校验。

当前模板已包含：顶部视百年原图 Logo、与海报相同的浅蓝白纸张底纹、上提且有拼贴字形的“睛益求精 无忧高清”标题、蓝色术式条、黄色姓名贴、倾斜纸卡、底部蓝白弧线和视百年地址。默认尺寸 2400×3430 px。角膜厚度不提供就不显示；提供时固定在术前卡片底部第三行。

## 安装与使用

把整个 `see100-photo` 文件夹交给支持 Skill 的 AI 助手；不要只复制 SKILL.md。GitHub 版可这样请求：

> 请从 https://github.com/shushukafei/shushu 安装 `see100-photo` Skill，读取并检查 SKILL.md，安装整个文件夹（包括 assets），并报告安装位置。

支持 skills CLI 的环境可用 `npx skills add shushukafei/shushu --skill see100-photo`。能否直接安装取决于对方平台的文件访问与安装能力。

附原始患者照片和本次确认的病例文案，再请求使用 `$see100-photo` 制作海报。默认直接用 [固定模板](assets/see100-blank-layout.png) 抠图排字，在最终 PNG 上对照原始输入做一轮核对后交付。有问题时只放大对应区域。有资料缺失时可用 [输入模板](input-template.md)，需要详细验收时使用 [质量清单](quality-control-checklist.md)。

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
