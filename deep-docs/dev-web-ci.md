# Web 端工具链：Next.js 与 Vite 的协作关系

## 分工关系

| 场景 | 命令 | 实际使用 |
|---|---|---|
| 生产开发 | `pnpm dev` | `next dev`（Next.js webpack/turbopack） |
| 生产构建 | `pnpm build` | `next build` |
| 单元测试 | `pnpm test` | `vp test` → vitest（Vite） |
| 组件开发 | `pnpm storybook` | `@storybook/nextjs-vite`（Vite） |
| 实验模式 | `pnpm dev:vinext` | `vinext dev`（Vite 驱动 Next.js） |

## vite.config.ts 的三种模式

`web/vite.config.ts` 根据运行环境自动切换插件集：

```ts
// mode === 'test'  → 单元测试模式（vitest）
plugins: [nextStaticImageTestPlugin, react(), mdx-stub]

// STORYBOOK=true   → Storybook 模式
plugins: [react()]

// 默认             → vinext 开发模式
plugins: [Inspect, codeInspector, tailwindcss, react(), vinext(), i18nHmr]
```

## vinext 是什么

`vinext` 是让 **Vite 作为 Next.js 底层构建引擎**的桥接层，替代 Next.js 默认的 webpack/turbopack：

```
当前（默认）:  next dev   →  webpack/turbopack  →  浏览器
实验模式:     vinext dev  →  Vite               →  浏览器
```

优势是 Vite 的极速 HMR，目前是实验性功能（`build:vinext` / `dev:vinext` 是备用命令）。

## Storybook 为何用 @storybook/nextjs-vite

Storybook 有两个适配器：
- `@storybook/nextjs` — webpack 驱动，启动慢
- `@storybook/nextjs-vite` — Vite 驱动，启动快

Dify 选了后者，Storybook 启动时走 `vite.config.ts`（isStorybook 分支），与 Next.js 正常运行完全独立。

## monorepo 工具链

根目录 `pnpm-workspace.yaml` 通过 pnpm override 将整个 monorepo 的 `vite` 替换为 `vite-plus`：

```yaml
overrides:
  vite: npm:@voidzero-dev/vite-plus-core@0.1.16
  vitest: npm:@voidzero-dev/vite-plus-test@0.1.16
```

所有子包 `import 'vite'` 实际拿到的都是 `vite-plus`（VoidZero 的 Vite 增强版）。

`pnpm-workspace.yaml` 的 `catalog:` 集中管理所有子包依赖版本，子包写 `"react": "catalog:"` 自动对齐版本。

## 总结

> **Next.js 负责应用本身**（路由、SSR、页面），**Vite 负责工具链**（单元测试用 vitest、Storybook 用 Vite 驱动、实验性 dev server 用 vinext）。两者通过 `vite.config.ts` 的模式判断共用同一份配置，运行时互不影响。
