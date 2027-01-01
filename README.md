# 研简 · YanJian PPT

**把论文讲清楚，做成可编辑的中文学术报告。**

研简是一套中文学术报告 Skill，适合组会、论文分享与答辩预演。它从听众需要理解的问题出发，用直观图解、可复算的例子和有出处的数据讲清论文。正文保留关键推理，讲解细节放进演讲者备注，少用套话和装饰。

[快速开始](#快速开始) · [示例 PPTX](examples/deepoly/deepoly-zh.pptx) · [完整 PDF](examples/deepoly/deepoly-zh.pdf) · [逐页讲稿](examples/deepoly/逐页讲稿.md)

[![DeePoly 第 07 页：用两张同尺度曲线图和配点公式解释训练后如何重配输出系数](examples/deepoly/previews/slide-07.png)](examples/deepoly/previews/slide-07.png)

*DeePoly 示例第 07 页：对比固定特征与改变组合系数。点击看原图。*

## 从直观例子到实验证据

<table>
<tr>
<td width="50%"><a href="examples/deepoly/previews/slide-06.png"><img src="examples/deepoly/previews/slide-06.png" alt="第 06 页：三幅同尺度曲线比较加密与升阶"></a><br>06 · 直观对照</td>
<td width="50%"><a href="examples/deepoly/previews/slide-15.png"><img src="examples/deepoly/previews/slide-15.png" alt="第 15 页：用独立样值消去剩下的自由度"></a><br>15 · 手算推导</td>
</tr>
<tr>
<td width="50%"><a href="examples/deepoly/previews/slide-18.png"><img src="examples/deepoly/previews/slide-18.png" alt="第 18 页：域内配点与界面装配"></a><br>18 · 方法图解</td>
<td width="50%"><a href="examples/deepoly/previews/slide-29.png"><img src="examples/deepoly/previews/slide-29.png" alt="第 29 页：两套计算配置的误差与成本并列"></a><br>29 · 实验解读</td>
</tr>
</table>

32 页示例取材于 Li Liu、Yijun Dai、Heng Yong 的预印本 [*DeePoly: A Hybrid Trial-Space Method for Function Approximation and PDEs*（2026-07-25）](examples/deepoly/来源.md)。图组是新版 PDF 的实际页面，非重绘宣传图。

[兼容主版](examples/deepoly/deepoly-zh.pptx) · [公式编辑版](examples/deepoly/deepoly-zh-editable.pptx) · [图表与数据出处](examples/deepoly/来源.md) · [可选黑白母版](skills/yanjian-ppt/assets/yanjian.potx)

## 快速开始

下载仓库，保留 [skills/yanjian-ppt](skills/yanjian-ppt/) 整个目录。根据使用环境任选一种方式：

- **支持 Skill 的工具**：将整个目录导入工具的技能库，按名称调用 `yanjian-ppt`。
- **能读取项目文件的助手**：在仓库根目录打开会话，请它先读 [SKILL.md](skills/yanjian-ppt/SKILL.md)，再按相对路径读取所需规范和母版。

把论文放在工作区，直接发送以下要求：

```text
使用 yanjian-ppt，根据 paper.pdf 制作一份 20 分钟中文组会报告。
听众是同方向研究生，尚未读过这篇论文。先检查背景、方法和实验之间的衔接。
用一幅图或一个可手算的例子讲清核心方法，区分论文结论和教学示例。
交付可编辑 PPTX、PDF、逐页讲稿和来源清单。
```

生成文件需要可创建和编辑 PPTX 的工具；检查最终版面还需要能渲染幻灯片。详见[使用指南](docs/使用指南.md)。

- **生成**：提供论文或获准使用的原始材料，说明听众、时长、重点和目标查看器。没有依据的结论单列为待核项。
- **局部修改**：给现有 PPTX、页码、修改范围和不能改动的内容；输出新副本，并核对备注、跳转与未授权页面。
- **只读评审**：给放映稿及对应原证；按页列问题、证据和优先级，不改文件。命令示例见[使用指南](docs/使用指南.md)。

## 可编辑范围与字体

示例的文字、表格、形状、原生导航和演讲者备注可继续编辑；论文原图是图像。兼容版的公式为可编辑文本和上下标，公式编辑版另含 42 个结构化 OMML 公式及其文本回退。PDF 固定外观，不能代替 PPTX 编辑。

母版和示例 PPTX 默认请求中文黑体 **SimHei**、英文与数字 **Times New Roman**。示例 PDF 和预览来自缺少这两种字体的机器：`pdffonts` 查见 **Noto Sans CJK SC**、**Liberation Serif**，以及渲染器另选的 **Noto Serif、Nimbus Roman、Noto Sans**。仓库不附字体安装文件；PDF 只包含放映所需的开源字体子集。不同查看器可能换行或触发其他公式分支，放映前请在目标设备重查。编辑需能处理 PPTX 的工具，导出与验收另需可用的渲染器（示例用 LibreOffice 与 Poppler）。

[使用指南](docs/使用指南.md) · [设计原理](docs/设计原理.md) · [技能入口与内核清单](skills/yanjian-ppt/SKILL.md)
