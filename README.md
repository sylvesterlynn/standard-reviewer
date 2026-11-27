# Standard Reviewer｜通用标准审查专家

**V0.2.1 Lite · Harness-agnostic Markdown Skill**

面向标准草案和修改稿的 AI 辅助审查 Skill。核心提示和模块均为 Markdown，不依赖特定 Agent Harness、专有 API、Python 运行时或独立文档解析服务。

> 兼容性说明：本包按可移植的 Markdown 指令设计，在 Pi 环境中完成了有限的案例试跑；尚未在其他 Harness 上逐一验证。实际效果取决于宿主环境能否读取文件、解析用户材料及提供所需的工具能力。

## 能做什么

- 识别标准层级、属性、法域、类型和生命周期阶段；
- 从标准正文识别专业领域，构建审查视角并说明能力边界；
- 检查材料可读性，披露正文、公式、表格、图片、附录等读取限制；
- 审查条款交叉引用、公式与单位、评分表、权重、全文术语和逻辑一致性；
- 辅助开展完整预审、定向审查、会议准备及修改稿复核；
- 区分主审复核、对抗质疑和真正的独立盲审。

适用范围包括国家、行业、地方、团体、企业标准及用户指定的国际/国外标准。默认法域为中国大陆；用户指定其他法域时应相应调整并核验依据。

## 快速使用

1. 将本仓库完整文件树放入宿主 Harness 支持的 Skill/Agent 指令目录，或在项目指令中引用 `SKILL.md`。
2. 告知 Agent：先读取 `SKILL.md`，再按其中路由加载所需的 `workflows/`、`review-engine/` 等模块。
3. 提供送审稿及可用的编制说明、引用依据、验证材料和既有意见。
4. 由 Agent 使用宿主环境可用的文档读取、图像理解、网络核验和文件保存能力执行；不可用的能力必须披露。

不同 Harness 的目录约定各异，详见 [`INTEGRATION.md`](INTEGRATION.md)。如果环境不能加载相对文件，调用方需要把主控文件和本次所需模块内容一并提供给 Agent。

## 文档入口

- [`SKILL.md`](SKILL.md)：核心角色、强制原则、工作流路由和输出要求；
- [`workflows/document-intake.md`](workflows/document-intake.md)：材料盘点和读取完整性；
- [`review-engine/document-audit.md`](review-engine/document-audit.md)：公式、表格、交叉引用及全文一致性；
- [`workflows/independent-review.md`](workflows/independent-review.md)：盲审、对抗质疑和最终整合；
- [`FILE_MANIFEST.md`](FILE_MANIFEST.md)：包内文件清单。

## 独立盲审边界

只有盲审材料不含主审报告、盲审结果先行保存且上下文确实隔离时，才可称为独立盲审。若宿主 Harness 无法提供隔离或持久保存，应改称对抗质疑/逻辑复核，或由用户在独立会话中手动完成，不得夸大独立性。

## 质量与限制

本版本已进行两个标准案例的对抗性比较试跑，但尚未完成全面回归、修改稿复核、人工金标准评估或跨 Harness 验证。输出是审查辅助意见，不替代正式专家组、主管部门、检测机构或法律专业人员的判断。文档转换、OCR和公式抽取可能产生错误；关键内容应回到原文或视觉版核对。

## License

本项目采用 MIT License，授权条款见 [`LICENSE`](LICENSE)。版权声明为 Sylvester LI（2026）。
