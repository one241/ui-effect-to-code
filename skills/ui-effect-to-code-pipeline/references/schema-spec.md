# 工程生产级 UI Schema 规范

这份规范用于约束 `UI Schema JSON` 的质量，目标是让 Schema 可以直接服务后续 1:1 页面还原，而不是停留在设计描述层。

## 核心原则

1. Schema 必须能映射到代码结构
2. Schema 必须能绑定真实资产
3. Schema 必须能表达页面状态
4. Schema 必须能表达布局坐标与层级
5. Schema 必须尽量减少“靠模型自行猜”的空间

## 顶层建议结构

```json
{
  "schemaVersion": "1.0.0",
  "project": {},
  "designBasis": {},
  "theme": {},
  "assets": [],
  "components": {},
  "pages": []
}
```

## project

建议至少包含：

- `name`
- `platform`
- `designWidth`
- `designHeight`
- `unit`
- `targetCodeTypes`
- `visualStyleSummary`

## designBasis

用于说明这份 Schema 依据哪套效果图产生。

建议至少包含：

- `sourceScreenFiles`
- `acceptedScreenCount`
- `primaryReferencePage`
- `coordinateSystem`
- `scalingStrategy`
- `notes`

## theme

不要只写松散颜色。
尽量做成工程可消费 token。

建议至少包含：

- `colors`
- `typography`
- `spacing`
- `radius`
- `shadows`
- `borders`
- `gradients`
- `zIndex`

## assets

每个资产都应有稳定 ID，便于页面布局引用。
如果项目同时产出了 `asset_manifest.json`，这里的资产条目应优先与 manifest 保持同一套 `assetId`、文件名和状态命名，而不是额外再造一套不一致的引用体系。

单个资产建议字段：

- `assetId`
- `assetType`
- `fileName`
- `sourcePage`
- `usageAreas`
- `states`
- `transparentRequired`
- `notes`

## components

这里存放“可复用组件模型”，不是页面实例。

单个组件建议字段：

- `componentId`
- `role`
- `semanticType`
- `reusable`
- `propsSchema`
- `styleTokensUsed`
- `childSlots`
- `stateVariants`
- `assetBindings`

## pages

页面是最终代码还原的主入口。

单个页面建议字段：

- `id`
- `name`
- `route`
- `activeTab`
- `pageSize`
- `background`
- `safeArea`
- `layout`

## layout 块

页面中的每个布局块建议至少包含：

- `blockId`
- `type`
- `role`
- `x`
- `y`
- `width`
- `height`
- `zIndex`
- `layoutMode`
- `background`
- `radius`
- `border`
- `shadow`
- `textNodes`
- `assetRefs`
- `children`
- `interaction`
- `state`

## textNodes

凡是后续要用代码保留成真实文字的内容，都应尽量进入 `textNodes`。

建议字段：

- `text`
- `textRole`
- `fontSize`
- `fontWeight`
- `lineHeight`
- `color`
- `textAlign`
- `maxLines`

## assetRefs

凡是页面中引用图片、图标、吉祥物、复杂图形的地方，都应显式引用资产。

建议字段：

- `assetId`
- `placement`
- `width`
- `height`
- `anchor`
- `state`

## state 表达

对于以下内容，不要省略状态：

- tab 默认态 / 激活态
- 按钮默认态 / 激活态 / 禁用态
- 自提 / 外卖
- 购物车空 / 非空
- 轮播点当前态 / 非当前态
- 有 badge / 无 badge

## 工程目标

一份合格的生产级 Schema，应该能支持：

1. 根据 `pages[].layout` 直接生成页面骨架
2. 根据 `textNodes` 生成真实文本节点
3. 根据 `assetRefs` 绑定真实 PNG 资产
4. 根据 `components` 抽取复用组件
5. 根据 `theme` 生成样式 token
6. 根据 `state` 处理交互态和选中态

如果一份 Schema 做不到这些，它就更像设计摘要，而不是工程生产输入。
