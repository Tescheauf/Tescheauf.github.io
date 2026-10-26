# github_homepage

一个三组中英双语的极简个人主页：黑色背景 + 蓝色微光，纯原生 HTML/CSS，单文件。

## 怎么预览

**双击 `index.html`** 就会用系统默认浏览器打开，不需要装任何东西、不需要启动服务器、断网也能看。

如果双击后是用编辑器打开的，右键 `index.html` → **打开方式** → 选 Chrome / Edge / Firefox。

页面已经开着、想确认看到的是最新版：按 **F5**，必要时按 **Ctrl + F5** 强制刷新。

手机上预览：把整个文件夹拷到手机（或数据线传到手机），用浏览器打开 `index.html` 即可。想在电脑上先看窄屏效果，按 **F12** → 点设备模式图标 → 选 iPhone SE（375px）这类最窄机型。

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 页面本体，CSS 内嵌在 `<style>` 里，单文件、可离线打开 |
| `README.md` | 本说明 |

## 页面结构

三句话、三组，每组「中文在上、英文在下」：

```html
<main class="lines">
  <div class="pair">
    <p class="zh" lang="zh-CN">一个喜欢保持神秘的人。</p>
    <p class="en" lang="en">Someone who likes to stay mysterious.</p>
  </div>
  <!-- 共 3 组，结构相同 -->
</main>
```

- 根元素 `<html lang="zh-CN">`，每个中文段标 `lang="zh-CN"`，每个英文段标 `lang="en"`
- 中文主行字号 `clamp(1.02rem, 0.92rem + 0.95vw, 1.34rem)`，英文小一档 `clamp(0.82rem, 0.76rem + 0.42vw, 0.98rem)`
- 组内间距 `0.42em`，组间 `clamp(1.15rem, 3.6vw, 1.7rem)`，靠留白分组，不加分隔线

## 怎么改

- **改文案**：编辑每组里的 `.zh` 和 `.en` 两个 `<p>`，中英各自独立
- **加一组**：复制整块 `<div class="pair">…</div>` 到 `<main>` 末尾。注意 `.pair:nth-child` 只写了第 1~3 组的入场延迟，第 4 组会立刻出现；想保持同样节奏，在样式里补一条 `.pair:nth-child(4) { animation-delay: 660ms; }`
- **改配色**：改顶部 `:root` 里的 `--bg` / `--text` / `--hairline`
- **改字号**：中文在 `.zh` 的 `font-size`，英文在 `.pair .en` 的 `font-size`

## 说明

- 没有外部图片、字体、脚本或统计服务，全部离线运行
- 已适配手机与电脑：`viewport` 声明 + `clamp()` 流式字号，无固定宽度；`100svh` 避免手机地址栏伸缩时跳版
- 尊重系统「减少动态效果」设置：开启后入场动画自动关闭
- 英文行对比度约 8:1（近黑底上），低于中文主行但高于 WCAG AA 要求
