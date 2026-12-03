# UI Effect → Code

把一张高保真效果图，稳定地跑成可交付的前端代码。

面向 Agent 的流水线技能：**效果图 → UI Schema → 资产板 → 透明 PNG 资产 → 页面还原**，每个阶段都有明确的输入、产出与验收标准。

[English](README.en.md) · [技能定义](skills/ui-effect-to-code-pipeline/SKILL.md) · [MIT](LICENSE)

![license](https://img.shields.io/badge/license-MIT-2ea44f)
![type](https://img.shields.io/badge/type-agent%20skill-1f6feb)
![docs](https://img.shields.io/badge/docs-%E4%B8%AD%20%2F%20EN-8957e5)

---

## 为什么做这个

让模型「照着这张图写个页面」，结果通常只能看一遍：结构焊死在样板代码里，图标靠脑补，换个分辨率就散架。真正难的不是最后那层 HTML，而是**效果图和代码之间缺一层结构化的中间产物**。

这个技能把整件事拆成五个可复现的阶段，每个阶段都有验收标准。它不追求"一次生成多漂亮"，而是追求**可反复跑、可交接、可回归**：上游改一张图，下游知道该改哪里。

## 流水线

```text
①  效果图            按页输出的高保真页面图，统一视觉系统
     │
②  UI Schema JSON    工程生产级结构：页面 / 布局块 / 文本节点 / 状态 / assetRefs
     │
③  资产板            白底 + 规则网格 + 一格一资产（1:1 搬运，禁止重绘）
     │
④  透明 PNG          识图定位 + 脚本批量切图，输出 asset_manifest.json（稳定 assetId）
     │
⑤  页面代码          HTML / uni-app / Vue：结构服从 Schema，视觉对齐效果图
```

## 五个阶段

| 阶段 | 输入 | 产出 | 关键约束 |
| --- | --- | --- | --- |
| ① 效果图 | 品牌与业务描述 | 按页输出的高保真效果图 | 统一视觉系统；要成品图，不要线框图或标注图 |
| ② UI Schema | 已确认的效果图 | `ui_schema.json` | 只描述图里真实存在的模块；可映射到组件、可绑定资产 |
| ③ 资产板 | 效果图 | 白底规则网格组合图 | 1:1 提取，只允许改摆放位置 |
| ④ 资产提取 | 资产板 | `*.png` + `asset_manifest.json` + 预览图 | 一个资产一个文件；多状态分开；脚本稳定导出 |
| ⑤ 代码还原 | 效果图 + Schema + 资产 | 可预览页面 | 结构以 Schema 为准，效果图只做视觉校准 |

贯穿全程的一条硬规则：**上游变了，下游必须同步改**。切完 PNG 就回填 Schema；效果图与 Schema 冲突时，先改 Schema 再写代码——不允许边猜边写。

## 技能

| 技能 | 位置 | 作用 |
| --- | --- | --- |
| `ui-effect-to-code-pipeline` | [`skills/ui-effect-to-code-pipeline/`](skills/ui-effect-to-code-pipeline/) | 五阶段主流程与交付标准 |

参考文件按需加载，不占常驻上下文：

- [`references/prompts.md`](skills/ui-effect-to-code-pipeline/references/prompts.md) — 各阶段提示词模板
- [`references/schema-spec.md`](skills/ui-effect-to-code-pipeline/references/schema-spec.md) — UI Schema 字段规范
- [`references/deliverables.md`](skills/ui-effect-to-code-pipeline/references/deliverables.md) — 交付物与目录规范

## 安装

技能目录名即技能名，整目录放进去即可，不要只拷贝 `SKILL.md`：

```bash
git clone https://github.com/one241/ui-effect-to-code.git
cp -R ui-effect-to-code/skills/ui-effect-to-code-pipeline ~/.codex/skills/
```

- **Codex**：`~/.codex/skills/`（以官方文档为准）
- **其他 Agent**：放进各自的技能目录，入口统一是 `SKILL.md`
- `references/` 与 `agents/` 属于流程的一部分，缺失会导致跑不完整

## 触发

显式引用技能名，或用自然语言直接描述任务：

- 先生成效果图，再出 Schema，再还原代码
- 把这套图跑通到代码
- 先做 UI Schema JSON / 先做资产板
- 从效果图提取图标后再还原 HTML

宿主支持时可直接用 `$ui-effect-to-code-pipeline` 调用，默认调用语见 [`agents/openai.yaml`](skills/ui-effect-to-code-pipeline/agents/openai.yaml)。

## 目录结构

```text
skills/ui-effect-to-code-pipeline/
├── SKILL.md                  主流程：五个阶段、验收标准、触发场景
├── agents/openai.yaml        宿主接入信息：显示名、简述、默认调用语
└── references/
    ├── prompts.md            阶段提示词模板
    ├── schema-spec.md        UI Schema 字段规范
    └── deliverables.md       交付物与目录规范
```

## 产出长什么样

以下为示意，命名可按项目调整：

```text
output/
├── screens/          home.png  menu.png  cart.png  orders.png  profile.png
├── ui_schema.json
├── asset-board.png
├── assets/
│   ├── *.png                    透明 PNG 资产
│   ├── asset_manifest.json      工程消费：assetId / 文件名 / 状态
│   ├── manifest.json            提取过程记录：bbox / 格子 / 排序
│   └── preview.png              人工复检
└── index.html  styles.css
```

## 设计取舍

1. **单一事实来源**：结构只认 `ui_schema.json`。效果图回答"像不像"，Schema 回答"对不对"。
2. **资产与结构分离**：该出图的出图，该用代码画的用代码画；两边靠 `assetId` 对齐。
3. **先定位后批量**：识图模型只负责定位与归属判断，最终 PNG 一律由脚本导出，保证批量一致。
4. **状态显式化**：默认 / 激活 / 选中 / 缺货 / 角标都进 Schema，不留给还原阶段临场发挥。
5. **不发明设计**：Schema 不出现效果图里没有的模块，还原阶段不做"顺手优化"。

## 已知限制

- 技能正文为中文；本仓库提供中英双语 README，英文版 `SKILL.md` 欢迎 PR。
- 提示词模板以餐饮点单类 App / 小程序 为示例，换品类需重写业务描述（流程本身与品类无关）。
- 资产提取依赖宿主具备识图与图片处理能力；只有纯文本能力的宿主建议停在阶段 ②。
- 效果图由生图模型产出，稳定性受模型影响；资产板应重新生成，不要沿用旧图。

## 贡献

欢迎 Issue / PR：新增品类模板、英文版 `SKILL.md`、提取脚本适配。提交前请确认不含客户名、真实接口域名、密钥与个人绝对路径。

## License

[MIT](LICENSE)
