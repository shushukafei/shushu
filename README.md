# See100 photo

视百年眼科术后复查案例海报 Skill。采用蓝白黄纸张拼贴版式：顶部原图 Logo 与“睛益求精 无忧高清”拼贴标题，左侧真实患者照片，右侧术前及复查数据，底部视百年地址。人物、手持牌及医学文字都需独立核对。

## 安装

向支持安装 Skill 的 AI 助手发送：

> 请从 https://github.com/shushukafei/shushu 安装 `see100-photo` Skill。先读取并检查 [SKILL.md](see100-photo/SKILL.md)，再安装整个文件夹（包括 assets），完成后告诉我安装位置。

支持 [skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) 的环境可运行：

```bash
npx skills add shushukafei/shushu --skill see100-photo
```

也可以手动下载整个 [see100-photo](see100-photo) 文件夹，填写 [输入模板](see100-photo/input-template.md)，附本次原始患者照片，并请求：“使用 `$see100-photo` 制作复查海报，保留人物和手持牌原图，独立核对所有病例文字。”

**角膜厚度：未提供不显示；提供则固定在术前卡片底部第三行。** Logo 与页脚地址是当前默认品牌内容，用户本次提供新版时以新版为准。

![无患者版式模板](see100-photo/assets/see100-blank-layout.png)

此仓库不包含患者照片或固定病例数据。海报终稿需要使用原始照片，并在编辑器中准确排字；图像模型不能保证中文及人物细节正确。沿用仓库 [Apache-2.0 许可证](LICENSE)。
