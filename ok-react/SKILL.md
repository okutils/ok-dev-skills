---
name: ok-react
description: 在编写、修改、重构或审查 React 组件与页面时使用，遵循统一的编码、组件组合、状态管理与性能优化约定，保持代码风格一致、职责清晰。
---

## 总则

- 使用 TypeScript。
- 使用箭头函数定义 React 函数组件；组件统一声明在模块顶层，不在组件函数内部嵌套定义子组件。
- 组件目录和文件名使用 kebab-case；一个组件文件只包含一个主要组件，页面拆分的局部组件放入各自的具名组件文件。
- 框架或项目无特殊约定时，页面入口文件统一命名为 `page.tsx`（组件名保持业务语义，如 `UserListPage`）；一个目录只放一个 `page.tsx`，子页面或关联页面放入各自的子目录。
- 页面中的删除操作提供确认交互，用户确认后再执行删除。
- 推荐使用 `@` 作为指向 `src` 的路径别名，也可按需采用其他前缀；保持构建工具与 TypeScript 的路径映射一致。

## 组件 Props 与 Ref

- 使用 `interface` 定义组件 Props，并为属性标注明确类型；使用 `FC<Props>` 绑定 Props 类型，在组件内部解构所需的 Props 属性。
- 需要透传 DOM 或实例 `ref` 时，React 18 使用 `forwardRef<Element, Props>` 并设置 `displayName`；项目版本支持 React 19+ 时，直接在 `Props` interface 中声明 `ref?: Ref<Element>` 并保持 `FC<Props>` 写法。

示例：

```tsx
// types.ts
import type { InputHTMLAttributes, ReactNode, Ref } from "react";

export interface AuthCardProps {
  title?: string;
  content: ReactNode;
}

// React 19+：直接将 ref 作为普通可选 Prop 声明
export interface CommonInputProps extends InputHTMLAttributes<HTMLInputElement> {
  label?: string;
  ref?: Ref<HTMLInputElement>;
}
```

```tsx
// auth-card.tsx
import type { FC } from "react";
import type { AuthCardProps } from "./types";

export const AuthCard: FC<AuthCardProps> = (props) => {
  const { title = "无标题", content } = props;
  return (
    <section>
      <h2>{title}</h2>
      {content}
    </section>
  );
};
```

## 组件组合与 Context

- 组件模式或行为差异较大时，拆分为语义明确的变体组件或复合组件（Compound Components），避免叠加多个布尔 Props 拼装复杂条件分支。
- 静态布局与子结构优先通过 `children`（或具名 `ReactNode` 属性）组合；父组件需要向子渲染逻辑回传内部状态或列表项数据时，再使用 Render Props（如 `renderItem`）。
- 复合组件或非直接父子嵌套的兄弟组件共享复杂状态时，将状态提升到专用 Provider 组件，Context 值按 `{ state, actions, meta }` 契约组织，使 UI 子组件与具体状态实现解耦。
- 为 Context 封装自定义消费 Hook（如 `useComposerContext`）统一完成空值校验；项目版本支持 React 19+ 时，优先使用 `<Context value={...}>` 渲染 Provider，并使用 `use(Context)` 读取上下文。

示例：

```tsx
import { createContext, useContext } from "react";
import type { RefObject } from "react";

export interface ComposerContextValue {
  state: { input: string; isSubmitting: boolean };
  actions: { updateInput: (value: string) => void; submit: () => void };
  meta?: { inputRef: RefObject<HTMLTextAreaElement | null> };
}

export const ComposerContext = createContext<ComposerContextValue | null>(null);

export const useComposerContext = (): ComposerContextValue => {
  // React 19+ 可优先使用 use(ComposerContext)（支持在条件分支中调用）
  const context = useContext(ComposerContext);
  if (!context) {
    throw new Error("useComposerContext 必须在 ComposerProvider 内使用");
  }
  return context;
};
```

## 状态、Hooks 与重渲染优化

- 能从当前 Props、State 计算的值，在渲染时派生；提交、删除等由用户操作触发的副作用，放在对应事件处理函数中。
- 开销较大的初始状态使用惰性初始化 `useState(() => createInitialState())`；基于前值更新状态或需要保持回调引用稳定时，使用函数式更新 `setState((prev) => ...)`。
- 仅在事件回调中读取的外部动态数据（如 URL 查询参数、`localStorage`）在回调触发时按需读取，不订阅为触发重渲染的状态；连续变化的数据源（如窗口尺寸、滚动偏移）优先订阅派生后的布尔或离散状态；不驱动视图更新的高频瞬态值存入 `useRef`。
- 不同同步目标、不同依赖的 Effect 分开编写；Effect 只需要对象中的部分字段时，提取所需字段作为依赖，并在 Effect 中构造所需配置。如连接只依赖 `roomId` 时，在 Effect 中构造 `{ roomId }`，依赖数组使用 `[roomId]`。
- 数组、对象、函数的默认值若用于 Hook 依赖或传给 `memo` 子组件，使用模块级稳定常量；默认集合按只读数据使用。如在模块级定义 `const EMPTY_ITEMS: readonly Item[] = []`，组件内使用 `const { items = EMPTY_ITEMS } = props`。
- 项目版本支持时，Effect 创建的订阅回调可用 `useEffectEvent` 读取不应触发重新订阅的最新值；真正决定订阅的值继续作为依赖。Effect Event 仅用于 Effect 逻辑，不作为普通事件回调向子组件传递。
- 非紧急的高开销状态更新使用 `startTransition` 或 `useDeferredValue` 保持交互响应；项目版本支持 React 19.2+ 时，频繁切换显隐且需保留内部状态与 DOM 的重型子树可使用 `<Activity>`。

## 渲染与错误处理

- 条件值可能为 `0` 或 `NaN` 时，使用显式布尔判断或三元运算符（如 `count > 0 ? <Badge count={count} /> : null`）。
- 不依赖 Props 和 State 的静态复杂 JSX 提升为模块级常量；重型非首屏组件使用 `lazy` 配合 `Suspense` 按需加载。
- 按 Props 契约和实际业务状态组织渲染，区分空数据与操作失败。
- 复用项目已有的错误处理机制；组件需要提供恢复操作或错误反馈时，再添加局部处理。

## 公共组件与模块导出

- 封装公共组件时，将组件实现与 Props 类型拆分到独立文件，并通过该组件目录的 `index.ts` 统一导出；不跨多个独立组件建立顶层聚合重导出 `index.ts`（如 `components/index.ts`），引入大型第三方图标或组件库时优先按需导入或启用构建工具的包导入优化。

```text
common-input/
├── index.ts
├── common-input.tsx
└── types.ts
```

```ts
export { CommonInput } from "./common-input";
export type { CommonInputProps } from "./types";
```
