# BiliRev

**让操作融入体验，而不是藏在菜单里。**

BiliRev 是从零构建的非官方哔哩哔哩 Android 客户端。以 Kotlin、Jetpack Compose 和原生播放能力为基础，以 Flow Design 和 Flow Interaction 为产品特色。手势优先，而非手势独占。

## 项目规范

| 文档 | 内容 |
|---|---|
| [PRODUCT](docs/PRODUCT.md) | P01 已确认产品定义 v1.0 |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | 技术选型、模块及状态管理 |
| [DESIGN_SYSTEM](docs/DESIGN_SYSTEM.md) | 视觉体系、组件、主题 |
| [GESTURE_SPEC](docs/GESTURE_SPEC.md) | 统一手势语言、场景映射与冲突仲裁 |
| [MOTION_SPEC](docs/MOTION_SPEC.md) | 动效系统、生命周期与性能验收 |
| [PLAYER_SPEC](docs/PLAYER_SPEC.md) | 播放器、弹幕与连续播放 |
| [ROADMAP](docs/ROADMAP.md) | P01–P10 设计与 Dev00–Dev09 开发路线 |
| [QUALITY_GATE](docs/QUALITY_GATE.md) | 构建、测试及真机验收 |
| [PROGRESS](PROGRESS.md) | 当前进度与待办 |
| [AGENTS](AGENTS.md) | 人类与 AI 协作开发约束 |

## 当前状态

Pre-Dev：P01 产品定义 v1.0 已确认，P02 待评审。默认一级导航为浏览、关注、媒体库，个人资料与设置从顶部头像访问；退出视频默认暂停并保存进度。支持游客浏览及登录。完整设计冻结并获得用户授权前不启动 Dev00。尚无 Android 工程、APK 或经验证的性能结果。

本项目与哔哩哔哩官方无关。尊重平台条款、版权、账号隐私及内容访问权限。许可证与第三方依赖审查在正式引入代码前完成。
