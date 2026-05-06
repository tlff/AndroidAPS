# AndroidAPS 开发环境配置指南

本文档详细说明了如何配置 AndroidAPS 项目的完整开发环境。

## 📋 系统要求

- **操作系统**: Windows 11
- **Java 版本**: JDK 21
- **Android SDK**: 最低需要 API 31 (Android 12) 及以上
- **IDE**: VSCode (推荐配置)
- **Git**: 已安装

## 🔧 环境变量配置

### 1. Java 21 环境变量配置

假设你的 Java 安装路径为：`C:\Users\96101\.jdks\ms-21.0.10`

#### 配置步骤：

1. **打开系统环境变量设置**：
   - 按 `Win + R`，输入 `sysdm.cpl`，回车
   - 点击"高级"选项卡 → "环境变量"按钮

2. **设置 JAVA_HOME 系统变量**：
   - 在"系统变量"区域，点击"新建"
   - **变量名**：`JAVA_HOME`
   - **变量值**：`C:\Users\96101\.jdks\ms-21.0.10`
   - 点击"确定"

3. **更新 PATH 系统变量**：
   - 在"系统变量"区域，找到 `Path` 变量，点击"编辑"
   - 点击"新建"，添加：
     ```
     %JAVA_HOME%\bin
     ```
   - 将这一项移到 PATH 列表的顶部
   - 点击所有"确定"保存

4. **验证配置**：
   打开命令提示符（cmd），运行：
   ```cmd
   java -version
   ```
   应该显示类似：`openjdk version 21.x.x`

### 2. Android SDK 环境变量配置

假设你的 Android SDK 安装路径为：`E:\androidSDK`

#### 配置步骤：

1. **设置 ANDROID_HOME 系统变量**：
   - 在"系统变量"区域，点击"新建"
   - **变量名**：`ANDROID_HOME`
   - **变量值**：`E:\androidSDK`
   - 点击"确定"

2. **更新 PATH 系统变量**：
   - 在"系统变量"区域，找到 `Path` 变量，点击"编辑"
   - 点击"新建"，依次添加以下几行（按顺序）：
     ```
     %ANDROID_HOME%\platform-tools
     %ANDROID_HOME%\tools
     %ANDROID_HOME%\tools\bin
     ```
   - 将这些项目移到 PATH 列表的顶部
   - 点击所有"确定"保存

3. **验证配置**：
   打开命令提示符（cmd），运行：
   ```cmd
   adb version
   ```
   应该显示 ADB 版本信息

## 🖥️ VSCode 配置

### 必需的 VSCode 扩展

在 VSCode 中（`Ctrl+Shift+X` 打开扩展面板）安装以下扩展：

#### 核心开发扩展：
- **Extension Pack for Java** (`vscjava.vscode-java-pack`)
  - 包含：Language Support for Java, Debugger for Java, Java Test Runner 等
- **Android** (`vscjava.vscode-android`)
  - 提供 Android 项目支持、调试等功能
- **Gradle for Java** (`richardwillis.vscode-gradle`)
  - Gradle 项目支持和构建工具集成
- **Kotlin** (`fwcd.kotlin`)
  - Kotlin 语言支持（项目主要使用 Kotlin）

#### 推荐扩展：
- **ktlint** (`luanpotter.ktlint`) - 代码格式化工具
- **GitLens** (`eamodio.gitlens`) - Git 功能增强
- **Material Icon Theme** (`PKief.material-icon-theme`) - 文件图标美化

### VSCode 项目配置文件

项目已包含以下配置文件（位于 `.vscode/` 目录）：

#### 1. `settings.json` - VSCode 设置

```json
{
  // Java 配置
  "java.configuration.runtimes": [
    {
      "name": "JavaSE-21",
      "path": "C:\\Users\\96101\\.jdks\\ms-21.0.10",
      "default": true
    }
  ],

  // Android SDK 路径
  "android.sdk.path": "E:\\androidSDK",

  // Gradle 配置
  "java.import.gradle.wrapper.enabled": true,
  "java.gradle.animation.enabled": false,
  "java.format.enabled": true,

  // Kotlin 配置
  "kotlin.compiler.jvmTarget": "21",
  "kotlin.languageServer.enabled": true,

  // 编辑器配置
  "java.saveActions.organizeImports": true,
  "editor.formatOnSave": true,

  // 文件关联
  "files.associations": {
    "*.gradle.kts": "groovy",
    "*.kt": "kotlin",
    "*.kts": "kotlin"
  }
}
```

#### 2. `launch.json` - 调试配置

包含以下调试配置：
- Debug Android App (Attach) - 附加调试
- Launch on Device - 在设备上启动
- Debug Unit Tests - 单元测试调试

#### 3. `tasks.json` - 构建任务

提供以下常用任务：
- `gradle: build` - 完整构建
- `gradle: assembleFullDebug` - 构建 Full Debug APK
- `gradle: test` - 运行单元测试
- `gradle: ktlintFormat` - 格式化代码
- `gradle: ktlintCheck` - 检查代码格式
- `adb: devices` - 列出连接的设备
- `adb: logcat` - 查看 Android 日志

## ✅ 配置验证

### 1. 快速验证脚本

项目根目录已提供验证脚本：

```cmd
check_env.bat
```

运行后会检查：
- ✓ JAVA_HOME 配置
- ✓ Java 版本
- ✓ ANDROID_HOME 配置
- ✓ Android SDK 工具
- ✓ ADB 命令
- ✓ Gradle 包装器
- ✓ Git 配置

### 2. 手动验证步骤

#### 验证 Java：
```cmd
java -version
```
应该显示：`openjdk version 21.x.x`

#### 验证 Android SDK：
```cmd
adb version
```
应该显示：`Android Debug Bridge version x.x.x`

#### 验证 Gradle：
```cmd
gradlew.bat --version
```
应该显示 Gradle 版本信息

#### 验证 Git：
```cmd
git --version
```
应该显示：`git version 2.x.x`

## 🚀 完成配置后的使用

### 构建项目
```cmd
gradlew.bat build
```

### 构建特定变体
```cmd
gradlew.bat assembleFullDebug          # 完整版
gradlew.bat assemblePumpcontrolDebug    # 泵控制版
gradlew.bat assembleAapsclientDebug     # 客户端版
```

### 运行测试
```cmd
gradlew.bat testFullDebugUnitTest
```

### 安装到设备
```cmd
gradlew.bat installFullDebug
```

### 代码格式化
```cmd
gradlew.bat ktlintFormat
```

### 清理构建
```cmd
gradlew.bat clean
```

## 🔍 常见问题解决

### 问题 1：ADB 命令找不到

**症状**：运行 `adb version` 提示 "不是内部或外部命令"

**解决**：
1. 检查 `ANDROID_HOME` 环境变量是否正确设置
2. 检查 `Path` 中是否包含 `%ANDROID_HOME%\platform-tools`
3. 重启命令提示符或 VSCode 让环境变量生效

### 问题 2：Gradle 构建失败

**症状**：构建过程中出现 Java 相关错误

**解决**：
1. 确认 `JAVA_HOME` 指向 JDK 21
2. 检查 `Path` 中 `%JAVA_HOME%\bin` 位置是否正确
3. 确认 Java 版本确实是 21：`java -version`

### 问题 3：VSCode 无法识别 Java 项目

**症状**：Java 文件没有语法高亮或代码补全

**解决**：
1. 确认已安装 "Extension Pack for Java" 扩展
2. 重启 VSCode：`Ctrl+Shift+P` → "Developer: Reload Window"
3. 检查 `.vscode/settings.json` 中的 Java 路径配置

### 问题 4：Git 无法使用

**症状**：项目构建时提示 "GIT system is not available"

**解决**：
1. `Windows 上需要以管理员身份运行 IDE`
2. 检查 Git 是否在系统 PATH 中：`git --version`
3. 如果不在 PATH 中，将 Git 安装路径添加到系统环境变量

## 📚 参考资料

- **项目文档**: `CLAUDE.md` - 详细的项目架构和开发指南
- **Android 官方文档**: https://developer.android.com/
- **VSCode 官方文档**: https://code.visualstudio.com/docs
- **Gradle 官方文档**: https://docs.gradle.org/

## 🎯 配置检查清单

完成配置后，请确保以下各项都已完成：

- [ ] JDK 21 已安装
- [ ] `JAVA_HOME` 环境变量已设置
- [ ] `JAVA_HOME\bin` 已添加到 PATH
- [ ] Android SDK 已安装
- [ ] `ANDROID_HOME` 环境变量已设置
- [ ] Android 工具路径已添加到 PATH
- [ ] VSCode 必需扩展已安装
- [ ] 运行 `check_env.bat` 全部通过
- [ ] 能够运行 `gradlew.bat build` 成功
- [ ] ADB 命令正常工作
- [ ] Git 命令正常工作

## 🆘 获取帮助

如果配置过程中遇到问题：

1. 运行 `check_env.bat` 查看详细的环境状态
2. 检查本文档的"常见问题解决"部分
3. 查看项目的 `CONTRIBUTING.md` 了解开发规范
4. 参考 `CLAUDE.md` 了解项目架构和构建命令

---

**配置完成后，你就可以开始 AndroidAPS 项目的开发了！记住在 master 分支构建时不允许有未提交的更改，建议创建开发分支进行工作。**
