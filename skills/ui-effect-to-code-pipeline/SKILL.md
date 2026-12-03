---
name: ui-effect-to-code-pipeline
description: "把效果图生成、UI Schema JSON、资产板生成、透明 PNG 资产提取、页面代码还原串成一条完整流水线。适用于先产出 App 或小程序效果图，再补齐结构化 Schema、整理可复用资产，最终把目标页面还原成 HTML/CSS 或项目代码的场景。 / End-to-end pipeline from UI mockups to shippable code: mockup generation, UI Schema JSON, asset board, transparent PNG extraction, and page restoration into HTML/CSS or project code."
---

# 效果图到代码流水线

## 概述

这个 skill 用来把一套视觉方案稳定地跑通到代码，而不是只做单次页面临摹。

在这个流程里，以下四类产物必须始终对齐：

- 效果图
- `UI Schema JSON`
- 资产板
- 还原代码

只要上游效果图发生变化，就要同步修正下游产物，不要凭记忆继续沿用旧结构。

## 标准流程

除非用户明确要求只做其中一个阶段，否则按下面顺序执行：

1. 生成效果图
2. 生成与效果图匹配的 `UI Schema JSON`
3. 生成纯资产板
4. 从资产板中提取透明 PNG 资产
5. 还原目标页面代码

目标是“可复用的视觉到代码流程”，不是“只做一张图的临时页面”。

## 阶段 1：生成效果图

先生成完整页面集，而不是只生成单页，除非用户明确只要一张。

建议至少包含：

- 首页
- 点单页
- 购物车页
- 订单页
- 我的页
- 确认订单页

要求：

- 全部页面保持同一品牌风格
- 品牌主色、角色吉祥物、图标系统、卡片风格前后一致
- 页面内容真实可落地，不要做成线框图
- 优先输出“可作为后续代码依据”的完整页面图

效果图阶段的提示词模板见 [references/prompts.md](references/prompts.md)。

## 阶段 2：生成 UI Schema JSON

在效果图确认后，再编写 `UI Schema JSON`。

这份 Schema 必须按“工程生产级”标准编写，目标是服务后续 1:1 还原成 HTML、uni-app、Vue 或其他前端代码。
如果后续还会提取透明 PNG 资产，那么这份 Schema 不应只描述页面结构，还应为后续资产绑定预留稳定 ID 和引用关系。

它不能只是描述页面大概结构，而必须尽量做到：
- 可映射到代码结构
- 可绑定真实资产
- 可表达状态
- 可支持页面坐标与层级还原
- 可支持组件拆分与复用

Schema 需要覆盖：

- 项目基础信息
- 主题 token
- 共享组件
- 资产清单
- 页面列表
- 每个页面的主要布局块

如果透明 PNG 资产已经提取完成，必须同步补齐或更新 `UI Schema JSON`，让它直接引用提取产物，而不是只保留抽象占位描述。
推荐做法是：

- 资产提取阶段输出 `asset_manifest.json`
- `UI Schema JSON` 中的资产节点通过稳定 `assetId` 引用 manifest 中的 PNG 资产
- 页面布局、组件状态和资产引用三者保持一致，避免后续代码还原时再次猜图

默认要求：

- 只要执行了“组合图提取 PNG 资产”，就要同步检查当前工作区是否已有 `UI Schema JSON`
- 如果没有，就基于当前确认版效果图和最新 `asset_manifest.json` 新建一份 `UI Schema JSON`
- 如果已有旧版 `UI Schema JSON`，就更新它，使其中的 `assets`、`assetRefs`、状态命名和文件引用与最新提取结果保持一致
- 不要把“切完 PNG 以后再单独想办法补 Schema”当成可省略步骤，除非用户明确只要切图不要结构化输出

Schema 不是像素级设计稿替代物，但必须和已确认效果图描述同一套页面结构。

不要在 Schema 里发明效果图中不存在的模块。

如果用户已经有旧版 `UI Schema JSON`，优先更新它以对齐最新效果图，而不是随意重写一个全新版本。

## 阶段 3：生成资产板

在开始代码还原之前，先生成白底纯资产板。

资产板/组合图默认通过生图模型生成。
调用方式：在对话里发送一条新消息，开头精确写 `[生图]`，后面直接跟画面描述。
（`[生图]` 是本工作流使用的触发约定；如果你的宿主用其他方式调起生图，按宿主约定替换，提示词内容不变。）
生成资产板时，应把效果图中的原始资产整理为适合自动提取的白底组合图，而不是直接手写一段普通说明就结束。

资产板阶段的原则非常重要：

- 每个资产都必须从效果图中 1:1 提取
- 必须保持资产原始视觉样貌不变
- 允许改变的只有资产摆放位置
- 不允许重绘、补完、美化、统一风格、替换图标或重新设计

生成资产板时要明确区分“调用生图模型生成组合图”和“让模型重画资产”：

- 必须调用生图模型生成最终的资产板/组合图
- 但生图模型的目标是搬运、整理、重排原资产，不是重绘一套新资产
- 提示词里必须强调 1:1 提取、白底、规则网格、一格一资产、禁止说明文字

资产板里要保留：

- 吉祥物
- 头像
- 导航图标
- 操作图标
- 分类图标
- banner 内独立图形
- 商品缩略图
- 徽章、圆点、勾选、角标、印章、小装饰图形

资产板里不要保留：

- 页面标题文字
- 商品名称、价格、描述
- 地址、说明文字
- 按钮文案
- tab 文案
- 其他非图形文字内容

如果资产很多，宁可拆成多张资产板，也不要因为拥挤而漏资产。

资产板提示词见 [references/prompts.md](references/prompts.md)。

## 阶段 4：提取透明 PNG 资产

优先从资产板提取资产，而不是直接从复杂页面效果图里切图。

提取要求：

- 一个资产输出一个透明 PNG
- 同一资产多状态分开输出
- 保留清单文件
- 保留 `asset_manifest.json`
- 保留预览图
- 尽量做成人类可读命名

这里的清单文件不只是提取日志，而是后续代码还原要消费的资产索引。
至少应能说明：

- 每个 PNG 的稳定 `assetId`
- 文件名与相对路径
- 来源组合图
- 来源 bbox / trim bbox
- 行列位置或格子位置
- 语义命名、状态命名和可选用途说明

如果提取脚本支持，优先在每个资产目录中自动输出：

- `manifest.json`
- `asset_manifest.json`
- `preview.png`

其中：

- `manifest.json` 更偏提取过程记录
- `asset_manifest.json` 更偏工程消费，供 `UI Schema JSON` 通过 `assetId` 直接引用
- `preview.png` 用于人工复检

在这一阶段完成后，还应立即补一轮结构对齐：

- 用最新 `asset_manifest.json` 回填或生成 `UI Schema JSON`
- 确保 Schema 中的资产条目、页面中的 `assetRefs`、状态字段和实际 PNG 文件一致
- 如果某些 PNG 只是“提取到了”，但还没有被 Schema 绑定，也要在这一阶段补齐，而不是拖到还原代码时再猜

如果工作区里已经有现成的提取脚本，优先复用并调参，不要重复造轮子。

默认采用“识图定位 + 脚本批量提取”：

1. 先用识图模型辅助定位：
   - 基于已经整理好的白底、规则网格、一格一资产组合图，先判断每个资产的准确边界、格子归属和碎片归属
   - 识图模型的职责是定位和判别，不是直接产出最终资产
2. 再交给脚本批量提取：
   - 把识图模型返回的边界、格子编号、相对位置或修正框回填给提取脚本
   - 脚本优先根据整张组合图中的真实空白分隔带分行分列，而不是只靠中心点距离猜测网格
   - 在分格完成后，再结合连通域、留白和碎片归属关系完成裁切、导出和命名

推荐执行顺序：

1. 先用识图模型辅助定位每个资产的准确范围和归属
2. 再由脚本优先按真实空白分隔带切出行列结构
3. 然后按格子、连通域、留白和碎片归属规则合并同一资产
3. 最后统一导出透明 PNG、预览图和 manifest

要点：

- AI 识图用于前置定位，脚本用于稳定批量提取
- 最终交付的透明 PNG 仍然应由脚本稳定导出，保证批量一致性
- 规则脚本应优先依赖空白分隔带和格子结构，避免把上下状态图标误并成一个资产
- 最终目标不是“只有一堆 PNG”，而是形成“效果图 + PNG 资产 + asset manifest + UI Schema JSON”这一整套可还原输入
- 如果某类资产持续定位不稳，优先回头调整资产板排布、格子划分或提示词，而不是直接让模型输出最终切图

## 阶段 5：还原代码

默认先还原首页，除非用户指定别的页面。

还原代码时：

- 必须同时参考效果图和 `UI Schema JSON`，不要只看其中一方
- 优先按 `UI Schema JSON` 的页面结构、布局块、文本节点、组件关系和 `assetRefs` 搭建代码骨架
- 效果图用于校准视觉细节，`UI Schema JSON` 用于约束结构、层级、状态和资产绑定
- 如果效果图与 `UI Schema JSON` 不一致，先更新 `UI Schema JSON`，再继续还原，不要一边猜一边写
- 用代码还原布局、文字、颜色、圆角、阴影、卡片、按钮
- 用提取好的 PNG 资产承载复杂图标、吉祥物、商品图和复杂装饰
- 不要擅自“优化”设计稿
- 不要重新排版
- 不要把原图中层级关系改掉

如果只是静态预览，优先做：

- `index.html`
- `styles.css`
- 可选 `layers.manifest.json`

如果项目已有技术栈，就遵守现有工程结构和团队约定。

## 触发场景

当用户出现下面这类需求时，这个 skill 很适合触发：

- 先生成效果图，再出 schema，再还原代码
- 把这个流程从效果图跑通到代码
- 先做 UI Schema JSON
- 先做资产板
- 从效果图提取图标后再还原 HTML
- 把这套方法整理成一个完整工作流

## 参考文件

按需读取：

- [references/prompts.md](references/prompts.md)：各阶段提示词模板
- [references/schema-spec.md](references/schema-spec.md)：工程生产级 UI Schema 结构规范
- [references/deliverables.md](references/deliverables.md)：交付物与目录规范

## 交付标准

如果用户没有缩小范围，最终至少应留下：

- 效果图文件
- `UI Schema JSON`
- 资产板图片
- 提取后的透明 PNG 资产目录
- 与最新 PNG 资产对齐的 `asset_manifest.json`
- 至少一个页面的可预览代码

交付时明确说明：

- 使用了哪些效果图
- Schema 文件位置
- 资产目录位置
- 代码恢复时引用的是哪一份 `UI Schema JSON`
- 先还原了哪个页面
- 当前还原与效果图之间还剩哪些已知差异

## Scope (EN)

This skill governs the full chain from mockups to restored page code. It assumes a host with image generation and vision capabilities. Stage order is fixed unless the user narrows the scope explicitly; downstream artifacts must always be re-aligned with the latest upstream input.
