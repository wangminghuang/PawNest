# PawNest · 宠悦生活

面向养宠用户的宠物生活类单页应用（SPA）：逛用品与服务、看宠物详情、做护理与饮食功课、提交洗护预约、收藏常看的内容。基于 Vue 3 组合式 API + TypeScript + Vite 构建，状态用 Pinia 管理，UI 以 Element Plus 组件配合自定义 CSS 主题实现。

项目起点是《Web前端框架技术》期末作业，题目为“制作宠物生活类页面”，要求用 Vue 框架完成至少两个路由页面并体现路由、状态管理、组件通信与自定义指令等能力。当前仓库为完整实现版本，5 个页面、2 个嵌套子页、8 条内置用品/服务数据。

## 功能

| 页面 | 路由 | 内容 |
| --- | --- | --- |
| 首页 | `/home` | 主题横幅、宠物类型入口、分类标签栏（食品 / 玩具 / 窝垫 / 配饰 / 服务）、精选卡片、常用服务、养宠指南入口 |
| 宠物详情 | `/pet/:id` | 动态路由按 id 取数据，展示图片、价格、标签、描述、收藏按钮，底部推荐同分类内容 |
| 服务预约 | `/appointment` | 预约表单（宠物昵称、类型、服务类型、日期、手机号、备注）+ 校验 + 预约记录列表（可删除、可清空） |
| 我的收藏 | `/favorite` | 跨页面同步的收藏列表，空状态引导回首页 |
| 养宠指南 | `/guide` | 父级布局 + 两个嵌套子页：`/guide/care` 护理指南、`/guide/food` 饮食建议 |

交互细节：

- 顶部导航按类别跳转并携带查询参数（`/home?category=food#products`），配合锚点滚动定位到商品区
- `#products`、`#guide` 等锚点在 `scrollBehavior` 中统一回到顶部，切换分类时视图即时过滤
- 收藏状态存于 Pinia，首页卡片、详情页、收藏页三处联动
- 路由守卫统一拼接 `页面标题 - 宠悦生活` 写入 `document.title`
- 自定义指令 `v-highlight` 通过切换 `highlight-effect` 类实现元素高亮，支持响应式更新

## 技术栈

| 项 | 版本 / 说明 |
| --- | --- |
| 框架 | Vue 3.5（`<script setup lang="ts">` + 组合式 API） |
| 语言 | TypeScript 6.0，`vue-tsc` 做类型检查 |
| 构建 | Vite 8 |
| 路由 | Vue Router 4（history 模式、动态路由、嵌套路由、路由守卫、懒加载） |
| 状态 | Pinia 3（setup store 写法，`ref` + `computed`） |
| UI | Element Plus 2.14 + `@element-plus/icons-vue`（全量注册图标） |
| 样式 | 原生 CSS + CSS 变量主题（`pet-theme.css`），组件内 `scoped` |
| 包管理 | pnpm |

## 目录结构

```text
PawNest/
├── src/
│   ├── main.ts                    # 挂载应用，注册 Pinia、Router、Element Plus、图标、自定义指令
│   ├── App.vue                    # 根组件，Header + RouterView + Footer
│   ├── router/index.ts            # 路由表、scrollBehavior、标题守卫
│   ├── stores/
│   │   ├── petStore.ts            # 8 条用品/服务数据、分类过滤、收藏增删（156 行）
│   │   └── appointmentStore.ts    # 预约记录增删清空、计数与最新一条（60 行）
│   ├── directives/highlight.ts    # v-highlight 自定义指令（20 行）
│   ├── components/
│   │   ├── AppHeader.vue          # 品牌、快捷入口、分类导航
│   │   ├── AppFooter.vue
│   │   ├── PetCard.vue            # 卡片：图片、标签、价格、收藏星标
│   │   ├── BaseSection.vue        # 带标题与副标题的区块容器
│   │   ├── FavoriteButton.vue
│   │   └── AppointmentForm.vue    # Element Plus 表单 + 必填校验 + 提交事件（200 行）
│   ├── views/
│   │   ├── HomeView.vue           # 首页（592 行）
│   │   ├── PetDetailView.vue      # 详情（240 行）
│   │   ├── AppointmentView.vue    # 预约（295 行）
│   │   ├── FavoriteView.vue       # 收藏（135 行）
│   │   ├── GuideView.vue          # 指南父页（206 行）
│   │   └── guide/
│   │       ├── CareGuideView.vue  # 护理指南（794 行）
│   │       └── FoodGuideView.vue  # 饮食建议（848 行）
│   └── assets/                    # base.css、pet-theme.css、shadcn-theme.css、图片
├── public/                        # favicon、icons.svg、images/*.svg
├── docs/
│   ├── pet-life-vue-project-plan.md   # 项目实现方案（含作业评分点对照）
│   └── 课程作业原始材料（docx）
├── AGENTS.md                      # 代码规范：技术栈、目录约定、组件与 TS 写法要求
├── index.html / vite.config.ts / tsconfig*.json
└── package.json / pnpm-lock.yaml
```

## 快速开始

前置：Node.js 20 及以上、pnpm 9 及以上。

```bash
pnpm install
pnpm dev        # http://localhost:5173
```

构建与预览：

```bash
pnpm build      # vue-tsc 类型检查 + vite build，产物在 dist/
pnpm preview    # 本地预览构建结果
```

项目为纯静态站点，`dist/` 可直接丢到任意静态托管，包括 GitHub Pages、Vercel、Netlify。

## 状态管理设计

`petStore` 用 setup store 写法组织：

- `items`：8 条内置数据，字段为 `id / name / category / type / price / tags / image / description`，`category` 取值 `food`、`toy`、`nest`、`accessory`、`service`
- `products`、`services`：按 `type` 切分的用品与服务列表；`hotItems`：带“热销”或“推荐”标签的条目
- `favoriteIds`：收藏 id 数组，`isFavorite(id)` 判断、`toggleFavorite(id)` 切换，`favoriteItems` 派生收藏对象列表，`favoriteCount` 派生数量
- `getItemById(id)`：供详情页按路由参数取数据；`getItemsByCategory(category)`：按分类过滤

`appointmentStore` 维护预约数组：

- `addAppointment(data)`：补自增 id 与 `createTime`
- `removeAppointment(id)`、`clearAppointments()`
- `appointmentCount`、`latestAppointment` 两个 computed

两个 store 都未做持久化，刷新页面后收藏与预约会清空（见已知问题）。

## 已知问题

- **状态不持久化**：`favoriteIds` 与预约记录只存在内存，刷新即丢。可以给 Pinia 加 `localStorage` 订阅，或引入 `pinia-plugin-persistedstate`。
- **数据为前端内置 mock**：没有后端接口，8 条数据写死在 `petStore.ts`；新增内容需要改代码。
- **部分图片依赖外链**：若干条目图片指向 Unsplash，网络受限或链接失效时会出现空图，建议本地化到 `public/images/`。
- **Element Plus 与图标全量引入**：`main.ts` 里 `app.use(ElementPlus)` 并注册全部图标，构建体积偏大，可改成按需引入。
- **`package.json` 的 name 为 `pzxweb_qdkjjs`**，与项目无关，建议改为 `pawnest`。
- **`docs/` 内混入课程作业 docx**，对外发布时建议移出或放进 `docs/archive/`。
- 没有单元测试、E2E 测试与 CI，也没有线上部署。

## 许可证

本项目基于 [MIT License](LICENSE) 开源，Copyright (c) 2026 Minghuang Wang。

你可以自由使用、修改、分发本项目代码，包括商业用途，但需保留版权声明与许可声明；软件按“原样”提供，不附带任何明示或暗示的担保。
