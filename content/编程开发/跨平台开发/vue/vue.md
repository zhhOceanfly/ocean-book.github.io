# vue

> 归属：[框架](./框架.md)

## 速览 · 定位

| 项 | 说明 |
|----|------|
| 官网 | https://cn.vuejs.org/ |
| 类型 | 渐进式 JavaScript 框架，用于构建用户界面 |
| 核心 | 只关注视图层，易上手，便于与第三方库或既有项目整合 |
| 渲染 | 声明式模板语法，将数据渲染进 DOM |

## 速览 · 前置工具

| 工具 | 作用 |
|------|------|
| npm | Node.js 包管理器 |
| webpack | CommonJS 语法打包合并静态资源 |
| vue-cli | 生成 Vue 工程模板（含基础依赖，`npm install` 即可） |

## 说明 · 基础概念

- JavaScript 框架：https://cn.vuejs.org/
- 一套用于构建用户界面的渐进式 JavaScript 框架：https://cn.vuejs.org/v2/guide/
  - Vue 被设计为可以自底向上逐层应用。Vue 的核心库只关注视图层，不仅易于上手，还便于与第三方库或既有项目整合
  - 另一方面，当与现代化的工具链以及各种支持类库结合使用时，Vue 也完全能够为复杂的单页应用提供驱动
- 声明式渲染：Vue.js 的核心是一个允许采用简洁的模板语法来声明式地将数据渲染进 DOM 的系统

### 建立 Hello World

- 成功创建了第一个 Vue 应用！看起来这跟渲染一个字符串模板非常类似，但是 Vue 在背后做了大量工作
  - 现在数据和 DOM 已经被建立了关联，所有东西都是响应式的
  - 打开浏览器 JavaScript 控制台，修改 `app.message` 的值，你将看到上例相应地更新
  - 注意我们不再和 HTML 直接交互了。一个 Vue 应用会将其挂载到一个 DOM 元素上（对于这个例子是 `#app`）然后对其进行完全控制
  - 那个 HTML 是我们的入口，但其余都会发生在新创建的 Vue 实例内部
- 浏览器安装 Vue 插件：`Vue.config.devtools = true`，起服务 `python -m SimpleHTTPServer` 来调试 Vue DevTools

### Vue 指令

- 指令带有前缀 `v-`，表示 Vue 提供的特殊 attribute，在渲染的 DOM 上应用特殊的响应式行为
- **v-bind**：缩写 `:href`、`:key`
  - `v-bind:class`：class 与 style 绑定，`v-bind:class="{ active: isActive, 'text-danger': hasError }"`，`<div v-bind:class="[activeClass, errorClass]"></div>`
  - `v-bind:style`：绑定内联样式
- **v-if**：条件渲染；与 v-for 一起使用时，v-for 优先级更高
- **v-show**：元素始终渲染并保留在 DOM 中，仅切换 CSS `display`
- **v-on**：事件处理，缩写 `@click`、`@[event]`
  - 内联处理器中访问原始 DOM 事件：特殊变量 `$event`
  - 事件修饰符：`.stop` / `.prevent` / `.once` / `.passive` / `.self`，替代方法中调用 `event.preventDefault()` 或 `event.stopPropagation()`
    - `@click.stop` 阻止冒泡；`@click.prevent` 阻止默认行为
    - `<a href="http://www.baidu.com" @click.prevent="test4">百度一下</a>` — 阻止跳转，仅执行 test4
  - 按键修饰符：`<input v-on:keyup.enter="submit">`；支持 `.enter` / `.esc` / `.left` / `.up`，`<input v-on:keyup.13="submit">`
  - 系统修饰键：`<input v-on:keyup.alt.67="clear">` — Alt + C；修饰键与 keyup 一起用时，释放其它键时修饰键须仍按下
  - `.exact` 修饰符：精确的系统修饰符组合
  - 鼠标按钮修饰符
  - v-on 好处：便于定位方法，无需 JS 手动绑定；所有事件处理严格绑定在当前 ViewModel 上
- **v-once**：一次性插值，数据改变时不更新
- **v-for**：列表渲染，可绑定数组；在 v-for 块中可访问父作用域 property，也可在组件上使用
  - 建议尽可能提供 `key` attribute
  - 变更方法 `push`/`pop`/`shift`/`splice`/`sort`/`reverse` 会变更原始数组
  - 非变更方法 `filter`/`concat`/`slice` 返回新数组，可用新数组替换旧数组
- **v-html**：输出真正的 HTML；双大括号 `{{}}` 解释为普通文本
- `<button v-bind:disabled="isButtonDisabled">Button</button>` — Mustache 不能作用在 HTML attribute 上，须用 v-bind

### 模板语法

- Vue.js 使用基于 HTML 的模板语法，允许声明式地将 DOM 绑定至底层 Vue 实例的数据；所有模板都是合法 HTML
- 底层：Vue 将模板编译成虚拟 DOM 渲染函数；结合响应系统，智能计算最少重新渲染的组件
- 也可不用模板，直接写 render 函数，使用可选 JSX
- 模板中可绑定简单 property 键值；Vue.js 对数据绑定提供完整 JavaScript 表达式支持
  - 每个绑定只能包含单个表达式
  - 模板表达式在沙盒中，只能访问全局变量白名单（如 Math、Date）
  - 动态参数：`<a v-bind:[attributeName]="url"> ... </a>`
  - 修饰符以半角句号 `.` 指明特殊后缀
  - 缩写：`<a :href="url">...</a>` `<a @click="doSomething">...</a>`

### 数据双向绑定 v-model

- `v-model` 实现表单输入与应用状态之间的双向绑定，用于 `<input>`、`<textarea>`、`<select>`
  - 监听用户输入以更新数据，对极端场景特殊处理
  - 忽略表单元素 value、checked、selected 的初始值，总是以 Vue 实例数据为来源
- 也可在组件上使用 v-model

### 方法 methods

（见官方文档）

### 侦听器 watch

- Vue 提供通用方式观察并响应 Vue 实例上的数据变动：侦听属性

### 计算属性 computed

- **计算属性 vs 方法**：计算属性基于响应式依赖缓存，只在依赖改变时重新求值
- **计算属性 vs 侦听属性**：通常用计算属性优于命令式 watch；但有时也需要自定义侦听器

## 速览 · 生命周期

| 概念 | 说明 |
|------|------|
| 生命周期钩子 | 创建时经过初始化（数据监听、编译模板、挂载 DOM、更新 DOM 等），各阶段可插入自定义代码 |
| Vue 实例 | 组件本质是拥有预定义选项的 Vue 实例；`Vue.component` |
| 响应式 | 只有创建时已存在于 data 中的 property 才是响应式的；`Object.freeze()` 阻止追踪 |
| 实例 API | 暴露 `$` 前缀的 property 与方法 |

## 说明 · 组件

### 组件基础

- 开发 `<blog-post>` 时，部分功能需与父级沟通：
  - 父级通过 `v-on` 监听子组件事件：`v-on:enlarge-text="postFontSize += 0.1"`
  - 子组件 `$emit` 触发事件：`<button v-on:click="$emit('enlarge-text')">`
  - 父级通过 `$event` 访问值：`v-on:enlarge-text="postFontSize += $event"`
  - 第二个参数传值：`<button v-on:click="$emit('enlarge-text', 0.1)">`
- 自定义事件可创建支持 v-model 的自定义输入组件：
  - value attribute 绑定到 `value` prop
  - input 事件触发时抛出新值

```html
<input v-model="searchText">
<!-- 等价 -->
<input
  v-bind:value="searchText"
  v-on:input="searchText = $event.target.value"/>
<custom-input
  v-bind:value="searchText"
  v-on:input="searchText = $event">
</custom-input>
```

- 插槽分发内容：`<slot></slot>`
- 动态组件：`<component v-bind:is="currentTabComponent"></component>`；`is` 可用于常规 HTML 元素，attribute 作为 DOM attribute 绑定

### 深入了解组件 / 过渡 & 动画 / 可复用性 & 组合 / 工具 / 规模化

（见官方文档各章节）

### Element UI

（见官方文档）

## 速览 · 脚手架

| 工具 | 状态 | 说明 |
|------|------|------|
| Vue CLI | 维护模式 | 基于 Webpack 的官方工具链；建议新项目用 Vite |
| Vite | 推荐 | 轻量、极快的构建工具 |

## 说明 · 配置 Vue 脚手架

- CLI 脚手架安装配置许多项目通用依赖（vue、axios、webpack、路由、vuex、less 等）

**npm 安装 Vue CLI：**

```bash
npm install -g @vue/cli
cnpm install -g vue-cli
vue -v   # 或 vue -version
vue create init   # 依次选择 vue 版本和包管理 pnpm
```

报错 `Vue CLI 3 only command and you are using Vue CLI 2.9.6`：需卸载 vue-cli 并重新安装。

**@vue/cli-service：**

```bash
npm install -g @vue/cli-service
npm install
npm run dev
npm run build
```

**Vite：**

```bash
npm init vite@latest
npm create vite@latest
```

- `vue serve` 需全局依赖，不同机器一致性差，仅适合快速原型
- `vue build` 构建生产环境包用于部署

### vue.config.js

- eslint 语法检查：`lintOnSave`

### Vue.use()

- 全局注册插件；调用 `Vue.use(plugin)` 时，Vue 会调用插件的 `install` 方法（若存在），并将 Vue 构造函数作为参数

### Vue.prototype

- 向 Vue 原型添加方法或属性，所有 Vue 实例可访问
- 注意：`Vue.prototype` 方法内 `this` 不指向 Vue 实例，不能直接用 `this.$message`；在组件方法中通过 `this.$msg` 调用

## 速览 · 浏览器缓存（F12）

| 类型 | 过期 | 与服务器通信 | 同源共享 |
|------|------|--------------|----------|
| Local storage | 未设过期则一直存在 | 否 | 是 |
| Session storage | 关窗口清除 | 否 | 否（不同窗口不共享） |
| Cookies | 未设过期则一直存在 | 是 | 是 |

## 参考

- [npmjs.com](http://npmjs.com)
- webpack-bundle-analyzer
