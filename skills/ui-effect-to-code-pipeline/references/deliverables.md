# 交付物规范

除非用户明确缩小范围，否则这条流程至少应产出以下内容。

## 必须交付

1. 效果图文件
2. 一份 `UI Schema JSON`
3. 一张或多张资产板
4. 一个提取后的透明 PNG 资产目录
5. 一份 `asset_manifest.json` 或同等资产清单
6. 至少一个页面的可预览代码

补充要求：

- 只要执行了组合图切 PNG，这次交付里就应同步包含一份与最新切图结果对齐的 `ui_schema.json`
- 不允许出现“PNG 和 asset manifest 已更新，但 `ui_schema.json` 还停留在旧版本”的交付状态

## 推荐目录结构

```text
output/
  效果图/
    home.png
    menu.png
    cart.png
    orders.png
    profile.png
    confirm-order.png
  ui_schema.json
  asset_manifest.json
  asset-board.png
  extracted_icons_named/
    ...
```

## 资产目录建议

资产目录最好包含：

- 重命名后的 PNG 文件
- `asset_manifest.json` 或目录级清单
- `manifest.json`
- `rename-map.json`
- 可选预览图

其中：

- `asset_manifest.json` 负责描述 PNG 资产本身及来源信息
- `manifest.json` 负责保留提取阶段的原始 bbox、trim 结果和排序信息
- `ui_schema.json` 负责描述页面结构，并通过 `assetId` 或等价稳定引用绑定这些 PNG
- 两者必须能相互对齐，避免后续还原代码时重新猜测资产归属

推荐在切图完成后立即做一轮同步：

- 检查 `ui_schema.json` 是否存在
- 若不存在，则基于当前效果图和最新 `asset_manifest.json` 新建
- 若已存在，则回填最新 `assetId`、文件名、状态和页面中的 `assetRefs`

命名尽量人类可读，例如：

- `mascot-standing.png`
- `nav-home-filled.png`
- `dish-braised-meat.png`
- `badge-fire-filled.png`

## 首个还原页面建议

如果用户没有指定，默认先还原首页。

首页建议至少产出：

- `index.html` 或项目入口文件
- 样式文件
- 可选 `layers.manifest.json`

恢复代码时默认输入应包含：

- 当前确认版效果图
- `ui_schema.json`
- `asset_manifest.json`
- 已提取 PNG 目录

## 交付前检查

交付前确认：

- 还原页面与所选效果图是同一页
- 代码里引用的资产都真实存在
- `ui_schema.json` 中引用的资产都能在 `asset_manifest.json` 和 PNG 目录中找到
- Schema 已对齐当前确认版效果图
- 恢复代码时同时参考效果图和 `ui_schema.json`，其中前者负责视觉校准，后者负责结构与资产绑定
- 如果用户希望结果整洁，中间实验目录已经清理
