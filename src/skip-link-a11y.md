# `.skip-link` 跳转链接组件 — 无障碍使用文档

## 概述

`.skip-link` 是一种常见的无障碍组件，允许键盘用户和屏幕阅读器用户跳过页面顶部的重复导航内容，直接跳转到主要内容区域。这对于使用 Tab 键导航或辅助技术的用户尤为重要，避免了每次页面加载都要逐一经过导航菜单。

---

## 定位方式

`.skip-link` 采用**离屏定位**策略，确保链接在默认状态下对视觉用户不可见，同时保持对屏幕阅读器的可访问性：

```css
.skip-link {
  position: absolute;
  top: 0;
  left: -10000px;   /* 将链接移出视口左侧 */
  width: 1px;
  height: 1px;
  overflow: hidden;
  z-index: 9999;
}
```

**要点：**

- 使用 `position: absolute` + 负 `left` 值将元素移出可视区域。
- 保留 `width` 和 `height` 为 1px，确保屏幕阅读器仍能读取。
- 不建议使用 `display: none` 或 `visibility: hidden`，这会导致辅助技术完全忽略该元素。

---

## 聚焦可见性

当用户通过 Tab 键聚焦到 `.skip-link` 时，链接应**立即移入视口**并清晰可见：

```css
.skip-link:focus {
  position: absolute;
  top: 0;
  left: 0;          /* 回到视口可见区域 */
  width: auto;
  height: auto;
  padding: 8px 16px;
  background: #005fcc;
  color: #ffffff;
  font-size: 1rem;
  font-weight: bold;
  text-decoration: underline;
  outline: 3px solid #ffd700;  /* 高对比度焦点轮廓 */
  outline-offset: 2px;
  overflow: visible;
}
```

**要点：**

- `:focus` 状态将 `left` 重置为 `0`，使链接出现在页面左上角。
- 使用高对比度配色（深蓝背景 + 白字 + 黄色轮廓）以满足 WCAG 2.1 AA 级对比度要求（≥ 4.5:1）。
- `outline` 提供清晰的焦点指示器，帮助低视力用户识别当前焦点位置。

---

## `href` 目标指向

`.skip-link` 的 `href` 属性应指向页面主要内容容器的 `id`：

```html
<body>
  <a class="skip-link" href="#main-content">跳转到主要内容</a>
  <header>
    <nav><!-- 导航菜单 --></nav>
  </header>
  <main id="main-content" tabindex="-1">
    <!-- 页面主要内容 -->
  </main>
</body>
```

**要点：**

- `href="#main-content"` 与 `<main id="main-content">` 对应。
- 目标元素添加 `tabindex="-1"` 是**关键实践**：
  - 使非交互元素（如 `<main>`、`<div>`）可以接收程序化焦点。
  - `tabindex="-1"` 不会将元素加入 Tab 序列，仅允许 JavaScript 或锚点跳转时聚焦。
  - 若缺少 `tabindex="-1"`，部分浏览器（如旧版 Safari）在锚点跳转后不会将焦点移至目标元素。

---

## 已知局限：焦点返回管理

本文档所描述的 `.skip-link` 实现**未涵盖焦点返回机制**。

### 问题描述

当用户激活跳转链接后，浏览器会将焦点移动到 `#main-content` 目标元素。此时：

- 焦点停留在内容区域顶部。
- 用户若希望**返回页面顶部**（例如重新使用导航），需要手动多次 Shift+Tab 回退，或重新加载页面。
- 没有内置机制将焦点自动恢复到跳转前的位置。

### 为什么需要关注

对于以下场景，焦点返回是重要的用户体验：

1. 用户跳转到内容区后发现需要返回导航栏切换页面。
2. 单页应用（SPA）中路由变化后，用户期望焦点回到页面顶部。
3. 长页面中用户多次使用跳转链接后迷失焦点位置。

### 可能的补充方案（超出本文档范围）

- 通过 JavaScript 监听跳转事件，记录跳转前的焦点元素，并提供"返回"按钮或快捷键恢复焦点。
- 在目标区域提供"返回顶部"的辅助链接。

---

## 完整示例

参见同目录下的 `skip-link-demo.html` 获取可运行的完整示例。
