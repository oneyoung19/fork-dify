# Web 端依赖说明

所有版本统一由根目录 `pnpm-workspace.yaml` 的 `catalog:` 管理，包内写 `"catalog:"` 即引用统一版本。

---

## dependencies（运行时依赖）

### 框架核心

| 包 | 用途 |
|---|---|
| `next` | 应用框架，提供 SSR、文件路由、API Routes |
| `react` | UI 库核心 |
| `react-dom` | React DOM 渲染器 |
| `scheduler` | React 内部调度器（显式声明版本以避免冲突） |

### 状态管理

| 包 | 用途 |
|---|---|
| `zustand` | 轻量全局状态管理，用于跨组件共享状态 |
| `jotai` | 原子化状态管理，用于细粒度局部状态 |
| `immer` | 不可变数据更新，配合 zustand 使用 |
| `zundo` | zustand 的 undo/redo 插件，用于工作流撤销功能 |

### 数据请求

| 包 | 用途 |
|---|---|
| `@tanstack/react-query` | 服务端状态管理，处理请求缓存、刷新、失效 |
| `@orpc/client` | oRPC 客户端，类型安全的 RPC 调用层 |
| `@orpc/contract` | oRPC 契约定义 |
| `@orpc/openapi-client` | oRPC OpenAPI 兼容客户端 |
| `@orpc/tanstack-query` | oRPC 与 TanStack Query 的集成适配器 |
| `ky` | 基于 Fetch 的 HTTP 客户端，替代 axios |

### 路由 & URL

| 包 | 用途 |
|---|---|
| `nuqs` | URL 搜索参数状态管理，类型安全的 query string 绑定 |
| `negotiator` | HTTP 内容协商（Accept-Language 解析） |
| `@formatjs/intl-localematcher` | locale 匹配，用于 i18n 语言选择 |
| `tldts` | 解析域名的 TLD/子域结构，用于 Cookie domain 处理 |

### 国际化

| 包 | 用途 |
|---|---|
| `i18next` | i18n 核心库 |
| `react-i18next` | i18next 的 React 绑定 |
| `i18next-resources-to-backend` | 动态按需加载翻译资源 |

### UI 组件库

| 包 | 用途 |
|---|---|
| `@headlessui/react` | 无样式可访问性组件（Dialog、Menu、Combobox 等） |
| `@base-ui/react` | Base UI 组件库，用于覆盖层（Overlay）原语 |
| `@floating-ui/react` | 浮层定位引擎（Tooltip、Popover、Dropdown 的位置计算） |
| `@heroicons/react` | Heroicons 图标库（SVG React 组件） |
| `@remixicon/react` | Remix Icon 图标库 |
| `cmdk` | Command 命令面板组件 |
| `next-themes` | Next.js 主题切换（light/dark） |

### 样式工具

| 包 | 用途 |
|---|---|
| `tailwind-merge` | 合并 Tailwind class，解决样式冲突 |
| `clsx` | 条件 class 名拼接 |
| `class-variance-authority` | 组件变体管理（size/state/variant 的 class 组合） |

### 富文本 & 编辑器

| 包 | 用途 |
|---|---|
| `lexical` | Facebook 开源的富文本编辑器框架（Prompt 编辑器） |
| `@lexical/react` | Lexical React 绑定 |
| `@lexical/code` | Lexical 代码块支持 |
| `@lexical/link` | Lexical 链接支持 |
| `@lexical/list` | Lexical 列表支持 |
| `@lexical/selection` | Lexical 选区工具 |
| `@lexical/text` | Lexical 文本工具 |
| `@lexical/utils` | Lexical 通用工具函数 |
| `@monaco-editor/react` | VS Code Monaco 编辑器（代码节点编辑） |

### Markdown & 内容渲染

| 包 | 用途 |
|---|---|
| `streamdown` | 流式 Markdown 渲染，用于 LLM 输出的实时渲染 |
| `@streamdown/math` | streamdown 的数学公式扩展 |
| `shiki` | 代码高亮（基于 TextMate 语法） |
| `katex` | LaTeX 数学公式渲染 |
| `hast-util-to-jsx-runtime` | HAST 语法树转 JSX |
| `remark-breaks` | Markdown 换行处理 |
| `remark-directive` | Markdown 指令语法扩展 |
| `unist-util-visit` | 遍历 unist/HAST 语法树节点 |
| `mermaid` | 流程图/时序图渲染（工作流预览） |
| `dompurify` | HTML 净化，防止 XSS |
| `html-entities` | HTML 实体编码/解码 |

### 工作流可视化

| 包 | 用途 |
|---|---|
| `reactflow` | 工作流节点图编辑器（拖拽连线） |
| `elkjs` | 图布局算法引擎，用于自动排列工作流节点 |
| `@svgdotjs/svg.js` | SVG 操作库 |

### 图表

| 包 | 用途 |
|---|---|
| `echarts` | 数据可视化图表库（ECharts） |
| `echarts-for-react` | ECharts React 封装 |

### 表单

| 包 | 用途 |
|---|---|
| `@tanstack/react-form` | 表单状态管理 |
| `zod` | Schema 验证，用于表单和 API 数据校验 |
| `react-18-input-autosize` | 自适应宽度的 input |
| `react-textarea-autosize` | 自适应高度的 textarea |
| `react-multi-email` | 多 Email 输入组件 |

### 虚拟列表

| 包 | 用途 |
|---|---|
| `@tanstack/react-virtual` | 虚拟滚动，大列表性能优化 |

### 拖拽排序

| 包 | 用途 |
|---|---|
| `sortablejs` | 拖拽排序库 |
| `react-sortablejs` | SortableJS React 封装 |

### 文件处理

| 包 | 用途 |
|---|---|
| `sharp` | 服务端图片处理（Next.js 图片优化） |
| `react-easy-crop` | 图片裁剪组件 |
| `html-to-image` | DOM 节点转图片（工作流导出） |
| `react-papaparse` | CSV 文件解析 |
| `react-pdf-highlighter` | PDF 阅读与高亮 |
| `mime` | MIME 类型检测 |

### 音频

| 包 | 用途 |
|---|---|
| `js-audio-recorder` | 浏览器录音 |
| `lamejs` | MP3 编码（录音转 MP3） |

### 工具函数

| 包 | 用途 |
|---|---|
| `es-toolkit` | 现代化工具函数库（lodash 替代） |
| `ahooks` | React Hooks 工具集（useRequest、useDebounce 等） |
| `dayjs` | 日期处理 |
| `decimal.js` | 高精度十进制计算 |
| `uuid` | UUID 生成 |
| `js-cookie` | Cookie 读写 |
| `js-yaml` | YAML 解析（DSL 配置文件处理） |
| `jsonschema` | JSON Schema 验证 |
| `qs` | URL query string 序列化/反序列化 |
| `fast-deep-equal` | 深度相等比较（高性能） |
| `std-semver` | Semver 版本号解析 |
| `copy-to-clipboard` | 剪贴板写入 |
| `string-ts` | 类型安全的字符串工具 |
| `mitt` | 极简事件总线 |
| `cron-parser` | Cron 表达式解析 |
| `pinyin-pro` | 汉字转拼音（搜索/排序） |

### 键盘快捷键

| 包 | 用途 |
|---|---|
| `react-hotkeys-hook` | 键盘快捷键绑定 |

### Emoji

| 包 | 用途 |
|---|---|
| `emoji-mart` | Emoji 选择器组件 |
| `@emoji-mart/data` | Emoji 数据集 |

### 轮播

| 包 | 用途 |
|---|---|
| `embla-carousel-react` | 轮播/滑动组件 |
| `embla-carousel-autoplay` | 自动播放插件 |

### 二维码

| 包 | 用途 |
|---|---|
| `qrcode.react` | 二维码生成组件 |

### 乐谱

| 包 | 用途 |
|---|---|
| `abcjs` | ABC 格式乐谱渲染 |

### 监控

| 包 | 用途 |
|---|---|
| `@sentry/react` | Sentry 错误监控 |
| `@amplitude/analytics-browser` | Amplitude 用户行为分析 |
| `@amplitude/plugin-session-replay-browser` | Amplitude 会话录制 |

### 环境变量

| 包 | 用途 |
|---|---|
| `@t3-oss/env-nextjs` | 类型安全的环境变量验证（Next.js） |
| `client-only` | 标记只能在客户端使用的模块 |

---

## devDependencies（开发时依赖）

### 测试

| 包 | 用途 |
|---|---|
| `vitest` | 测试运行器（实为 vite-plus-test） |
| `@vitest/coverage-v8` | V8 覆盖率报告 |
| `@testing-library/react` | React 组件测试工具 |
| `@testing-library/dom` | DOM 查询工具 |
| `@testing-library/jest-dom` | DOM 断言扩展 |
| `@testing-library/user-event` | 模拟用户交互（比 fireEvent 更真实） |
| `happy-dom` | 轻量 DOM 环境（测试用，比 jsdom 快） |
| `vitest-canvas-mock` | Canvas API mock |
| `agentation` | 测试用 AI agent 工具（Claude Code 集成） |

### 构建工具

| 包 | 用途 |
|---|---|
| `vite` | 构建工具核心（实为 vite-plus-core） |
| `vite-plus` | VoidZero 的 Vite 增强版 |
| `vite-plugin-inspect` | Vite 插件调试工具，查看模块转换过程 |
| `@vitejs/plugin-react` | Vite React 支持（Fast Refresh） |
| `@vitejs/plugin-rsc` | React Server Components 支持（实验性） |
| `vinext` | Vite 驱动 Next.js 的实验性方案 |
| `tsx` | TypeScript 脚本直接执行（用于 scripts/ 下的工具脚本） |
| `typescript` | TypeScript 编译器 |
| `@typescript/native-preview` | TypeScript 原生编译器预览版（Go 实现，极速） |

### Storybook

| 包 | 用途 |
|---|---|
| `storybook` | Storybook 核心 |
| `@storybook/react` | React 适配器 |
| `@storybook/nextjs-vite` | Next.js + Vite 的 Storybook 框架 |
| `@storybook/addon-docs` | 自动生成组件文档 |
| `@storybook/addon-links` | Story 间跳转链接 |
| `@storybook/addon-onboarding` | 新手引导 |
| `@storybook/addon-themes` | 主题切换（light/dark 预览） |
| `@chromatic-com/storybook` | Chromatic 视觉回归测试集成 |
| `eslint-plugin-storybook` | Storybook ESLint 规则 |

### CSS & 样式

| 包 | 用途 |
|---|---|
| `tailwindcss` | Tailwind CSS v4 |
| `@tailwindcss/vite` | Tailwind Vite 插件 |
| `@tailwindcss/postcss` | Tailwind PostCSS 插件 |
| `@tailwindcss/typography` | Markdown 排版样式插件 |
| `postcss` | CSS 后处理器 |
| `autoprefixer` | 自动添加 CSS 前缀 |
| `@egoist/tailwindcss-icons` | Tailwind 图标插件（iconify 集成） |

### 图标

| 包 | 用途 |
|---|---|
| `@iconify-json/heroicons` | Heroicons 图标数据 |
| `@iconify-json/ri` | Remix Icons 图标数据 |
| `@dify/iconify-collections` | 项目内自定义图标集（workspace 包） |

### Lint & 格式化

| 包 | 用途 |
|---|---|
| `eslint` | Lint 核心 |
| `@antfu/eslint-config` | antfu 的 ESLint 配置预设 |
| `@typescript-eslint/eslint-plugin` | TypeScript ESLint 规则 |
| `@typescript-eslint/parser` | TypeScript AST 解析器 |
| `@next/eslint-plugin-next` | Next.js 专用 ESLint 规则 |
| `@eslint-react/eslint-plugin` | React ESLint 规则 |
| `@tanstack/eslint-plugin-query` | TanStack Query ESLint 规则 |
| `eslint-plugin-better-tailwindcss` | Tailwind class 排序与检查 |
| `eslint-plugin-sonarjs` | SonarJS 代码质量规则 |
| `eslint-plugin-hyoban` | 自定义规则集 |
| `eslint-plugin-no-barrel-files` | 禁止 barrel file（index.ts 重导出）的规则 |
| `eslint-plugin-react-refresh` | React Fast Refresh 兼容性检查 |
| `eslint-markdown` | Markdown 文件 ESLint 支持 |
| `eslint-plugin-markdown-preferences` | Markdown 代码块风格规则 |
| `@tsslint/cli` | TSSlint CLI，更快的 TypeScript 类型检查 |
| `@tsslint/compat-eslint` | TSSlint ESLint 兼容层 |
| `@tsslint/config` | TSSlint 配置工具 |
| `knip` | 死代码/未使用依赖检测 |

### 类型定义

| 包 | 用途 |
|---|---|
| `@types/react` | React 类型定义 |
| `@types/react-dom` | React DOM 类型定义 |
| `@types/node` | Node.js 类型定义 |
| `@types/js-cookie` | js-cookie 类型定义 |
| `@types/js-yaml` | js-yaml 类型定义 |
| `@types/negotiator` | negotiator 类型定义 |
| `@types/qs` | qs 类型定义 |
| `@types/sortablejs` | sortablejs 类型定义 |

### MDX

| 包 | 用途 |
|---|---|
| `@mdx-js/loader` | Webpack MDX 加载器 |
| `@mdx-js/react` | MDX React 运行时 |
| `@mdx-js/rollup` | Rollup/Vite MDX 插件 |
| `@next/mdx` | Next.js MDX 集成 |

### TanStack DevTools

| 包 | 用途 |
|---|---|
| `@tanstack/react-query-devtools` | TanStack Query 调试面板 |
| `@tanstack/react-devtools` | TanStack 通用调试工具 |
| `@tanstack/react-form-devtools` | TanStack Form 调试面板 |

### 代码调试工具

| 包 | 用途 |
|---|---|
| `code-inspector-plugin` | 点击页面元素直接跳转到编辑器源码 |

### 服务器工具

| 包 | 用途 |
|---|---|
| `hono` | 轻量 Web 框架，用于 dev-proxy 开发代理服务 |
| `@hono/node-server` | Hono 的 Node.js 运行时适配器 |

### 其他工具

| 包 | 用途 |
|---|---|
| `uglify-js` | JS 压缩（embed 脚本打包） |
| `react-server-dom-webpack` | React Server Components Webpack 运行时 |
| `@rgrove/parse-xml` | XML 解析（用于图标处理等） |
