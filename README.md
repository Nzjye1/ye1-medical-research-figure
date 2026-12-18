# Ye1 医学科研图片美化与组图

[`0.5.2-dev`](skills/ye1-medical-research-figure/SKILL.md) · [`CC BY-NC 4.0`](LICENSING.md) · [源码](#source) · [更新](#changelog) · [反馈](https://github.com/Nzjye1/ye1-medical-research-figure/issues)

用统计汇总绘制论文图，也可以直接编排已有图片。单图保留绘图脚本、数据与样式，组图记录面板位置、图源版本和有效分辨率。

[**安装**](#install) · [绘图](#plot) · [组图](#panels) · [导出与修改](#exports) · [环境](#runtime) · [相关 Skill](#related)

<a name="plot"></a>

## 统计结果绘图

可以直接读取 [Ye1 临床分析](https://github.com/Nzjye1/ye1-clinical-analysis-python) 生成的 `report.json`，也可以由 Agent 从 Excel、CSV 或其他软件的汇总表提取已报告的数值。

| 类型 | 绘制内容 |
| --- | --- |
| 回归森林图 | 按模型结果绘制效应点和区间，保留指标名称与比较依据。 |
| ROC 曲线 | 使用实际提供的曲线坐标，保留分组和评价信息。只有 AUC 时无法还原完整曲线。 |
| 生存概率图 | 对预设时间点绘制估计值与已有区间。完整阶梯曲线需要相应的事件时间及生存估计。 |
| 分组均值图 | 从分组汇总中选择指标，按组展示均值与可用的误差信息。 |

[绘图工具](skills/ye1-medical-research-figure/scripts/plot_results.py) 提供彩色和黑白风格。可按图型调整画布宽高、字号、线宽、点形、颜色、坐标轴标题、图例位置和分辨率。其他图型可由 Agent 根据已有汇总数据单独编写绘图脚本。

<a name="panels"></a>

## 多面板组图

| 功能 | 实际处理 |
| --- | --- |
| 识别图源 | 读取图像尺寸、颜色模式和文件指纹。多页 PDF 明确指定页码，自包含 SVG 在本地转换。 |
| 规则网格 | 按行列、画布尺寸、边距、间隙和标签区排列面板，等比例放置原图。 |
| 自定义布局 | 可按毫米指定每块面板的位置与宽高，保留大小不同的主图、局部图和说明区域。 |
| 编号与图注 | 保留已有标签或新增面板字母。按面板核对组别、时间点、比例尺、单位与误差线含义，再整理图注。 |
| 有效分辨率 | 按位图原始像素与最终排版尺寸计算有效 PPI，标记低于设定阈值的面板。调高导出 DPI 无法补回原图细节。 |
| 小字检查 | 有本地 OCR 时，按最终印刷尺寸查找可能过小的文字。仍需查看图例、坐标、遮挡和未识别的标注。 |
| 图源版本核对 | 复用布局时重新校验图源指纹。文件内容变化后，工具会提示重新核对，避免将替换图沿用为原版。 |

支持单帧 8 位 PNG、JPEG、TIFF，以及符合要求的 PDF 和自包含 SVG。只有合成位图时，可调整整图的排版。要改动曲线或图内文字，需要相应的绘图数据或可编辑图源。

已有可信的 ggplot `.rds` 对象时，可在 R 环境调整画布、字体和边距。由数据映射的字号保留原有含义，普通组图无需 R。

<a name="exports"></a>

## 导出与再编辑

| 交付文件 | 下次如何使用 |
| --- | --- |
| 单图 PDF、PNG、SVG，按需 TIFF | 选择适合排版和投递要求的格式。保留原始汇总与脚本，后续可以重绘。 |
| `draw.py`、`plot_data.json`、`plot_settings.json`、`styles/` | 分开保存作图程序、汇总数值、尺寸和样式。可沿用数据换配色、调整标注或重新导出。 |
| 组图 `figure.pdf`，按需 PNG 或 TIFF | 用 PDF 保留组图版面。原本是位图的面板仍然是位图。 |
| `figure.pptx` | 每个面板独立移动，新增标签可编辑。面板内的曲线和文字仍属于图片。 |
| `layout.json` 与 `receipt.json` | 前者记录版面和图源位置，后者记录生成结果及有效 PPI 提示。布局包含本地路径，留在本机用于追溯。 |

每次重绘或重新组图都另存到新目录。输入图件、原始稿件和已有分析结果保持不变。实际输出按 [结果绘图说明](skills/ye1-medical-research-figure/references/plotting.md) 与 [组图说明](skills/ye1-medical-research-figure/references/execution.md) 区分。

<a name="install"></a>

## 安装

### 方式一 · 执行命令

```bash
npx skills add Nzjye1/ye1-medical-research-figure
```

### 方式二 · 直接交给 Agent

```text
请安装这个 Skill https://github.com/Nzjye1/ye1-medical-research-figure
```

命令行需要 [Node.js 22.20.0 或更高版本](https://github.com/vercel-labs/skills#readme)。交给 Agent 时，需要它能访问 GitHub 并导入 Skill。[指定 Agent](https://github.com/Nzjye1/ye1-clinical-article-assistant#agents) · [检查与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#manage)

<details>
<summary>手动导入</summary>

[下载通用 ZIP](https://raw.githubusercontent.com/Nzjye1/ye1-medical-research-figure/main/downloads/ye1-medical-research-figure-skill.zip)，解压后导入完整的 `ye1-medical-research-figure` 文件夹。

</details>

<a name="runtime"></a>

## 运行条件

- **基本组图**　Python 环境使用 [基础依赖](skills/ye1-medical-research-figure/requirements-python.txt)。单独排版已有图片无需安装统计绘图库。
- **按需加载**　[统计绘图](skills/ye1-medical-research-figure/requirements-plotting.txt)、[SVG 转换](skills/ye1-medical-research-figure/requirements-svg.txt)、[位图导出](skills/ye1-medical-research-figure/requirements-render.txt) 和 [PowerPoint](skills/ye1-medical-research-figure/requirements-pptx.txt) 分别提供依赖说明。小字筛查需本机可用的 Tesseract。
- **图源处理**　先核对图内烧录的身份信息和元数据。使用获准的图源与汇总数据，保留原始实验信息，患者逐行记录留在本地。

<a name="related"></a>

## 相关 Skill

| 项目 | 可接续的工作 |
| --- | --- |
| [Ye1 临床分析](https://github.com/Nzjye1/ye1-clinical-analysis-python) | 生成分组汇总、回归系数和区间等绘图依据。 |
| [Ye1 医学论文写作](https://github.com/Nzjye1/ye1-paper-writing) | 依据定稿图和已确认的统计量撰写结果段落、图题和图注。 |
| [Ye1 医学论文图形摘要](https://github.com/Nzjye1/ye1-graphical-abstract) | 从原图中选取支撑主要结论的面板，组织图形摘要。 |
| [Ye1 医学文献精读与汇报](https://github.com/Nzjye1/ye1-medical-literature-reading) | 在汇报中放入论文图件、来源和逐页讲者备注。 |

[临床文章助手 · 全部 15 项](https://github.com/Nzjye1/ye1-clinical-article-assistant#tools) · [安装与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#install)

<a name="source"></a>

## 仓库目录

[指引与工具](https://github.com/Nzjye1/ye1-medical-research-figure/tree/main/skills/ye1-medical-research-figure)位于 `skills/ye1-medical-research-figure/`。

- [`SKILL.md`](skills/ye1-medical-research-figure/SKILL.md)　区分重绘、组图、修改与图注核对。
- [`scripts/plot_results.py`](skills/ye1-medical-research-figure/scripts/plot_results.py)　从统计汇总绘制单图，并按保存的参数重新绘图。
- [`scripts/figure_tool.py`](skills/ye1-medical-research-figure/scripts/figure_tool.py)　检查图源、布局、组图、导出和有效 PPI。
- [`scripts/readability_audit.py`](skills/ye1-medical-research-figure/scripts/readability_audit.py)　按目标物理尺寸筛查小字。
- [`scripts/restyle_ggplot.R`](skills/ye1-medical-research-figure/scripts/restyle_ggplot.R)　调整可信 ggplot 对象的画布、字号及边距。
- [`references/execution.md`](skills/ye1-medical-research-figure/references/execution.md)　输入格式、布局选项、依赖和输出文件。

<a name="changelog"></a>

## 更新记录

- [2026-11-11](https://github.com/Nzjye1/ye1-medical-research-figure/commit/b60e39d633085b615b5636b99faf8f6655b695f1)　补充绘图样式与 R 脚本的恢复方式，便于导入后使用。
- [2026-11-11](https://github.com/Nzjye1/ye1-medical-research-figure/commit/4bb74d4548768dbfcc2924084e85924e23ed02f5)　为 SkillHub 导入保留完整的许可文本。

[查看完整提交记录](https://github.com/Nzjye1/ye1-medical-research-figure/commits/main/)

## 许可

Ye1 有权授权的自有内容采用 [CC BY-NC 4.0](LICENSE)（署名、非商业性使用）。第三方材料保留原许可，历史 MIT 授权继续有效。详见[许可说明](LICENSING.md)。

反馈请附系统、Agent、版本和脱敏后的问题描述。请勿提交患者记录、未公开稿件、账号信息或原始日志。

[查看仓库](https://github.com/Nzjye1/ye1-medical-research-figure/tree/main) · [浏览 Issues](https://github.com/Nzjye1/ye1-medical-research-figure/issues) · [报告问题或建议功能](https://github.com/Nzjye1/ye1-medical-research-figure/issues/new) · [Ye1 主页](https://github.com/Nzjye1/Nzjye1)
