[English](./README.md) | 简体中文

# 前端渲染 Demo

这是一个用于学习前端渲染技术的项目，基于 AntV G 渲染引擎。

## 特性

- 支持多种渲染环境：Canvas2D / SVG / WebGL / WebGPU
- 在线代码编辑和实时预览
- TypeScript 支持

## 快速开始

```bash
# 安装依赖
pnpm install

# 安装文档站点依赖
cd site && pnpm install --ignore-workspace

# 启动文档站点
pnpm start
```

访问 http://localhost:8000 查看示例。

## 项目结构

```
├── packages/          # 核心包
│   ├── g/            # 主包
│   ├── g-canvas/     # Canvas2D 渲染器
│   ├── g-svg/        # SVG 渲染器
│   ├── g-webgl/      # WebGL 渲染器
│   └── g-webgpu/     # WebGPU 渲染器
├── site/             # 文档站点
│   └── examples/     # 示例代码
└── demo/             # 独立 demo
```

## 示例

```ts
import { Circle, Canvas, CanvasEvent } from '@antv/g';
import { Renderer as CanvasRenderer } from '@antv/g-canvas';

const canvas = new Canvas({
  container: 'container',
  width: 500,
  height: 500,
  renderer: new CanvasRenderer(),
});

const circle = new Circle({
  style: {
    cx: 100,
    cy: 100,
    r: 50,
    fill: 'red',
    stroke: 'blue',
    lineWidth: 5,
  },
});

canvas.addEventListener(CanvasEvent.READY, () => {
  canvas.appendChild(circle);
});
```

## License

MIT
