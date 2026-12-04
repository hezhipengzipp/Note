# MVP、MVVM 与 MVI 对比

---

## 一、结构对比

```
MVP：
View ←── Presenter ──→ Model
  │         ↑
  └──接口回调─┘

MVVM：
View ──观察──→ ViewModel ──→ Model
  │              ↑
  └──数据绑定─────┘

MVI：
        Intent（用户意图）
View ───────────────────→ ViewModel ──→ Model
  ↑                            │
  └────────── State ───────────┘
        （单一、不可变、唯一数据源）
```

三者的通信方向：

- **MVP**：View 和 Presenter 通过接口双向通信，View 主动调用 Presenter，Presenter 回调 View。
- **MVVM**：View 观察 ViewModel 的可观察数据，ViewModel 不持有 View。
- **MVI**：View 只能发 Intent、渲染 State，状态只能由 ViewModel 单向产出。

## 二、代码对比

### MVP

```kotlin
// 1. 定义接口
interface UserView {
    fun showLoading()
    fun showUser(user: User)
    fun showError(msg: String)
}

// 2. Presenter 持有 View 接口
class UserPresenter(private val view: UserView) {
    fun loadUser(id: String) {
        view.showLoading()
        api.getUser(id, onSuccess = { user ->
            view.showUser(user)
        }, onError = { msg ->
            view.showError(msg)
        })
    }
}

// 3. Activity 实现接口
class UserActivity : AppCompatActivity(), UserView {
    private val presenter = UserPresenter(this)

    override fun showLoading() { progressBar.visible() }
    override fun showUser(user: User) { nameTv.text = user.name }
    override fun showError(msg: String) { toast(msg) }

    override fun onDestroy() {
        presenter.detachView()  // 必须手动解绑
        super.onDestroy()
    }
}
```

### MVVM

```kotlin
// 1. ViewModel 不持有 View
class UserViewModel : ViewModel() {
    private val _state = MutableStateFlow<UiState>(UiState.Loading)
    val state = _state.asStateFlow()

    fun loadUser(id: String) {
        viewModelScope.launch {
            _state.value = UiState.Loading
            try {
                val user = api.getUser(id)
                _state.value = UiState.Success(user)
            } catch (e: Exception) {
                _state.value = UiState.Error(e.message)
            }
        }
    }
}

// 2. Activity 只观察数据
class UserActivity : AppCompatActivity() {
    private val viewModel: UserViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.state.collect { state ->
                    when (state) {
                        is UiState.Loading -> progressBar.visible()
                        is UiState.Success -> nameTv.text = state.user.name
                        is UiState.Error -> toast(state.msg)
                    }
                }
            }
        }
    }
}
```

### MVI

```kotlin
// 1. 唯一的不可变状态
data class UserUiState(
    val isLoading: Boolean = false,
    val user: User? = null,
    val error: String? = null
)

// 2. 用户意图：View 能做的所有操作
sealed interface UserIntent {
    data class Load(val id: String) : UserIntent
    object Retry : UserIntent
}

// 3. ViewModel：接收 Intent，产出 State
// 实际项目通过 Hilt / ViewModelFactory 注入 repo
class UserViewModel(private val repo: UserRepository) : ViewModel() {
    private val _state = MutableStateFlow(UserUiState())
    val state: StateFlow<UserUiState> = _state.asStateFlow()

    private var lastId: String? = null // 请求参数，不属于 UI 状态

    fun onIntent(intent: UserIntent) {
        when (intent) {
            is UserIntent.Load -> {
                lastId = intent.id
                load(intent.id)
            }
            is UserIntent.Retry -> lastId?.let(::load)
        }
    }

    private fun load(id: String) {
        viewModelScope.launch {
            _state.update { it.copy(isLoading = true, error = null) }
            try {
                val user = repo.getUser(id)
                _state.update { it.copy(isLoading = false, user = user) }
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                _state.update { it.copy(isLoading = false, error = e.message) }
            }
        }
    }
}

// 4. View 只发 Intent、只渲染 State
class UserActivity : AppCompatActivity() {
    private val viewModel: UserViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        retryBtn.setOnClickListener {
            viewModel.onIntent(UserIntent.Retry)
        }

        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.state.collect { state ->
                    progressBar.isVisible = state.isLoading
                    nameTv.text = state.user?.name.orEmpty()
                    errorTv.isVisible = state.error != null
                    errorTv.text = state.error.orEmpty()
                }
            }
        }
    }
}
```

MVI 的关键约束：

```
① 一个页面只有一个 UiState
② UiState 不可变，只能通过 copy() 产生新值
③ View 不调用 load() / refresh() 这类方法，只发 Intent
④ 所有状态变化都经过同一入口 onIntent()，便于追踪和测试
```

注意：MVI 里的 **Intent 是"用户意图"**，不是 Android 的 `android.content.Intent`。

## 三、核心区别

| | MVP | MVVM | MVI |
|---|---|---|---|
| 通信方式 | 接口回调（手动） | 数据绑定/观察者（自动） | Intent 上行 + State 下行 |
| Presenter/ViewModel 持有 View | 持有 View 接口引用 | 不持有 View 引用 | 不持有 View 引用 |
| 数据流方向 | 双向（View↔Presenter） | 双向/可单向（View 调方法，观察状态） | 严格单向（Intent → State → View） |
| 状态管理 | 分散在 View / Presenter | 多个可观察字段，容易状态爆炸 | 单一不可变 State，唯一数据源 |
| 内存泄漏风险 | 高（Presenter 持有 View） | 低（ViewModel 不持有 View） | 低（ViewModel 不持有 View） |
| 生命周期感知 | 需要手动管理 | 自动（ViewModel + LiveData/Flow） | 自动（ViewModel + StateFlow） |
| 可测试性 | 需要 Mock View 接口 | 直接测试 ViewModel | 测试 Intent → State 转换，最易纯函数化 |
| 代码量 | 多（定义接口） | 少（数据绑定） | 更多（State / Intent / Reducer 模板） |
| 事件处理 | 接口方法 | StateFlow / SharedFlow / LiveData | Intent 建模 + Effect 通道 |
| 典型问题 | 接口爆炸、泄漏 | 状态分散、事件重放 | 模板代码多、简单页面过重 |

## 四、MVVM 解决了 MVP 的什么问题

```
MVP 的痛点：
1. 接口爆炸 — 每个页面一个 View 接口，方法越来越多
2. 生命周期 — 手动在 onDestroy 解绑，忘了就泄漏
3. 状态恢复 — Activity 重建后 Presenter 重新创建，数据丢失

MVVM 解决：
1. 没有接口 — 数据驱动 UI
2. 不需要解绑 — ViewModel 不持有 View
3. 自动恢复 — ViewModel 在配置变更时存活
```

## 五、MVVM 的缺点

### 1. 数据绑定难以调试

```kotlin
// XML 里直接绑定，出了 bug 不知道在哪
<TextView android:text="@{viewModel.userName}" />
// 问题：userName 为空，是 ViewModel 没赋值？还是绑定表达式写错？
// 没有断点可以打
```

### 2. 状态管理复杂

```kotlin
// 页面状态多时，ViewModel 臃肿
class HomeViewModel : ViewModel() {
    val banner = MutableStateFlow<List<Banner>>(empty())
    val news = MutableStateFlow<List<News>>(empty())
    val loading = MutableStateFlow(false)
    val error = MutableStateFlow<String?>(null)
    val refreshing = MutableStateFlow(false)
    val page = MutableStateFlow(1)
    val hasMore = MutableStateFlow(true)
    // 状态爆炸...
}
```

### 3. 事件处理不直观

```kotlin
// UI 事件（Toast、跳转）用数据流表达很别扭
class LoginViewModel : ViewModel() {
    // ❌ StateFlow 有问题：页面重建会重新收到
    private val _toast = MutableStateFlow("")

    // ✅ 用 SharedFlow，但增加了复杂度
    private val _event = MutableSharedFlow<UiEvent>()
}
```

### 4. 学习曲线

```
MVP：接口回调，Android 开发者秒懂
MVVM：StateFlow / SharedFlow / LiveData / 作用域 / 结构化并发
      概念多，新手容易用错
```

### 5. 过度设计

```kotlin
// 简单页面也搞 MVVM → 杀鸡用牛刀
// 一个设置页面，就几个开关，还需要 ViewModel + StateFlow 吗？
class SettingsViewModel : ViewModel() {
    private val _darkMode = MutableStateFlow(false)
    val darkMode = _darkMode.asStateFlow()
    fun toggleDarkMode() { _darkMode.value = !_darkMode.value }
}
// 直接 SharedPreferences + setState 就行了
```

### 6. 输入场景绕

```kotlin
// 用户输入 → 通知 ViewModel → 更新 State → UI 订阅更新输入框
// 中间有延迟，输入框可能闪烁
// TextWatcher 触发 → 再次通知 ViewModel → 循环风险
```

## 六、MVI：用单向数据流解决状态问题

MVI 的核心：

```
        ┌─────────────────────────────────────┐
        │                                     │
        ▼                                     │
   View（只渲染 State）                       │
        │                                     │
        │ 用户操作 → Intent                    │
        ▼                                     │
   ViewModel（处理 Intent / 异步结果）         │
        │                                     │
        ▼                                     │
   State（不可变，唯一数据源） ────────────────┘
```

三句话：

- **State 是唯一数据源**：一个页面只有一个 `UiState`，UI 完全由它决定，即 `UI = f(State)`。
- **Intent 是唯一入口**：View 不直接调用业务方法，只把用户操作包装成 Intent。
- **数据流单向**：Intent → ViewModel → State → View，View 永远不反向修改 State。

### MVI 解决了 MVVM 的什么问题

| MVVM 的痛点 | MVI 的做法 |
|---|---|
| 多个 `StateFlow` 各管一块，更新不同步 | 合并成一个不可变 `UiState`，一次更新 |
| 状态变化入口分散（View 调多个方法、ViewModel 多处赋值） | 只能通过 Intent 入口修改，便于日志和断点 |
| `isLoading` + `error` 可能同时为 true 等非法组合 | 用 `data class` / `sealed class` 建模，集中约束 |
| Toast、跳转用 `StateFlow`，页面重建会重放 | 放入 `Effect` 通道，只消费一次 |
| 状态逻辑分散，难单测 | State 转换可抽成纯函数 `reduce(state, intent)` |

但要注意：**MVI 不会自动解决事件重放**。Toast、导航、弹窗这类一次性事件，仍然需要单独的 `Effect` / `Channel` / `SharedFlow(replay = 0)` 通道；如果继续用 `StateFlow` 表达，就会在旋转屏幕、重新订阅时重复触发。

### MVI 的代价

1. **模板代码多**：每个页面都要定义 `State`、`Intent`，复杂页面还要 `Effect`、`Reducer`。
2. **简单页面过重**：一个设置页只有几个开关，用 MVI 反而增加理解成本。
3. **大 State 的 copy 成本**：不可变状态每次 `copy()` 都会产生新对象；列表很大时要注意拆分 State、使用持久化集合，或利用 Compose 的稳定性优化。
4. **学习曲线和团队约束**：MVI 的价值依赖"所有状态变化必须走 Intent"的纪律；只要有人绕过入口直接改 State，就会退化成难维护的 MVVM。
5. **导航/事件的处理仍有争议**：Effect 用 `Channel` 还是 `SharedFlow`、是否应该把导航也建模成状态，业界没有统一答案。

### MVI 和 MVVM 的边界其实很模糊

现代 Android 的 MVVM 经常已经使用单一 `UiState` + `StateFlow`，看起来和 MVI 很像。可以这样区分：

```
MVVM：
  View 可以调用 viewModel.loadUser()、viewModel.refresh() 等多个方法
  ViewModel 暴露多个状态字段或一个状态对象
  数据流"可以"单向，但不强制

MVI：
  View 只有一个入口：viewModel.onIntent(intent)
  页面只有一个 State，所有变化都通过 Intent 驱动
  数据流"强制"单向
```

所以更准确的说法是：**MVI 不是替代 MVVM 的新分层，而是对 MVVM 数据流的进一步约束**。在 Android 上，MVI 通常仍然由 `ViewModel + StateFlow` 承载，只是把"多个方法 + 多个状态"收敛成"一个 Intent 入口 + 一个 State 出口"。

落地方式有两种：

- 不引入框架，用 `ViewModel + StateFlow + sealed Intent` 手写，大多数项目够用；
- 引入 Orbit MVI、MVIKotlin、Mavericks 等库，获得 Reducer、Middleware、Effect 等更完整的约束。

另外，MVI 常被类比为 Redux：两者都强调单向数据流，但 Redux 通常是**全局单一 Store**，MVI 通常是**页面级 State**。

### 面试怎么答

> MVI 可以理解为 MVVM 的强化版：单一不可变 State + Intent 统一入口 + 严格单向数据流。它主要解决 MVVM 在复杂页面下状态分散、状态可被随意修改、一次性事件重放的问题。但 MVI 模板代码更多，简单页面用它反而过重。Android 上的 MVI 一般还是用 ViewModel + StateFlow 实现，并不是新的层级架构。

## 七、怎么选

| 场景 | 推荐 |
|---|---|
| 简单页面（设置、关于） | MVC / 直接写 |
| 中等复杂度、状态不复杂 | MVVM |
| 状态多、交互复杂、多人协作 | MVI |
| 复杂业务 + 强测试要求 | MVVM / MVI + Clean Architecture |
| 老项目维护 | 保持 MVP / MVVM，不强改 |

**一句话**：MVP 是"推模式"（Presenter 推给 View），MVVM 是"拉模式"（View 从 ViewModel 拉数据），MVI 是"单向循环"（View 发 Intent，ViewModel 产出唯一 State）。MVVM 解决解耦和生命周期，MVI 进一步解决状态一致性；架构没有绝对优劣，匹配页面复杂度即可。
