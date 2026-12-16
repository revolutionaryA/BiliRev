# 工程架构 v0.1

## 产品约束（P01 已确认，具体实现待 P04/P06）

应用壳默认三空间：浏览、关注、媒体库；个人资料/设置走顶部头像入口。共享内容导航保持各自返回路径。游客可访问授权公开内容；需要账户的操作按需登录。退出视频默认暂停并保存进度；显式小窗、全屏切换与退出详情区分处理。

## 技术路线（待 Dev00 兼容性验证）

Kotlin + Jetpack Compose；Navigation 3（若稳定性/兼容性不达标，采用 ADR 记录替代）；Media3/ExoPlayer；Coil 3；Retrofit/OkHttp + Kotlinx Serialization；Room、DataStore；Hilt；ViewModel/StateFlow、协程；Macrobenchmark、Compose UI 测试；GitHub Actions。最低 Android 10（API 29）暂定，版本在工程启动时锁定。SaltUI 只作可选参考或经许可审查后的实现依赖，不主导视觉。

## 模块方向

- app：应用壳、导航、DI 组装。
- core:model、core:data、core:network、core:database：模型、仓库、服务和存储。
- core:design：RevDesign / RevColor，主题、tokens、基础组件。
- core:interaction：RevGesture / RevMotion / RevHaptic / RevSurface，统一交互及动效。
- core:player：RevPlayer，播放会话、Surface、弹幕独立渲染。
- feature:*：home、video、search、comments、dynamic、profile 等按需引入。
- benchmark：启动、滚动、切换、播放转场。

初期可合并物理模块；逻辑边界先清晰，按真实需求拆分。feature 不互相直接依赖，由 app 导航和共享接口协调；core 不依赖 feature。

## 状态与数据

单向数据流：用户 Intent → ViewModel/UseCase → Repository → UiState → Compose。StateFlow 生命周期感知收集；一次性事件使用有明确消费语义的机制，禁止重组重复请求。稳定 ID、稳定 Lazy 列表 key；按导航栈保存滚动位置、筛选及搜索状态；SavedStateHandle 仅保存必要轻量数据。

播放器 session 独立于详情 composable；导航不直接创建/销毁播放引擎。图像请求与共享元素 identity 稳定，过渡持有同一可用 drawable/缓存；页面退出前同步交接图层。

API DTO 与域模型分离；错误分类（网络、认证、限流、业务、解析）；有界重试、取消、缓存失效；接口变更局限于适配层。使用系统安全能力保护凭据，日志脱敏；不记录明文 Cookie/token。模拟数据源与真实数据源实现相同接口。

## 决策

重大架构、依赖、公共 API 或默认交互变更写 docs/adr/NNNN-title.md，记录背景、选项、决策、影响、验证与回滚。
