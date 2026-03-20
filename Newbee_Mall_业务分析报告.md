# Newbee Mall Vue3 App 业务逻辑与核心模块分析报告

## 一、项目概述

Newbee Mall 是一个基于 Vue3 + Vite + Pinia + Vant 构建的移动端电商应用。项目采用组件化开发模式，实现了完整的电商购物流程。

**技术栈**：Vue 3.2 + Vite 4.0 + Pinia 2.0 + Vue Router 4.1 + Vant 4.0 + Axios 1.2

---

## 二、全局路由与页面结构

### 2.1 模块架构总览

| 模块 | 代码路径 | 核心职责 |
|------|----------|----------|
| 路由配置 | `/src/router/index.js` | 定义路由规则、页面层级、权限控制 |
| 路由守卫 | `/src/App.vue` | 页面转场动画控制 |
| 工具函数 | `/src/common/js/utils.js` | 本地存储操作、URL参数解析 |
| HTTP请求 | `/src/utils/axios.js` | 请求拦截、响应处理、错误统一处理 |

### 2.2 路由配置详细分析

**代码路径**：`/src/router/index.js`

#### 主要函数/配置说明

| 配置项 | 类型 | 职责说明 |
|--------|------|----------|
| `createWebHashHistory()` | 路由模式 | 使用 Hash 模式，适配移动端部署 |
| `routes` | 路由数组 | 定义所有页面路由 |
| `meta.index` | 元数据 | 页面层级索引（1-3级），用于转场动画判断 |

#### 关键代码逻辑分析

```javascript
// 输入：无（创建路由实例）
// 处理：配置路由历史模式和路由表
// 输出：Router实例
const router = createRouter({
  history: createWebHashHistory(),  // 使用Hash模式，URL带#
  routes: [
    {
      path: '/',
      redirect: '/home'  // 根路径重定向到首页
    },
    {
      path: '/home',
      name: 'home',
      component: Home,  // 首页组件直接导入
      meta: { index: 1 }  // 一级页面
    },
    // ... 其他路由采用懒加载方式导入
  ]
})

// 导出路由实例，供main.js使用
export default router
```

**与其他模块的衔接关系**：
- 被 `main.js` 导入并挂载到Vue实例
- 被 `App.vue` 的 `router.beforeEach` 路由守卫使用
- 被各业务组件的 `useRouter()` / `useRoute()` 调用

### 2.3 路由守卫与转场动画

**代码路径**：`/src/App.vue`

#### 主要函数说明

| 函数名 | 输入参数 | 处理逻辑 | 输出结果 |
|--------|----------|----------|----------|
| `router.beforeEach` | `to`: 目标路由<br>`from`: 当前路由 | 比较 `to.meta.index` 和 `from.meta.index` | 设置 `transitionName` 状态值 |

#### 关键代码逻辑分析

```javascript
// 输入：to（目标路由对象）、from（当前路由对象）
// 处理：
//   1. 比较两个路由的meta.index值
//   2. 根据层级关系决定动画方向
//   3. 更新响应式状态transitionName
// 输出：无直接输出，通过状态影响UI渲染
router.beforeEach((to, from) => {
  // 层级加深：左滑动画（进入下一级）
  if (to.meta.index > from.meta.index) {
    state.transitionName = 'slide-left'
  }
  // 层级变浅：右滑动画（返回上一级）
  else if (to.meta.index < from.meta.index) {
    state.transitionName = 'slide-right'
  }
  // 同级：无动画
  else {
    state.transitionName = ''
  }
})
```

**数据流图（Actions → State → UI）**：

```
┌─────────────────────────────────────────────────────────────────┐
│ 路由跳转触发（点击链接/编程式导航）                               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ router.beforeEach 守卫执行                                      │
│ 输入: to = { path: '/product/123', meta: {index: 3} }          │
│       from = { path: '/product-list', meta: {index: 2} }        │
│ 处理: 3 > 2 → transitionName = 'slide-left'                     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ State 更新                                                      │
│ state.transitionName = 'slide-left'                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ UI 渲染（Vue Transition组件）                                   │
│ <RouterView v-slot="{ Component, route }">                      │
│   <transition :name="state.transitionName">                     │
│     <component :is="Component" />  ← 应用slide-left动画        │
│   </transition>                                                 │
│ </RouterView>                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 2.4 页面结构总览

| 层级 | 页面组件 | 代码路径 | 核心功能 |
|------|----------|----------|----------|
| 1 | `Home.vue` | `/src/views/Home.vue` | 首页轮播、分类入口、商品推荐 |
| 1 | `Category.vue` | `/src/views/Category.vue` | 三级分类导航 |
| 1 | `Cart.vue` | `/src/views/Cart.vue` | 购物车列表、数量调整、结算 |
| 1 | `User.vue` | `/src/views/User.vue` | 会员中心、订单入口、设置 |
| 1 | `Login.vue` | `/src/views/Login.vue` | 用户登录/注册表单 |
| 2 | `ProductList.vue` | `/src/views/ProductList.vue` | 商品搜索、筛选、排序、列表展示 |
| 2 | `CreateOrder.vue` | `/src/views/CreateOrder.vue` | 收货地址选择、订单确认 |
| 2 | `Order.vue` | `/src/views/Order.vue` | 订单列表、订单状态管理 |
| 2 | `Address.vue` | `/src/views/Address.vue` | 收货地址列表管理 |
| 3 | `ProductDetail.vue` | `/src/views/ProductDetail.vue` | 商品详情展示、加入购物车 |
| 3 | `AddressEdit.vue` | `/src/views/AddressEdit.vue` | 地址新增/编辑表单 |
| 3 | `OrderDetail.vue` | `/src/views/OrderDetail.vue` | 订单详情查看 |

---

## 三、购物流程实现（加入购物车 - 下单 - 订单确认）

### 3.1 模块架构总览

| 子模块 | 代码路径 | 核心状态/数据 |
|--------|----------|---------------|
| 购物车Store | `/src/stores/cart.js` | `count` - 购物车商品数量 |
| 购物车页面 | `/src/views/Cart.vue` | `list` - 购物车商品列表<br>`result` - 选中的商品ID数组<br>`checkAll` - 全选状态 |
| 商品详情页 | `/src/views/ProductDetail.vue` | `detail` - 当前商品详情数据 |
| 订单创建页 | `/src/views/CreateOrder.vue` | `cartList` - 结算商品列表<br>`address` - 收货地址<br>`orderNo` - 生成的订单号 |
| 购物车API | `/src/service/cart.js` | 封装购物车相关HTTP请求 |
| 订单API | `/src/service/order.js` | 封装订单相关HTTP请求 |

### 3.2 购物车状态管理（Pinia Store）

**代码路径**：`/src/stores/cart.js`

#### 主要函数说明

| 函数名 | 输入 | 处理 | 输出 |
|--------|------|------|------|
| `useCartStore` | 无 | 定义响应式状态和方法 | Store实例 |
| `updateCart` | 无 | 调用`getCart()` API，统计商品数量 | 更新`count`的值 |

#### 关键代码逻辑分析

```javascript
// 输入：无（Store定义）
// 处理：
//   1. 使用ref定义响应式状态count
//   2. 定义异步方法updateCart用于更新状态
//   3. 返回状态和方法供组件使用
// 输出：包含count状态和updateCart方法的Store

export const useCartStore = defineStore('cart', () => {
  // 响应式状态：购物车商品数量
  const count = ref(0)
  
  // 输入：无
  // 处理：
  //   1. 调用getCart() API获取购物车列表数据
  //   2. 从返回结果中提取data数组
  //   3. 将数组长度赋值给count
  // 输出：无直接输出，通过响应式状态通知组件更新
  async function updateCart() {
    const { data = [] } = await getCart()
    // API返回示例：{ resultCode: 200, data: [{cartItemId: 1, ...}, {...}] }
    count.value = data.length
  }

  return { count, updateCart }
})
```

**与其他模块的衔接关系**：
- 依赖 `/src/service/cart.js` 的 `getCart` 函数
- 被导航栏组件 `NavBar.vue` 调用以显示购物车badge
- 被商品详情页 `ProductDetail.vue` 调用以更新购物车数量

### 3.3 加入购物车逻辑

**代码路径**：`/src/views/ProductDetail.vue`

#### 主要函数说明

| 函数名 | 输入参数 | 处理逻辑 | 输出结果 |
|--------|----------|----------|----------|
| `handleAddCart` | 无 | 1. 调用`addCart()` API<br>2. 提示添加结果<br>3. 更新购物车状态 | 无 |
| `goToCart` | 无 | 1. 调用`addCart()` API<br>2. 更新购物车状态<br>3. 跳转到购物车 | 页面跳转 |

#### 关键代码逻辑分析

```javascript
// 输入：无（通过state.detail获取当前商品ID）
// 处理：
//   1. 构建请求参数：goodsCount=1, goodsId=当前商品ID
//   2. 调用addCart API发送POST请求
//   3. 根据返回的resultCode判断是否成功
//   4. 成功则显示提示并调用cart.updateCart()更新badge
// 输出：用户提示Toast、购物车数量状态更新
const handleAddCart = async () => {
  // 请求示例：POST /shop-cart
  // Body: { goodsCount: 1, goodsId: 1001 }
  const { resultCode } = await addCart({ 
    goodsCount: 1, 
    goodsId: state.detail.goodsId 
  })
  // 响应示例：{ resultCode: 200, message: "添加成功" }
  if (resultCode == 200 ) showSuccessToast('添加成功')
  // 通知Store更新购物车数量
  cart.updateCart()
}

// 立即购买：添加后直接跳转购物车
const goToCart = async () => {
  await addCart({ goodsCount: 1, goodsId: state.detail.goodsId })
  cart.updateCart()
  // 路由跳转到购物车页面
  router.push({ path: '/cart' })
}
```

**数据流图（加入购物车场景）**：

```
┌─────────────────────────────────────────────────────────────────┐
│ 用户点击"加入购物车"按钮                                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ handleAddCart() 执行                                           │
│ 状态: state.detail.goodsId = 1001                              │
│ 请求: POST /shop-cart {goodsCount:1, goodsId:1001}              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ API响应处理                                                    │
│ 响应: { resultCode: 200, message: "SUCCESS" }                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 状态更新: cart.updateCart()                                     │
│ 请求: GET /shop-cart                                           │
│ 响应: { data: [ {cartItemId: 1}, {cartItemId: 2}, ... ] }      │
│ count.value = data.length = 3 (购物车有3件商品)                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ UI更新: NavBar.vue 购物车图标显示badge=3                        │
│ <van-icon name="shopping-cart-o" :badge="cart.count" />         │
└─────────────────────────────────────────────────────────────────┘
```

### 3.4 购物车页面操作

**代码路径**：`/src/views/Cart.vue`

#### 主要函数说明

| 函数名 | 输入 | 处理 | 输出 |
|--------|------|------|------|
| `init` | 无 | 调用`getCart()`获取列表，初始化全选状态 | 更新`list`和`result`状态 |
| `onChange` | `value` - 新数量<br>`detail` - 商品ID | 1. 数量校验（1-5）<br>2. 调用`modifyCart()`更新<br>3. 本地更新列表数据 | 修改购物车商品数量 |
| `onSubmit` | 无 | 1. 检查是否选中商品<br>2. 序列化选中ID跳转到订单页 | 页面跳转 |
| `deleteGood` | `id` - 购物车项ID | 1. 调用`deleteCartItem()`删除<br>2. 更新购物车数量<br>3. 刷新列表 | 删除购物车商品 |
| `groupChange` | `result` - 选中ID数组 | 1. 判断是否全选<br>2. 更新选中状态 | 同步`checkAll`和`result` |
| `allCheck` | 无 | 切换全选/全不选 | 更新`result`状态 |

#### 关键代码逻辑分析（修改商品数量）

```javascript
// 输入：
//   value: 新的商品数量（用户通过stepper组件调整）
//   detail: {name: cartItemId} - Vant Stepper返回的名称属性（即购物车项ID）
// 处理：
//   1. 边界校验：数量不能>5或<1
//   2. 防重复提交校验：如果数量未变化则不请求
//   3. 调用modifyCart API发送PUT请求更新
//   4. 本地更新state.list中对应商品的数量以避免闪烁
// 输出：本地状态更新、用户提示
const onChange = async (value, detail) => {
  // 数量上限校验：最多5件
  if (value > 5) { showFailToast('超出单个商品的最大购买数量'); return }
  // 数量下限校验：最少1件
  if (value < 1) { showFailToast('商品不得小于0'); return }
  
  // 防重复操作：对比本地状态与要修改的值，如相同则跳过
  if (state.list.find(item => item.cartItemId == detail.name)?.goodsCount == value) return
  
  showLoadingToast({ message: '修改中...', forbidClick: true });
  const params = { cartItemId: detail.name, goodsCount: value }
  // 请求示例：PUT /shop-cart {cartItemId: 123, goodsCount: 3}
  await modifyCart(params)
  
  // 本地更新数据，避免重新请求导致的闪烁
  // 这里不重新调用init()，而是直接修改已缓存的list状态
  state.list.forEach(item => {
    if (item.cartItemId == detail.name) {
      item.goodsCount = value
    }
  })
  closeToast()
}
```

**与其他模块的衔接关系**：
- 依赖 `/src/service/cart.js` 的 `getCart`、`modifyCart`、`deleteCartItem` 函数
- 依赖 `/src/stores/cart.js` 的 `updateCart` 方法同步购物车数量
- 点击结算跳转到 `/create-order` 路由，通过query传递选中的商品ID

### 3.5 订单创建与支付

**代码路径**：`/src/views/CreateOrder.vue`

#### 主要函数说明

| 函数名 | 输入 | 处理 | 输出 |
|--------|------|------|------|
| `init` | 无（从route.query获取参数） | 1. 解析cartItemIds参数<br>2. 调用`getByCartItemIds()`获取商品<br>3. 调用`getDefaultAddress()`获取地址 | 初始化`cartList`和`address` |
| `handleCreateOrder` | 无 | 1. 构建订单参数<br>2. 调用`createOrder()`创建<br>3. 显示支付弹窗 | 设置`orderNo`和`showPay` |
| `handlePayOrder` | `type` - 支付类型 | 1. 调用`payOrder()`支付<br>2. 提示支付成功<br>3. 跳转到订单列表 | 页面跳转 |

#### 关键代码逻辑分析（创建订单）

```javascript
// 输入：无（从路由query获取addressId和cartItemIds）
// 处理：
//   1. 解析购物车商品ID：优先从路由query获取，其次从localStorage获取
//   2. 调用getByCartItemIds获取待结算的商品详情
//   3. 获取收货地址：指定addressId则获取详情，否则获取默认地址
//   4. 无地址时跳转到地址管理页面
//   5. 初始化本地状态cartList和address
// 输出：商品列表状态、收货地址状态初始化
const init = async () => {
  showLoadingToast({ message: '加载中...', forbidClick: true });
  const { addressId, cartItemIds } = route.query
  
  // 支持两种来源：路由参数或本地存储（刷新页面时使用）
  const _cartItemIds = cartItemIds ? JSON.parse(cartItemIds) : JSON.parse(getLocal('cartItemIds'))
  setLocal('cartItemIds', JSON.stringify(_cartItemIds))  // 持久化存储
  
  // 根据购物车项ID获取商品详情
  // 请求示例：GET /shop-cart/settle?cartItemIds=1,2,3
  const { data: list } = await getByCartItemIds({ cartItemIds: _cartItemIds.join(',') })
  
  // 获取收货地址（优先使用指定的地址，否则用默认地址）
  const { data: address } = addressId ? await getAddressDetail(addressId) : await getDefaultAddress()
  if (!address) { router.push({ path: '/address' }); return }  // 无地址则跳转
  
  state.cartList = list
  state.address = address
  closeToast()
}

// 输入：无（使用本地状态）
// 处理：
//   1. 构建参数：地址ID + 购物车项ID数组
//   2. 调用createOrder API发送POST请求
//   3. 清理本地存储的cartItemIds
//   4. 保存返回的订单号，显示支付弹窗
// 输出：订单号orderNo、支付弹窗状态showPay=true
const handleCreateOrder = async () => {
  const params = {
    addressId: state.address.addressId,
    cartItemIds: state.cartList.map(item => item.cartItemId)
  }
  // 请求示例：POST /saveOrder
  // Body: { addressId: 100, cartItemIds: [1,2,3] }
  const { data } = await createOrder(params)  // data为订单号
  setLocal('cartItemIds', '')  // 清理临时数据
  state.orderNo = data         // 保存订单号用于后续支付
  state.showPay = true         // 显示支付选择弹窗
}
```

**数据流图（下单流程完整）**：

```
┌─────────────────────────────────────────────────────────────────┐
│ 用户在购物车选择商品，点击"结算"                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 路由跳转: /create-order?cartItemIds=[1,2,3]                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ CreateOrder.vue init() 执行                                     │
│ 1. 解析 cartItemIds = [1,2,3]                                   │
│ 2. GET /shop-cart/settle?cartItemIds=1,2,3                      │
│    → 获取商品详情列表                                           │
│ 3. GET /address/default → 获取默认收货地址                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ State 初始化                                                    │
│ state.cartList = [商品1, 商品2, 商品3]                           │
│ state.address = { userName: "张三", phone: "138****1234", ... } │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 用户确认信息，点击"生成订单"                                     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ handleCreateOrder() 执行                                        │
│ POST /saveOrder {addressId: 100, cartItemIds: [1,2,3]}          │
│ 响应: { resultCode: 200, data: "ORD2024000123" }                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 支付弹窗显示（支付宝/微信）                                      │
│ state.orderNo = "ORD2024000123"                                 │
│ state.showPay = true                                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 用户选择支付方式                                                │
│ handlePayOrder(type=1) → 支付宝支付                              │
│ GET /paySuccess?orderNo=ORD2024000123&payType=1                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 支付成功，跳转订单列表页                                        │
│ router.push({ path: '/order' })                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 四、产品分类展示、筛选与搜索逻辑

### 4.1 模块架构总览

| 子模块 | 代码路径 | 核心状态/数据 |
|--------|----------|---------------|
| 分类页 | `/src/views/Category.vue` | `categoryData` - 分类树数据<br>`currentIndex` - 当前选中的一级分类ID |
| 商品列表页 | `/src/views/ProductList.vue` | `keyword` - 搜索关键词<br>`productList` - 商品列表<br>`orderBy` - 排序方式<br>`page` - 当前页码 |
| 分类API | `/src/service/good.js` | `getCategory()` - 获取分类数据<br>`search()` - 搜索商品 |

### 4.2 分类展示逻辑

**代码路径**：`/src/views/Category.vue`

#### 主要函数说明

| 函数名 | 输入 | 处理 | 输出 |
|--------|------|------|------|
| `onMounted` | 无 | 1. 设置搜索区域高度<br>2. 调用`getCategory()`获取分类数据 | 更新`categoryData` |
| `selectMenu` | `index` - 一级分类ID | 设置当前选中的一级分类 | 更新`currentIndex` |
| `selectProduct` | `item` - 三级分类对象 | 提取categoryId跳转到商品列表 | 路由跳转 |

#### 关键代码逻辑分析

```javascript
// 组件挂载时初始化
onMounted(async () => {
  // 动态计算搜索区域高度（屏幕高度 - 搜索栏高度）
  let $screenHeight = document.documentElement.clientHeight
  searchWrap.value.style.height = $screenHeight - 100 + 'px'
  
  showLoadingToast('加载中...')
  // 请求分类数据
  const { data } = await getCategory()
  // data结构示例：[{categoryId:1, categoryName:'一级分类1', secondLevelCategoryVOS:[...]}]
  closeToast()
  state.categoryData = data
})

// 左侧一级分类菜单点击事件
// 输入：index - 一级分类ID
// 处理：更新响应式状态currentIndex
// 输出：触发右侧内容区的响应式更新（v-if匹配显示）
const selectMenu = (index) => {
  state.currentIndex = index  // 切换右侧显示的分类内容
}

// 三级分类项点击事件
// 输入：item - 三级分类对象 {categoryId, categoryName}
// 处理：提取分类ID作为路由参数
// 输出：路由跳转到商品列表页
const selectProduct = (item) => {
  router.push({ path: '/product-list', query: { categoryId: item.categoryId } })
}
```

**分类数据结构说明**：

```javascript
// API返回的分类数据结构（三级树状）
categoryData = [
  {
    categoryId: 1,
    categoryName: "图书音像",
    secondLevelCategoryVOS: [  // 二级分类
      {
        categoryId: 10,
        categoryName: "电子书",
        thirdLevelCategoryVOS: [  // 三级分类
          { categoryId: 101, categoryName: " Kindle电子书" },
          { categoryId: 102, categoryName: "网络电子书" }
        ]
      }
    ]
  }
]
```

### 4.3 商品搜索与筛选

**代码路径**：`/src/views/ProductList.vue`

#### 主要函数说明

| 函数名 | 输入 | 处理 | 输出 |
|--------|------|------|------|
| `init` | 无 | 1. 获取categoryId/keyword<br>2. 调用`search()` API<br>3. 追加结果到列表 | 更新`productList`、`totalPage`、`finished` |
| `changeTab` | `name` - tab名称 | 1. 更新`orderBy`排序字段<br>2. 刷新列表 | 重新加载第一页 |
| `getSearch` | 无 | 手动触发搜索刷新 | 列表刷新 |
| `onRefresh` | 无 | 下拉刷新：重置分页，重第一页加载 | 列表刷新 |
| `onLoad` | 无 | 上拉加载：page+1调用init | 加载下一页 |

#### 关键代码逻辑分析

```javascript
// 搜索/筛选请求核心逻辑
// 输入：无（从route.query和本地状态获取参数）
// 处理：
//   1. 获取路由参数中的分类ID（categoryId）
//   2. 如无分类ID且无关键词，设置为空状态
//   3. 调用search API进行分页搜索
//   4. 结果追加到productList数组（分页累加）
//   5. 更新总页数和加载完成状态
// 输出：商品列表状态更新、加载状态更新
const init = async () => {
  const { categoryId } = route.query
  // 无搜索条件时显示空状态
  if (!categoryId && !state.keyword) {
    state.finished = true; state.loading = false; return
  }
  
  // 构建请求参数：分页 + 筛选 + 排序
  const { data, data: { list } } = await search({ 
    pageNumber: state.page, 
    goodsCategoryId: categoryId, 
    keyword: state.keyword, 
    orderBy: state.orderBy 
  })
  // 响应示例：{ list: [{goodsId:1, goodsName:'xxx', ...}], totalPage: 5 }
  
  // 分页累加（而非替换），实现无限滚动
  state.productList = state.productList.concat(list)
  state.totalPage = data.totalPage
  state.loading = false
  // 判断是否已加载完所有页
  if (state.page >= data.totalPage) state.finished = true
}

// Tab切换排序方式
// 输入：{name} - Tab的name属性值：''(推荐)、'new'(新品)、'price'(价格)
// 处理：更新排序字段并触发刷新
// 输出：orderBy状态变化，触发列表重新加载
const changeTab = ({ name }) => {
  state.orderBy = name  // 设置排序方式
  onRefresh()  // 刷新列表（page重置为1）
}

// 下拉刷新逻辑
const onRefresh = () => {
  state.refreshing = true  // 显示刷新动画
  state.finished = false   // 重置完成状态
  state.loading = true     // 设置加载中
  state.page = 1           // 重置为第一页
  onLoad()                 // 重新加载
}

// 上拉加载更多
const onLoad = () => {
  if (!state.refreshing && state.page < state.totalPage) {
    state.page = state.page + 1  // 不是刷新状态且有更多页，页码+1
  }
  if (state.refreshing) {
    state.productList = [];      // 刷新状态先清空列表
    state.refreshing = false;    // 关闭刷新状态
  }
  init()  // 执行加载
}
```

**与其他模块的衔接关系**：
- 依赖 `/src/service/good.js` 的 `search` 函数
- 从 `route.query` 获取 `categoryId` 或 `keyword` 作为筛选条件
- 点击商品调用 `productDetail()` 跳转到 `/product/:id` 详情页

### 4.4 搜索筛选数据流图

```
┌─────────────────────────────────────────────────────────────────┐
│ 场景1：从分类页进入商品列表                                      │
│ 用户在Category.vue点击三级分类"手机"                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 路由跳转: /product-list?categoryId=26                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ ProductList.vue init() 执行                                     │
│ 从 route.query 获取 categoryId = 26                             │
│ state.keyword = ''                                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ API 请求: GET /search                                           │
│ 参数: pageNumber=1, goodsCategoryId=26, keyword='', orderBy=''  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ State 更新: state.productList = [商品1, 商品2, ...]              │
│ UI 渲染商品列表                                                 │
└─────────────────────────────────────────────────────────────────┘

───────────────────────────────────────────────────────────────────

┌─────────────────────────────────────────────────────────────────┐
│ 场景2：切换排序方式为"价格"                                      │
│ 用户点击"价格"Tab                                                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ changeTab({name: 'price'}) 执行                                 │
│ state.orderBy = 'price'                                        │
│ 调用 onRefresh() 重置分页                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ API 请求: GET /search                                           │
│ 参数: pageNumber=1, goodsCategoryId=26, orderBy='price'        │
│ （后端按价格排序返回）                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ State 更新: 按价格升序/降序重新渲染商品列表                       │
└─────────────────────────────────────────────────────────────────┘

───────────────────────────────────────────────────────────────────

┌─────────────────────────────────────────────────────────────────┐
│ 场景3：滚动到底部，加载下一页                                    │
│ 用户滚动列表到末尾                                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ van-list 组件触发 @load 事件                                    │
│ 调用 onLoad() → page 从 1 → 2                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ API 请求: GET /search?pageNumber=2                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ State 更新: state.productList.concat(第二页数据)                 │
│ UI 列表尾部追加新商品                                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 五、会员中心与登录状态处理机制

### 5.1 模块架构总览

| 子模块 | 代码路径 | 核心状态/数据 |
|--------|----------|---------------|
| 登录页 | `/src/views/Login.vue` | `username` / `password` - 表单数据<br>`type` - login/register切换<br>`verify` - 验证码 |
| 会员中心 | `/src/views/User.vue` | `user` - 用户信息对象<br>`loading` - 加载状态 |
| HTTP拦截器 | `/src/utils/axios.js` | Token注入、响应统一处理、过期跳转 |
| 用户API | `/src/service/user.js` | `login()` / `register()` / `getUserInfo()` / `logout()` |
| 工具函数 | `/src/common/js/utils.js` | `getLocal()` / `setLocal()` - 本地存储操作 |

### 5.2 登录流程实现

**代码路径**：`/src/views/Login.vue`

#### 主要函数说明

| 函数名 | 输入 | 处理 | 输出 |
|--------|------|------|------|
| `toggle` | `v` - 'login'或'register' | 切换登录/注册模式 | 更新`type`状态 |
| `onSubmit` | `values` - 表单数据 | 1. 验证码校验<br>2. 调用login/register API<br>3. 保存token/页面刷新 | 登录成功刷新首页 |

#### 关键代码逻辑分析

```javascript
// 表单提交核心逻辑
// 输入：values - Vant Form收集的表单数据 {username, password}
// 处理：
//   1. 获取图形验证码进行校验（大小写不敏感）
//   2. 登录流程：密码MD5加密，调用login API
//   3. 注册流程：调用register API，成功后切换到登录
//   4. 登录成功将token存入localStorage
// 输出：登录成功刷新页面，注册成功切换模式
const onSubmit = async (values) => {
  // 验证码校验：从验证码组件获取生成的图片code
  state.imgCode = verifyRef.value.state.imgCode || ''
  // 小写转换后比较，实现大小写不敏感
  if (state.verify.toLowerCase() != state.imgCode.toLowerCase()) {
    showFailToast('验证码有误'); return
  }
  
  if (state.type == 'login') {
    // 登录 - 密码使用MD5加密传输
    const { data } = await login({
      "loginName": values.username,
      "passwordMd5": md5(values.password)  // 加密后密码
    })
    // 登录成功，data为token字符串
    setLocal('token', data)  // 保存到localStorage
    
    // 刷新页面以更新axios实例中的token（axios初始化时读取）
    window.location.href = '/'
  } else {
    // 注册 - 密码明文传输（后端会加密存储）
    await register({
      "loginName": values.username1,
      "password": values.password1
    })
    showSuccessToast('注册成功')
    state.type = 'login'  // 自动切换到登录界面
    state.verify = ''     // 清空验证码输入
  }
}
```

### 5.3 Token 机制与请求拦截器

**代码路径**：`/src/utils/axios.js`

#### 主要函数/配置说明

| 配置项 | 类型 | 职责说明 |
|--------|------|----------|
| `baseURL` | 全局配置 | 根据环境设置API基础地址 |
| `headers['token']` | 请求头 | 从localStorage读取token注入 |
| `interceptors.response` | 响应拦截器 | 统一处理业务状态码、错误提示、Token过期 |

#### 关键代码逻辑分析

```javascript
// 基础配置：根据开发/生产环境设置不同的API地址
axios.defaults.baseURL = import.meta.env.MODE == 'development' 
  ? '//backend-api-01.newbee.ltd/api/v1'  // 开发环境
  : '//backend-api-01.newbee.ltd/api/v1'  // 生产环境（本例相同）

// 跨域请求携带Cookie（需要后端配合）
axios.defaults.withCredentials = true
axios.defaults.headers['X-Requested-With'] = 'XMLHttpRequest'

// Token注入：从localStorage读取token，设置到请求头
// 注意：这里只在模块初始化时读取一次，登录后需要刷新页面才能更新
axios.defaults.headers['token'] = localStorage.getItem('token') || ''
axios.defaults.headers.post['Content-Type'] = 'application/json'

// 响应拦截器：统一处理所有HTTP响应
// 输入：res - Axios响应对象 {data, status, headers}
// 处理：
//   1. 检查响应数据类型是否为对象
//   2. 检查业务状态码resultCode是否为200
//   3. 416状态码表示Token过期，跳转到登录
//   4. 登录响应特殊处理，保存token到本地
// 输出：成功返回data字段，失败返回rejected Promise
axios.interceptors.response.use(res => {
  // 响应格式校验：后端应返回JSON
  if (typeof res.data !== 'object') {
    showFailToast('服务端异常！')
    return Promise.reject(res)
  }
  // 业务状态码判断：200为成功，其他为失败
  if (res.data.resultCode != 200) {
    if (res.data.message) showFailToast(res.data.message)
    // Token过期或无效（416状态码），跳转登录页
    if (res.data.resultCode == 416) {
      router.push({ path: '/login' })
    }
    // 登录接口特殊处理：登录成功后data是token字符串
    if (res.data.data && window.location.hash == '#/login') {
      setLocal('token', res.data.data)
      axios.defaults.headers['token'] = res.data.data  // 更新请求头
    }
    return Promise.reject(res.data)  // 抛出业务异常
  }
  // 正常返回：只返回data字段（过滤掉Axios包装）
  return res.data
})
```

**Token 机制数据流图**：

```
┌─────────────────────────────────────────────────────────────────┐
│ 应用初始化阶段                                                  │
│ main.js 导入 axios.js 模块                                      │
│ axios.defaults.headers['token'] = localStorage.getItem('token') │
│ token = 'xxx' 或 ''（用户未登录）                                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 用户访问需要登录的API（如获取购物车）                             │
│ cartStore.updateCart() → getCart()                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 请求发送: GET /shop-cart                                        │
│ Headers: { token: 'xxx' }                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 服务端响应: 200 OK                                              │
│ { resultCode: 200, data: [购物车列表] }                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Token 过期场景（416状态码）                                     │
│ 响应: { resultCode: 416, message: "Token已过期" }               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 拦截器处理: router.push({ path: '/login' })                      │
│ 用户被重定向到登录页重新登录                                     │
└─────────────────────────────────────────────────────────────────┘
```

### 5.4 登录状态检测与页面显示控制

**代码路径**：`/src/views/Home.vue`、`/src/components/NavBar.vue`

#### 主要函数说明

| 位置 | 函数/逻辑 | 处理 | 输出 |
|------|----------|------|------|
| Home.vue | `onMounted` | 1. 读取localStorage的token<br>2. 存在则设置`isLogin=true` | 显示用户图标或登录按钮 |
| NavBar.vue | `onMounted` | 1. 读取token<br>2. 已登录且非首页/分类页则更新购物车 | 更新购物车badge |

#### 关键代码逻辑分析

```javascript
// Home.vue - 首页判断登录状态
onMounted(async () => {
  const token = getLocal('token')  // 从localStorage读取
  if (token) {
    state.isLogin = true      // 设置响应式登录状态
    cart.updateCart()         // 更新购物车数量（显示badge）
  }
})

// NavBar.vue - 导航栏组件
onMounted(() => {
  const token = getLocal('token')
  const path = route.path
  // 条件更新购物车：已登录，且不在首页/分类页（避免重复请求）
  if (token && !['/home', '/category'].includes(path)) {
    cart.updateCart()
  }
})
```

**条件渲染说明**：

```vue
<!-- 未登录显示"登录"按钮，已登录显示用户图标 -->
<!-- v-if/v-else 根据isLogin状态决定显示内容 -->
<router-link to="./login" v-if="!state.isLogin">
  登录
</router-link>
<router-link to="./user" v-else>
  <van-icon name="manager-o" />
</router-link>
```

### 5.5 会员中心数据获取

**代码路径**：`/src/views/User.vue`

```javascript
const state = reactive({
  user: {},      // 用户信息对象
  loading: true  // 骨架屏加载状态
})

// 输入：无
// 处理：调用getUserInfo API，请求自动携带token
// 输出：用户信息对象，包含昵称、登录名、个性签名等
onMounted(async () => {
  // 请求头自动携带token，后端识别用户身份
  const { data } = await getUserInfo()
  // data示例：{ nickName: "新蜂用户", loginName: "user123", introduceSign: "..." }
  state.user = data
  state.loading = false  // 关闭骨架屏
})
```

**登录模块数据流图**：

```
┌─────────────────────────────────────────────────────────────────┐
│ 用户提交登录表单                                                │
│ username: "test", password: "123456", verify: "aBcD"           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ verifyRef验证: state.imgCode = "ABCD"                           │
│ state.verify = "aBcD" → 转换小写后匹配成功                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ API 请求: POST /user/login                                      │
│ Body: { loginName: "test", passwordMd5: "e10adc3949ba59ab..." } │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 响应: { resultCode: 200, data: "token_abc123xyz" }              │
│ setLocal('token', "token_abc123xyz")                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ window.location.href = '/' 页面刷新                             │
│ 重新加载时，axios.js读取新token注入请求头                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## 六、商品数据 API 请求的组织方式

### 6.1 API 服务层架构

**代码路径**：`/src/service/` 目录

| 模块文件 | 职责范围 | 依赖 | 调用者 |
|----------|----------|------|--------|
| `cart.js` | 购物车CRUD操作 | `../utils/axios` | Cart.vue, ProductDetail.vue, NavBar.vue |
| `good.js` | 商品详情、分类、搜索 | `../utils/axios` | Category.vue, ProductList.vue, ProductDetail.vue |
| `order.js` | 订单创建、支付、查询 | `../utils/axios` | CreateOrder.vue, Order.vue, OrderDetail.vue |
| `user.js` | 用户登录、注册、信息 | `../utils/axios` | Login.vue, User.vue, Setting.vue |
| `address.js` | 收货地址管理 | `../utils/axios` | CreateOrder.vue, Address.vue, AddressEdit.vue |
| `home.js` | 首页数据聚合 | `../utils/axios` | Home.vue |

**调用关系图**：

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Vue 组件      │────▶│   Service层     │────▶│   Axios 实例    │
│  (views/*.vue)  │    │ (service/*.js)  │    │  utils/axios    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                      │                       │
         ▼                      ▼                       ▼
  处理UI交互与状态        封装业务相关API          请求拦截/响应处理
  调用对应Service方法    返回Promise对象            统一错误处理
```

### 6.2 各模块 API 详细分析

#### 6.2.1 商品模块（good.js）

**代码路径**：`/src/service/good.js`

| 函数名 | 输入 | HTTP方法 | 端点 | 返回数据 |
|--------|------|----------|------|----------|
| `getDetail` | `id` - 商品ID | GET | `/goods/detail/${id}` | 商品详情对象 |
| `getCategory` | 无 | GET | `/categories` | 三级分类树数组 |
| `search` | `params` - 搜索参数对象 | GET | `/search` | 分页商品列表 |

**关键代码与衔接说明**：

```javascript
// 输入：id - 商品ID，数字类型
// 处理：拼接URL路径，发送GET请求
// 输出：Promise对象，resolve时为商品详情
export function getDetail(id) {
  return axios.get(`/goods/detail/${id}`);
  // 响应数据结构：{ goodsId, goodsName, sellingPrice, goodsCoverImg, ... }
}

// 输入：无
// 处理：获取全部分类数据
// 输出：Promise对象，resolve时为三级分类数组
export function getCategory() {
  return axios.get('/categories');
  // 响应数据结构见分类模块说明
}

// 输入：params - 查询参数对象
//   {
//     pageNumber: 页码,
//     goodsCategoryId?: 分类ID,
//     keyword?: 搜索关键词,
//     orderBy?: 排序方式
//   }
// 处理：发送带查询参数的GET请求
// 输出：Promise对象，resolve时为分页结果
export function search(params) {
  return axios.get('/search', { params });
  // 响应数据结构：{ list: [], totalPage, currPage }
}
```

**调用方衔接说明**：
- `ProductDetail.vue` - 商品详情页调用 `getDetail(route.params.id)`
- `Category.vue` - 分类页调用 `getCategory()` 获取左侧菜单数据
- `ProductList.vue` - 列表页调用 `search(params)` 实现搜索筛选

#### 6.2.2 购物车模块（cart.js）

**代码路径**：`/src/service/cart.js`

| 函数名 | 输入 | HTTP方法 | 端点 | 说明 |
|--------|------|----------|------|------|
| `addCart` | `params` - {goodsCount, goodsId} | POST | `/shop-cart` | 添加商品到购物车 |
| `modifyCart` | `params` - {cartItemId, goodsCount} | PUT | `/shop-cart` | 修改商品数量 |
| `getCart` | `params` - 可选分页 | GET | `/shop-cart` | 获取购物车列表 |
| `deleteCartItem` | `id` - 购物车项ID | DELETE | `/shop-cart/${id}` | 删除购物车项 |
| `getByCartItemIds` | `params` - {cartItemIds} | GET | `/shop-cart/settle` | 结算时获取选中商品 |

**关键代码逻辑**：

```javascript
// 输入：params - {goodsCount: 数量, goodsId: 商品ID}
// 处理：POST请求，参数在请求体
// 输出：添加结果
export function addCart(params) {
  return axios.post('/shop-cart', params);
  // 请求体示例：{goodsCount: 1, goodsId: 1001}
}

// 输入：params - {cartItemId, goodsCount}
// 处理：PUT请求，全量更新
// 输出：修改结果
export function modifyCart(params) {
  return axios.put('/shop-cart', params);
}

// 用于结算页面，根据选中的购物车项ID获取最新数据
// 输入：params - {cartItemIds: "1,2,3"} 逗号分隔的ID字符串
// 处理：获取待结算商品的最新价格等信息
// 输出：结算商品列表
export function getByCartItemIds(params) {
  return axios.get('/shop-cart/settle', { params });
  // 用于CreateOrder页面，确保价格是最新的
}
```

**数据流图（购物车API调用链）**：

```
┌─────────────────────────────────────────────────────────────────┐
│ ProductDetail.vue 调用                                          │
│ addCart({goodsCount: 1, goodsId: 1001})                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ POST /api/v1/shop-cart                                         │
│ Headers: { token: "xxx" }                                       │
│ Body: { "goodsCount": 1, "goodsId": 1001 }                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 响应: { resultCode: 200, message: "添加成功" }                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Cart.vue 调用 getCart({ pageNumber: 1 })                        │
│ 用于初始化购物车列表                                           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 响应: { resultCode: 200, data: [ {cartItemId, goodsName, ...} ] }│
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ CreateOrder.vue 调用 getByCartItemIds({ cartItemIds: "1,2" })   │
│ 用于结算时获取最新价格和库存                                    │
└─────────────────────────────────────────────────────────────────┘
```

#### 6.2.3 订单模块（order.js）

**代码路径**：`/src/service/order.js`

| 函数名 | 输入 | HTTP方法 | 端点 | 说明 |
|--------|------|----------|------|------|
| `createOrder` | `params` - {addressId, cartItemIds} | POST | `/saveOrder` | 创建订单 |
| `getOrderList` | `params` - 分页+状态筛选 | GET | `/order` | 获取订单列表 |
| `getOrderDetail` | `id` - 订单ID | GET | `/order/${id}` | 获取订单详情 |
| `cancelOrder` | `id` - 订单ID | PUT | `/order/${id}/cancel` | 取消订单 |
| `confirmOrder` | `id` - 订单ID | PUT | `/order/${id}/finish` | 确认收货 |
| `payOrder` | `params` - {orderNo, payType} | GET | `/paySuccess` | 模拟支付 |

#### 6.2.4 用户模块（user.js）

**代码路径**：`/src/service/user.js`

| 函数名 | 输入 | HTTP方法 | 端点 | 说明 |
|--------|------|----------|------|------|
| `getUserInfo` | 无 | GET | `/user/info` | 获取当前用户信息 |
| `EditUserInfo` | `params` - 用户信息对象 | PUT | `/user/info` | 更新用户信息 |
| `login` | `params` - {loginName, passwordMd5} | POST | `/user/login` | 用户登录 |
| `logout` | 无 | POST | `/user/logout` | 用户登出 |
| `register` | `params` - {loginName, password} | POST | `/user/register` | 用户注册 |

#### 6.2.5 地址模块（address.js）

**代码路径**：`/src/service/address.js`

| 函数名 | 输入 | HTTP方法 | 端点 | 说明 |
|--------|------|----------|------|------|
| `addAddress` | `params` - 地址对象 | POST | `/address` | 新增地址 |
| `EditAddress` | `params` - 地址对象（含ID） | PUT | `/address` | 编辑地址 |
| `DeleteAddress` | `id` - 地址ID | DELETE | `/address/${id}` | 删除地址 |
| `getDefaultAddress` | 无 | GET | `/address/default` | 获取默认地址 |
| `getAddressList` | 无 | GET | `/address` | 获取地址列表 |
| `getAddressDetail` | `id` - 地址ID | GET | `/address/${id}` | 获取单条地址详情 |

### 6.3 HTTP 请求响应统一规范

所有 API 采用统一的响应格式，由 Axios 拦截器统一处理：

#### 6.3.1 请求格式

```javascript
// GET 请求示例（参数在URL）
axios.get('/search', { 
  params: { 
    pageNumber: 1, 
    keyword: '手机' 
  } 
})

// POST/PUT 请求示例（参数在Body）
axios.post('/shop-cart', { 
  goodsCount: 1, 
  goodsId: 1001 
})
// Content-Type: application/json
```

#### 6.3.2 响应格式

```json
{
  "resultCode": 200,           // 业务状态码
  "message": "SUCCESS",        // 提示信息
  "data": {                    // 响应数据主体
    "list": [],
    "totalPage": 5,
    "currPage": 1
  }
}
```

| resultCode | 处理方式 | 说明 |
|------------|----------|------|
| 200 | 正常返回 `res.data` | 成功 |
| 416 | 跳转 `/login` | Token过期/无效，需要重新登录 |
| 其他 | 显示 `message` 错误提示，reject Promise | 业务错误（如库存不足、参数错误等） |

#### 6.3.3 API 层数据流完整链路

```
┌─────────────────────────────────────────────────────────────────┐
│ 组件调用 Service 函数                                           │
│ ProductList.vue: search({ pageNumber: 1, keyword: '手机' })     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Service 层封装                                                 │
│ return axios.get('/search', { params: params })                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Axios 请求发送（拦截器注入token）                                │
│ GET /api/v1/search?pageNumber=1&keyword=%E6%89%8B%E6%9C%BA       │
│ Headers: { token: "xxx" }                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 后端响应（JSON）                                                │
│ {                                                               │
│   "resultCode": 200,                                            │
│   "message": "SUCCESS",                                         │
│   "data": {                                                     │
│     "list": [ {goodsId: 1, goodsName: "iPhone 15", ...} ],      │
│     "totalPage": 10,                                            │
│     "currPage": 1                                               │
│   }                                                             │
│ }                                                               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Axios 响应拦截器处理                                            │
│ resultCode === 200 → return res.data                           │
│ 组件获取到 data 对象（不是完整响应）                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 组件更新状态                                                   │
│ state.productList = state.productList.concat(data.list)        │
└─────────────────────────────────────────────────────────────────┘
```

---

## 七、总结

### 7.1 技术栈与架构特点

| 技术/架构 | 选型说明 | 优势 |
|-----------|----------|------|
| Vue 3 Composition API | 最新稳定版 | 更好的逻辑复用、类型推导、Tree Shaking |
| Pinia 状态管理 | Vue官方推荐轻量方案 | 简单API、DevTools支持、模块化设计 |
| Vue Router 4 | 官方路由 | 与Vue3完美集成、支持动态路由、History模式 |
| Vant 4 UI | 移动端组件库 | 丰富的组件、良好的移动端体验、主题定制 |
| Axios 拦截器 | HTTP请求统一处理 | Token注入、错误统一处理、响应格式标准化 |
| Service层架构 | 模块化封装API | 代码复用、关注点分离、易于维护 |

### 7.2 核心业务流程覆盖度

| 业务流程 | 实现完整性 | 核心页面/组件 |
|----------|------------|--------------|
| 商品浏览 | ✅ 完整 | Home.vue（推荐）、Category.vue（分类）、ProductList.vue（搜索）、ProductDetail.vue（详情） |
| 搜索筛选 | ✅ 完整 | 关键词搜索、分类筛选、排序切换（推荐/新品/价格）、分页加载 |
| 购物车管理 | ✅ 完整 | 添加、删除、数量修改、全选/单选、结算跳转 |
| 订单流程 | ✅ 完整 | 生成订单、地址选择、支付模拟、订单列表、订单详情 |
| 用户系统 | ✅ 完整 | 登录、注册、Token认证、个人中心、登出 |
| 地址管理 | ✅ 完整 | 地址CRUD、默认地址、订单结算地址选择 |

### 7.3 关键设计模式与最佳实践

| 设计模式 | 应用场景 | 实现方式 |
|----------|----------|----------|
| 单例模式 | Axios实例、Pinia Store | 模块导出单例对象 |
| 拦截器模式 | HTTP请求/响应统一处理 | Axios interceptors |
| 响应式模式 | 状态驱动UI更新 | Vue3 ref/reactive + Pinia |
| 模块化架构 | 业务代码组织 | Service层按领域拆分（cart/good/order/user/address） |
| 路由守卫 | 页面转场、权限控制 | router.beforeEach 实现动画和重定向 |
| 状态提升/共享 | 跨组件通信（购物车数量） | Pinia Store 全局状态管理 |

### 7.4 数据流设计特点总结

**统一的数据流模式（Actions → State → UI）**：

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   用户/系统     │────▶│   业务逻辑层     │────▶│    响应式       │
│   Actions      │     │ （API调用/计算）  │     │     State       │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                         │
                                                         ▼
                                                  ┌─────────────────┐
                                                  │   Vue 自动      │
                                                  │   驱动UI更新    │
                                                  └─────────────────┘
```

**各模块一致性**：
1. **购物车场景**：点击添加 → 调用addCart API → 更新cartStore.count → NavBar显示badge
2. **登录场景**：提交表单 → login API → 保存token到localStorage → 刷新页面更新状态
3. **搜索场景**：输入关键词 → 调用search API → 更新productList → 列表渲染
4. **订单场景**：点击结算 → createOrder API → 保存orderNo → 显示支付弹窗

这种统一的响应式数据流模式保证了代码风格的一致性和可维护性。