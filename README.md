# choice-ui

> 2022 年手写的 Vue3 组件库练习：Vue3 + TypeScript + Vite + Sass，不依赖任何 UI 库。

从零实现了 4 个组件 + 一套文档 demo：

| 组件 | 要点 |
|---|---|
| **Button** | `theme` / `size` / `level` / `loading` / `disabled` props；动态 class 切换样式 |
| **Dialog** | `Teleport` 到 body；遮罩点击关闭；`title` / `content` 插槽；OK / Cancel |
| **Switch** | 受控 `checked` + `update:checked`（`v-model`） |
| **Tabs** | 标题点击切换、`<component :is>` 渲染内容、选中指示条 |

## 运行

```bash
yarn install
yarn dev
```

> 这是 2022 年的学习项目，依赖是当时的版本（Vue 3.0 RC / Vite 1 RC）。在新版 Node 环境下可能需要调整。
