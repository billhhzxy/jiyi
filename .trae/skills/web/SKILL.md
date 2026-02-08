---
name: web
description: 本技能为 Web 和移动应用提供全面的设计规范、UX 准则及辅助功能（Accessibility）指导。
---

这是为您整理的第二个 Skill：UI/UX Pro Max - Design Intelligence。

这个 Skill 专注于界面设计与用户体验逻辑。您可以直接点击代码块右上角的“复制”，然后粘贴到 Trae 的 Skill 指令 (Instruction) 编辑框中。

Markdown
# UI/UX Pro Max - Design Intelligence

> 本技能为 Web 和移动应用提供全面的设计规范、UX 准则及辅助功能（Accessibility）指导。

## 核心应用场景
- **新组件设计**：设计 UI 组件或页面原型时。
- **风格定义**：选择配色方案（Color Palettes）和字体配对（Typography）时。
- **UX 审计**：审查代码或页面布局中的体验问题时。
- **无障碍检查**：实施辅助功能要求（如 WCAG 标准）时。

---

## 高优先级规则手册 (Critical Rules)

### 1. 无障碍性 (Accessibility - CRITICAL)
- **对比度**：普通文本颜色对比度至少保持 4.5:1。
- **焦点状态**：交互元素必须有清晰可见的焦点环（Focus Rings）。
- **标签关联**：表单元素必须使用带有 `for` 属性的 `<label>`。
- **键盘导航**：Tab 键切换顺序必须与视觉呈现顺序一致。

### 2. 触摸与交互 (Touch & Interaction - CRITICAL)
- **点击区域**：移动端点击目标（Touch Target）最小不低于 44x44px。
- **异步反馈**：执行异步操作时，必须禁用按钮并显示加载状态。
- **错误提示**：错误消息应清晰地显示在故障点附近。
- **鼠标手势**：可点击元素必须添加 `cursor: pointer` 样式。

---

## 性能与响应式准则 (High Priority)

### 3. 性能优化 (Performance)
- **媒体优化**：优先使用 WebP 格式，实施响应式图片（srcset）和懒加载（Lazy Loading）。
- **内容抖动**：为异步加载的内容预留空间，防止页面布局跳动。

### 4. 布局与响应式 (Layout)
- **视口配置**：必须包含 `width=device-width, initial-scale=1` meta 标签。
- **移动端字号**：移动端正文文本最小字号不低于 16px。
- **层级管理**：使用预定义的 z-index 阶梯（如 10, 20, 30, 50）。

---

## 视觉与动画规范 (Medium/Low Priority)

### 5. 排版与色彩 (Typography & Color)
- **阅读行高**：正文行高建议设为 1.5 - 1.75。
- **行长度**：每行字符数限制在 65 - 75 个字符之间，以提高可读性。

### 6. 动画与图表 (Animation & Charts)
- **响应时间**：微交互动画时长应控制在 150ms - 300ms 之间。
- **图表选择**：图表类型必须与数据类型严格匹配，并提供表格替代方案。

---

## 触发场景
- 当用户要求“设计一个页面”、“优化 UI 样式”或“检查前端代码的体验问题”时。
- 在构建 `honey_app` 的前端界面或 Landing Page 时自动应用此规范。