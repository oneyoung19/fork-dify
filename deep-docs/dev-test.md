# Web 端测试架构与流程

## 技术栈

| 工具 | 版本 | 用途 |
|---|---|---|
| **Vitest** | 4.x（via vite-plus） | 测试运行器 |
| **React Testing Library** | 16.x | 组件渲染与交互断言 |
| **happy-dom** | 20.x | 测试用 DOM 环境（比 jsdom 快） |
| **@testing-library/jest-dom** | 6.x | DOM 断言扩展（`toBeInTheDocument` 等） |
| **vitest-canvas-mock** | - | Canvas API mock |

配置入口：`web/vite.config.ts` 中的 `test:` 字段（与构建配置共用同一文件）。

---

## 目录结构

```
web/
├── __tests__/                  # 跨组件集成测试（flow 级别）
│   ├── datasets/
│   ├── workflow/
│   ├── plugins/
│   └── ...
├── __mocks__/                  # 全局共享 mock
│   ├── zustand.ts              # Zustand 自动重置 mock
│   ├── provider-context.ts     # ProviderContext 工厂函数
│   └── @tanstack/
│       └── react-virtual.ts
├── test/                       # 测试工具函数
│   ├── i18n-mock.ts            # 自定义 i18n mock 工厂
│   └── nuqs-testing.ts         # URL 状态测试工具
├── vitest.setup.ts             # 全局测试初始化
└── app/components/
    └── base/action-button/
        └── __tests__/
            └── index.spec.tsx  # 与组件同级的单元测试
```

---

## 两种测试类型

### 1. 单元/组件测试

放在组件目录的 `__tests__/` 子目录下，文件名 `*.spec.tsx`：

```
app/components/base/action-button/index.tsx
app/components/base/action-button/__tests__/index.spec.tsx
```

测试单个组件的渲染、Props、状态、事件。

### 2. 集成/流程测试

放在 `web/__tests__/` 目录下，文件名 `*.test.tsx`，测试跨组件的完整用户流程：

```
__tests__/datasets/create-dataset-flow.test.tsx
__tests__/workflow-onboarding-integration.test.tsx
__tests__/plugins/plugin-install-flow.test.ts
```

---

## 全局初始化（vitest.setup.ts）

每个测试文件运行前自动执行，提供以下全局 mock：

| Mock 对象 | 说明 |
|---|---|
| `ResizeObserver` | 布局观察器 stub |
| `IntersectionObserver` | 交叉观察器 stub |
| `localStorage` | 每次 beforeEach 重置 |
| `react-i18next` | 返回 key 字符串，支持自定义覆盖 |
| `zustand` | 每次测试后自动重置所有 store |
| `@monaco-editor/react` | 替换为 `<textarea>`，暴露 editor 实例 |
| `@floating-ui/react FloatingPortal` | 渲染为普通 div，避免 portal 问题 |
| `use-clipboard` | copy/copied/reset 均为 vi.fn() |

`afterEach` 自动调用 RTL `cleanup()`，防止测试间 DOM 残留。

---

## 常用命令

```bash
# 运行所有测试
pnpm test

# 监听模式（改动自动重跑）
pnpm test:watch

# 生成覆盖率报告
pnpm test:coverage

# 运行指定文件
pnpm test path/to/file.spec.tsx

# 分析组件复杂度（决定测试策略）
pnpm analyze-component web/app/components/xxx/index.tsx
pnpm analyze-component web/app/components/xxx/index.tsx --json
```

---

## 测试编写规范

### 文件结构模板

```tsx
import { fireEvent, render, screen, waitFor } from '@testing-library/react'
import Component from './index'

// 只 mock 外部依赖，不 mock base 组件
vi.mock('@/service/api')
vi.mock('next/navigation', () => ({
  useRouter: () => ({ push: vi.fn() }),
  usePathname: () => '/test',
}))

describe('ComponentName', () => {
  beforeEach(() => {
    vi.clearAllMocks() // 必须在 beforeEach，不是 afterEach
  })

  describe('Rendering', () => {
    it('should render without crashing', () => {
      render(<Component title="Test" />)
      expect(screen.getByText('Test')).toBeInTheDocument()
    })
  })

  describe('User Interactions', () => {
    it('should handle click events', () => {
      const handleClick = vi.fn()
      render(<Component onClick={handleClick} />)
      fireEvent.click(screen.getByRole('button'))
      expect(handleClick).toHaveBeenCalledTimes(1)
    })
  })
})
```

### 元素查询优先级

从上到下优先使用：

1. `getByRole` — 最推荐，语义化
2. `getByLabelText` — 表单字段
3. `getByPlaceholderText` — 无 label 时
4. `getByText` — 非交互元素
5. `getByTestId` — 最后手段

### Mock 规范

```tsx
// ✅ 自定义 i18n 翻译
import { createReactI18nextMock } from '@/test/i18n-mock'
vi.mock('react-i18next', () => createReactI18nextMock({
  'button.save': 'Save',
}))

// ✅ 带条件渲染的 Portal mock（必须匹配真实组件行为）
let mockPortalOpen = false
vi.mock('@/app/components/base/portal-to-follow-elem', () => ({
  PortalToFollowElem: ({ children, open }) => {
    mockPortalOpen = open || false
    return <div>{children}</div>
  },
  PortalToFollowElemContent: ({ children }) => {
    if (!mockPortalOpen) return null  // 必须与真实行为一致
    return <div>{children}</div>
  },
}))

// ❌ 禁止 mock base 组件
// vi.mock('@/app/components/base/button') // 不允许
```

---

## 组件复杂度策略

根据 `pnpm analyze-component` 的结果决定测试策略：

| 复杂度 | 策略 |
|---|---|
| **> 50** | 先重构拆分，再写集成测试 + `test.each()` |
| **30–50** | 多个 `describe` 块，覆盖组合场景 |
| **< 30** | 常规单元测试 |
| **500+ 行** | 考虑拆分组件后再测 |

---

## 覆盖率目标

单个文件生成测试时：

- 函数覆盖率：**100%**
- 语句覆盖率：**100%**
- 分支覆盖率：**> 95%**

覆盖率报告由 `v8` provider 生成，本地输出 `text/json`，CI 输出 `json/json-summary`。

---

## 核心原则

1. **黑盒测试**：断言用户可见行为，不测实现细节
2. **不 mock base 组件**：`@/app/components/base/*` 一律用真实组件
3. **只 mock 外部依赖**：API、`next/navigation`、复杂 context provider
4. **集成测试优先**：同目录下的组件直接 import，不 mock 兄弟组件
5. **mock 与真实行为一致**：条件渲染、状态联动必须与真实组件匹配
