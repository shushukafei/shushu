# 眼科术后复查海报 Skill

按照固定的蓝白黄纸张拼贴风格制作眼科术后复查案例海报。左侧保留真实患者照片与手持牌，右侧展示术前及复查数据；中文、处方和左右眼信息独立排版核对。

## 使用

### 发给支持安装 Skill 的 AI 助手

把下面这句话连同仓库链接发给对方；对方使用的助手需要能访问 GitHub，并有安装本地 Skill 的能力：

> 请从 https://github.com/shushukafei/shushu 安装 `ophthalmology-followup-poster` Skill。先读取仓库中的 `ophthalmology-followup-poster/SKILL.md` 和 README，检查内容；按你所在平台支持的方式安装整个 Skill 文件夹（包括 `assets`），然后告诉我安装位置和是否成功。不要只复制 SKILL.md。

支持 [skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) 的环境也可直接运行：

```bash
npx skills add shushukafei/shushu --skill ophthalmology-followup-poster
```

默认安装到当前项目；若希望所有项目可用，可加 `-g`。纯聊天平台若不能访问文件系统或不支持 Skill 安装，需按该平台的导入方式操作，不能仅凭一条消息完成安装。

### 手动使用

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
