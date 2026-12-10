---
name: ok-vue-iii
description: 在编写、修改、重构或审查 Vue 3 组件、组合式函数与页面时使用，遵循统一的编码、组件通信、路由与状态管理及性能优化约定，保持代码风格一致、职责清晰。
---

## 总则

- 使用 TypeScript 与 `<script setup lang="ts">`。
- 默认使用单文件组件（`.vue`），按 `<template>`、`<script setup lang="ts">`、`<style scoped>` 的顺序组织；仅在用户明确要求时使用 JSX/TSX。
- 组件目录和文件名使用 kebab-case；一个组件文件只包含一个主要组件，页面拆分的局部组件放入各自的具名组件文件。
- 框架或项目无特殊约定时，页面入口文件统一命名为 `page.vue`（需配合 `<KeepAlive>` 按名称缓存时，使用 `defineOptions({ name: "..." })` 显式声明唯一名称）；一个目录只放一个 `page.vue`，子页面或关联页面放入各自的子目录。
- 页面中的删除操作提供确认交互，用户确认后再执行删除。
- 推荐使用 `@` 作为指向 `src` 的路径别名，也可按需采用其他前缀；保持构建工具与 TypeScript 的路径映射一致。

## 组件通信、Props 与双向绑定

- 遵循单向数据流（Props 向下传递只读输入，Emits 向上派发事件）；使用 `interface` 定义 Props，并通过基于类型的 `defineProps<Props>()` 声明；需要默认值时使用 `withDefaults`，数组与对象默认值使用工厂函数返回（项目版本支持 Vue 3.5+ 时，可直接使用响应式 Props 解构赋默认值；将解构属性传给 `watch` 或组合式函数时使用 getter 如 `() => count` 保持响应性）。
- 使用基于类型的 `defineEmits` 声明事件；组件需要双向绑定时，使用 `defineModel()`。
- 父组件确需调用子组件命令式方法时，子组件通过 `defineExpose` 仅暴露必要的公开方法，父组件为模板引用标注明确类型（项目版本支持 Vue 3.5+ 时，优先使用 `useTemplateRef()`）。
- 基础包装组件需要将透传属性绑定到内部指定元素而非根节点时，声明 `defineOptions({ inheritAttrs: false })` 并显式绑定 `v-bind="$attrs"`。
- 跨层级共享局部子树依赖时，使用 `InjectionKey<T>` 定义类型化 Provide / Inject 契约，对消费方暴露 `readonly` 状态与显式更新方法，并封装 `useXxxContext()` 统一校验 Provider 已挂载。

示例：

```ts
// types.ts
export interface AuthCardProps {
  title?: string;
  tags?: readonly string[];
}

export interface AuthCardEmits {
  submit: [value: string];
}
```

```vue
<!-- auth-card.vue -->
<template>
  <section>
    <h2>{{ props.title }}</h2>
    <input v-model="keyword" />
    <button @click="handleSubmit">提交</button>
  </section>
</template>

<script setup lang="ts">
import type { AuthCardEmits, AuthCardProps } from "./types";

const props = withDefaults(defineProps<AuthCardProps>(), {
  title: "无标题",
  tags: () => [],
});

const emit = defineEmits<AuthCardEmits>();
const keyword = defineModel<string>({ default: "" });

const handleSubmit = () => {
  emit("submit", keyword.value);
};
</script>

<style scoped></style>
```

## 响应式状态与侦听器

- 优先使用 `ref` 定义响应式状态，并将组件内的 `ref` 声明集中在脚本中的同一区域编写；大型无需深层追踪的数据结构、第三方类实例或动态组件引用使用 `shallowRef` 或 `markRaw`。
- 能从当前 Props 或响应式状态计算的值，使用 `computed` 派生，并保持 getter 纯函数无副作用；返回对象的 `computed` 若引发下游频繁无效侦听，可通过 `computed((oldValue) => ...)` 对比字段并在值未变时复用 `oldValue`。
- 提交、删除等由用户操作触发的副作用放在对应事件处理函数中；需要在初始化及源变更时执行同一逻辑的侦听器，使用 `{ immediate: true }` 合并初始调用。
- 不同同步目标、不同依赖的 `watch` 分开编写；只需监听对象中的部分字段时，使用 getter（如 `() => query.roomId`）作为侦听源。
- `watch`、`watchEffect` 中产生的异步请求、定时器或订阅，通过 `onCleanup` 回调清理（项目版本支持 Vue 3.5+ 时，也可在同步阶段调用 `onWatcherCleanup`）。

## 组合式函数（Composables）

- 按独立的有状态职责或副作用生命周期抽离 `useXxx` 函数（不将整个页面的零散状态机械合并为单一 `useXxxPage`）；不依赖响应式状态或生命周期的纯逻辑保持为普通工具函数。
- 通用组合式函数的只读入参使用 `MaybeRefOrGetter<T>`，在响应式上下文中通过 `toValue()` 或 `toRef()` 规范化读取；需要双向写入的入参使用 `MaybeRef<T>`；回调函数等函数值参数直接声明函数类型，不使用 `MaybeRefOrGetter`。可选配置项较多时使用 Options 对象入参。
- 统一返回包含 `ref` 的普通对象以支持消费方解构并保持响应性；需要收拢状态修改入口时，返回 `readonly(state)` 与显式操作方法。

示例：

```ts
import { readonly, ref, toRef, watch } from "vue";
import type { MaybeRefOrGetter, Ref } from "vue";

export interface UseDocumentTitleReturn {
  lastAppliedTitle: Readonly<Ref<string>>;
}

export const useDocumentTitle = (
  title: MaybeRefOrGetter<string>,
): UseDocumentTitleReturn => {
  const appliedTitle = ref("");

  watch(
    toRef(title),
    (nextTitle) => {
      document.title = nextTitle;
      appliedTitle.value = nextTitle;
    },
    { immediate: true },
  );

  return {
    lastAppliedTitle: readonly(appliedTitle),
  };
};
```

## 模板、样式与渲染性能

- 模板保持声明式，列表过滤、排序及复杂类名映射移入 `computed`；`v-for` 绑定稳定的原始类型 `:key`，不与 `v-if` 写在同一元素上。
- 列表渲染子组件时保持传入 Props 稳定，将选中态等全局比对在父级预计算为布尔值传入（如 `:active="item.id === activeId"`），避免直接传入 `activeId` 导致所有子项同步重渲染。
- 高频切换显隐的元素使用 `v-show`，低频或惰性挂载的分支使用 `v-if`；重型非首屏组件使用 `defineAsyncComponent` 按需加载。
- `v-html` 仅用于可信或已消毒的 HTML 内容；`<style scoped>` 中优先使用类选择器。

## Vue JSX（TSX）

- 有状态或需要生命周期的 TSX 组件，使用 `defineComponent` 的 setup 写法；纯展示的轻量渲染片段使用箭头函数组件。
- 使用标准 HTML 属性名（如 `class`、`for`），输入监听使用 `onInput`，事件修饰符使用 `withModifiers`；在 `tsconfig.json` 中配置 `"jsxImportSource": "vue"`。
- Props 与 Emits 同样使用 `interface` 定义，公共组件拆分到 `types.ts` 并通过 `index.ts` 统一导出；具名插槽使用 `v-slots` 对象写法；样式使用 CSS Modules（如 `*.module.css`）或项目约定的样式方案。

## 路由与状态管理（Vue Router & Pinia）

- 路由导航守卫统一使用返回值控制导航（返回 `undefined` 放行、`false` 取消、路由路径或对象重定向），不使用已废弃的 `next` 回调；重定向前校验目标路由或 `to.meta` 公开标记，避免重定向死循环。
- 动态路由参数切换（如 `/users/1` 到 `/users/2`）会复用组件实例且不触发 `onMounted`；依赖路由参数的数据加载使用 `watch(() => route.params.id, ..., { immediate: true })` 或 `onBeforeRouteUpdate`。
- Pinia 使用 Setup Store（`defineStore("id", () => { ... })`）时，将所有状态 `ref`、派生 `computed` 和 Action 函数全部在 `return` 对象中导出，不在闭包内隐藏未返回的响应式状态。
- 从 Store 解构状态与 Getter 时使用 `storeToRefs(store)`；Action 方法直接从 `store` 实例解构。
- 在组件 `<script setup>`、组合式函数或函数执行体内调用 `useXxxStore()`，不在模块顶层导入阶段调用；路由守卫依赖 Store 时，确保应用入口先执行 `app.use(pinia)` 再挂载路由，或在守卫函数体内按需获取 Store。

## 错误处理

- 按 Props 契约和实际业务状态组织渲染，区分空数据与操作失败。
- 复用项目已有的错误处理机制；组件需要提供恢复操作或错误反馈时，再添加局部处理。

## 公共组件与模块导出

- 封装公共组件时，将组件实现与类型定义拆分到独立文件，并通过该组件目录的 `index.ts` 统一导出；不跨多个独立组件建立顶层聚合重导出 `index.ts`（如 `components/index.ts`），引入大型第三方图标或组件库时优先按需导入或启用自动按需引入插件。

```text
common-input/
├── index.ts
├── common-input.vue
└── types.ts
```

```ts
export { default as CommonInput } from "./common-input.vue";
export type { CommonInputProps } from "./types";
```
