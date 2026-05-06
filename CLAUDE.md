# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

AndroidAPS (Advanced Artificial Pancreas System) 是一个用于管理 1 型糖尿病的开源 Android 应用，支持人工胰腺系统功能，包括胰岛素泵控制、连续血糖监测等。

## 常用构建命令

### 基础构建
```bash
# 构建所有变体
./gradlew build

# 构建特定变体
./gradlew assembleFullDebug
./gradlew assemblePumpcontrolDebug
./gradlew assembleAapsclientDebug
```

### 代码检查
```bash
# 运行代码格式化检查
./gradlew ktlintCheck

# 自动格式化代码
./gradlew ktlintFormat

# 运行 Android Lint
./gradlew lint
```

### 测试
```bash
# 运行所有单元测试（带代码覆盖率）
./gradlew -Pcoverage -PfirebaseDisable testFullDebugUnitTest

# 运行特定模块的测试
./gradlew :app:testFullDebugUnitTest
./gradlew :core:data:testDebugUnitTest

# 运行 Android 集成测试
./gradlew connectedFullDebugAndroidTest
```

### 代码覆盖率
```bash
# 生成整体覆盖率报告
./gradlew jacocoAllDebugReport

# 报告位置: build/reports/jacoco/jacocoAllDebugReport/html/index.html
```

### 清理
```bash
./gradlew clean
```

## 项目架构

### 模块结构

项目采用多模块架构，模块间通过依赖注入（Dagger 2）解耦：

- **app**: 主应用模块，包含 Application 类和主要 Activity
- **wear**: 穿戴设备（手表）模块
- **benchmark**: 性能基准测试模块
- **core/**: 核心功能模块
  - `data`: 数据模型和 APS 算法相关数据
  - `graph`: 图表数据逻辑
  - `graphview`: 自定义图表视图
  - `interfaces`: 核心接口定义（APS、数据库、日志、UI 等）
  - `keys`: 类型安全的配置键（使用自定义 Key 系统）
  - `libraries`: 第三方库封装
  - `nssdk`: Nightscout SDK 集成
  - `objects`: 通用对象和数据类
  - `ui`: 核心 UI 组件和扩展
  - `utils`: 工具类和辅助函数
  - `validators`: 数据验证逻辑

- **database/**: 数据库层
  - `impl`: Room 数据库实现
  - `persistence`: 数据持久化抽象层

- **plugins/**: 功能插件模块
  - `aps`: 算法插件（OpenAPS SMB、动态 ISF 等）
  - `automation`: 自动化功能（事件、动作）
  - `configuration`: 应用配置和设置
  - `constraints`: 约束条件（目标、安全限制）
  - `insulin`: 胰岛素计算（IOB、COB）
  - `main`: 主要功能（概览、胰岛素、配置文件、治疗事件）
  - `sensitivity`: 敏感性分析（ISF、CSF）
  - `smoothing`: 血糖数据平滑处理
  - `source`: 数据源集成（xDrip、Libre、夜间分享）
  - `sync`: 同步功能（NS Client、Open Humans）

- **pump/**: 胰岛素泵驱动模块
  - `common`: 泵通用接口和基础功能
  - `rileylink`: RileyLink 通信模块
  - `combov2`: ComboV2 泵
  - `dana`: Dana 系列泵（基础模块）
  - `danar`: DanaR 泵
  - `danars`: DanaRS 泵
  - `diaconn`: Diaconn G8 泵
  - `eopatch`: EOPatch 泵
  - `equil`: Equil 泵
  - `insight`: Insight 泵
  - `medtronic`: Medtronic 泵
  - `medtrum`: Medtrum 泵
  - `omnipod`: Omnipod 系列（common, eros, dash）
  - `virtual`: 虚拟泵（用于测试和演示）

- **ui**: UI 模块（Activity、Fragment、Dialog）
- **workflow**: 工作流模块（设置向导、目标设定）
- **shared/impl**: 共享实现（日志、偏好设置）
- **shared/tests**: 测试共享代码

### 技术栈

- **语言**: Kotlin + Java 21
- **构建**: Gradle 8.x，Kotlin DSL
- **依赖注入**: Dagger 2（使用 dagger.android）
- **异步**: RxJava 3 + Kotlin Coroutines
- **UI**: View + DataBinding（部分使用 Compose）
- **数据库**: Room
- **代码生成**: KSP（Kotlin Symbol Processing）
- **测试**: JUnit 5, Mockito, AndroidX Test
- **代码检查**: ktlint, Android Lint
- **CI/CD**: CircleCI
- **远程配置**: Firebase Remote Config
- **崩溃报告**: Firebase Crashlytics

### 依赖注入

项目使用 Dagger 2 进行依赖注入，主要通过 AppComponent 进行组件组织。所有模块通过各自的 Module 提供依赖：

- 主要应用组件: `app.aaps.di.AppComponent`
- 每个 Gradle 模块都有对应的 Dagger Module（如 `CoreModule`, `ApsModule`, `PumpCommonModule` 等）
- 使用 KSP 生成 Dagger 注解处理器代码

### 配置键系统

项目使用自定义的类型安全配置键系统（在 `core/keys` 模块）：

- 所有配置项都通过 Key 类定义（如 `BooleanKey`, `IntKey`, `StringKey`, `UnitDoubleKey`）
- 支持组合键（如 `LongComposedKey`）用于复杂数据结构
- 通过 `Preferences` 接口访问，替代传统的 SharedPreferences
- 示例: `preferences.get(BooleanKey.NsClientLogAppStart)`

### 应用变体

项目支持多个应用变体（在 `app/build.gradle.kts` 中定义）：

- **full**: 完整版 (default) - `info.nightscout.androidaps`
- **pumpcontrol**: 仅泵控制版 - `info.nightscout.aapspumpcontrol`
- **aapsclient**: 客户端版 1 - `info.nightscout.aapsclient`
- **aapsclient2**: 客户端版 2 - `info.nightscout.aapsclient2`

每个变体有不同的 applicationId 和图标。

### 构建要求

- **最小 SDK**: 31 (Android 12)
- **目标 SDK**: 32 (Android 12L)
- **编译 SDK**: 36 (Android 14)
- **Java 版本**: 21
- **JVM 目标**: JVM_21
- **Kotlin**: 使用实验性特性标记：
  - `kotlin.RequiresOptIn`
  - `kotlin.ExperimentalUnsignedTypes`
  - `@JvmDefault` 支持

### Git 集成

项目在构建时会检查 Git 状态：

- `gitAvailable()`: 检查 Git 系统是否可用
- `allCommitted()`: 检查是否有未提交的更改（忽略 `.idea/codeStyles/`）
- `isMaster()`: 检查当前是否在 master 分支
- 在 master 分支构建时，如果有未提交的更改会抛出异常

### 数据库迁移

应用启动时会执行数据迁移（`MainApp.doMigrations()`），包括：

- 配置键格式的迁移（从旧的 SharedPreferences 到新的 Key 系统）
- Activity Monitor 数据迁移
- Objectives（目标）数据迁移
- ConfigBuilder（插件配置）数据迁移
- Profile（配置文件）数据迁移
- 循环模式（APS 模式）迁移

### 插件系统

应用通过插件架构组织功能（在 `app.aaps.implementation.plugin.PluginStore`）：

- 所有插件实现 `PluginBase` 接口
- 通过 `ConfigBuilder` 初始化和管理插件
- 插件支持启用/禁用和显示/隐藏配置
- 主要插件类别：APS、数据源、泵驱动、约束条件等

### 测试

- 测试位于 `src/test` 和 `src/androidTest`
- 使用 Jacoco 生成代码覆盖率报告
- 排除生成的代码（Dagger、DataBinding、BuildConfig 等）
- 覆盖率报告包含所有子项目的覆盖率数据

### 代码风格

- 使用 ktlint 进行代码格式化
- 默认缩进: 4 个空格
- 提交前应运行 `./gradlew ktlintFormat` 格式化代码
- 使用 Android Studio 的 Ctrl+Alt+L 快捷键

### 翻译

- 所有用户可见文本应使用 Android 翻译机制（strings.xml 和 @strings/id）
- 只提供英文字符串
- 其他语言通过 Crowdin 翻译: https://crowdin.com/project/androidaps

## 关键类和入口点

- **MainApp**: 应用入口，继承 DaggerApplication，初始化依赖注入、插件、数据库迁移等
- **MainActivity**: 主 Activity
- **ConfigImpl**: 应用配置实现
- **UIInteractionImpl**: UI 交互实现
- **PluginStore**: 插件存储和管理
- **CompatDBHelper**: 数据库兼容性助手（处理数据库变更）
- **ProcessLifecycleListener**: 应用生命周期监听器

## 常见开发任务

### 添加新的配置项

1. 在 `core/keys` 模块的相应 Key 类中定义新的 Key
2. 在需要的地方通过 `preferences.get(key)` 或 `preferences.put(key, value)` 访问

### 添加新插件

1. 创建新的插件模块在 `plugins/` 目录下
2. 实现 `PluginBase` 接口
3. 在对应的 Dagger Module 中提供插件依赖
4. 在 `PluginsListModule` 中注册插件

### 添加新泵驱动

1. 创建新的泵模块在 `pump/` 目录下
2. 实现 `PumpInterface` 和相关接口
3. 在 `pump/common` 中定义通用功能
4. 在 AppComponent 中添加对应的 Module
5. 必要时实现 RileyLink 通信（如果需要）

### 数据库修改

1. 修改 Room 实体和 DAO
2. 创建数据库迁移策略
3. 使用 `CompatDBHelper` 处理向后兼容
4. 更新 `PersistenceLayer` 接口和实现

### 翻译新文本

1. 在相应的 `strings.xml` 中添加英文字符串
2. 在代码中使用 `context.getString(R.string.xxx)` 或 `rh.gs(R.string.xxx)`
3. 不要直接硬编码文本
4. 翻译会自动同步到 Crowdin

## 重要注意事项

- 在 master 分支构建时，不允许有未提交的更改（会抛出异常）
- Git 系统必须可用，Windows 上需要使用管理员权限运行 Android Studio
- 使用 Firebase 进行远程配置和崩溃报告
- 使用 LeakCanary 检测内存泄漏（在生产构建中禁用）
- 应用需要蓝牙权限、网络权限、位置权限等多个敏感权限
- 支持从多个外部应用接收血糖数据（xDrip、Dexcom、Libre 等）
- 支持通过 SMS 控制泵功能
- 需要电池优化豁免以保证后台正常运行
