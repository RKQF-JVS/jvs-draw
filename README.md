# JVS-Draw 

这是一个基于 Vue 3 + TypeScript + Vite 构建的 **jvs-draw** 插件项目。
![输入图片说明](image.png)

## 项目特点

- **快速集成**：演示了如何在 Vue 3 项目中通过 Pinia 和 Element Plus 引入 `jvs-draw`。
- **功能示例**：包含一个完整的 `DrawExample.vue` 组件，展示了：
  - 画布数据的获取与设置 (`getCanvasData`, `setCanvasData`)。
  - 编辑模式与只读模式的动态切换。
  - 自定义图片上传逻辑的配置。
- **全屏适配**：优化了布局，确保白板区域能够完美填充浏览器视口。

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 启动开发服务器

```bash
npm run dev
```

项目默认运行在 `http://localhost:5173`。

## 核心配置说明

### 全局引入 (main.ts)

项目在 `main.ts` 中完成了以下关键配置：
- 注册 `Pinia` 状态管理（组件强依赖）。
- 引入 `Element Plus` 样式及组件。
- 引入 `remixicon` 图标库及 `jvs-picker-color-v3` 样式。
- 引入 `jvs-draw/jvs-draw.css` 核心样式。

### 静态资源 (index.html)

由于组件使用了 SVG 多色图标，需在 `index.html` 中引入对应的 `iconfont.js`。本项目已将相关资源放置在 `public/jvs-ui-public` 目录下。

## 许可证

本项目遵循 MIT 协议。
