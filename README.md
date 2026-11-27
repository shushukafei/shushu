# 眼科术后复查海报 Skill

按照固定的蓝白黄纸张拼贴风格制作眼科术后复查案例海报。左侧保留真实患者照片与手持牌，右侧展示术前及复查数据；中文、处方和左右眼信息独立排版核对。

## 使用

1. 下载或克隆仓库，保留整个 [ophthalmology-followup-poster](ophthalmology-followup-poster) 文件夹。
2. 在支持 Skill 的助手中加载 [SKILL.md](ophthalmology-followup-poster/SKILL.md)，或按应用支持的方式安装整个文件夹。
3. 填写 [输入模板](ophthalmology-followup-poster/input-template.md)，附本次原始照片。
4. 请求：“使用 ophthalmology-followup-poster，按固定参考风格制作海报，并独立核对文字和照片。”

**角膜厚度规则：未提供就不显示；提供时固定放在术前卡片底部第三行。**

文件夹包括设计规则、生成提示词、固定位置表、质量检查清单及无字底图。可查看 [详细说明](ophthalmology-followup-poster/README.md)。

## 无字底图

![固定拼贴版式](ophthalmology-followup-poster/assets/approved-background.png)

这是一套制作规范，不是全自动制图软件。生成终稿需可用的图像/图层编辑工具，使用原始照片并单独排版文字；不能依靠图像模型保证中文与人物细节准确。

仓库不包含患者照片、病例数据或字体文件。沿用仓库现有 [Apache-2.0 许可证](LICENSE)。
