# Pull Request: macOS兼容性支持

## 概述 / Summary
为Teaching Material Download Manager添加完整的macOS支持，同时保持Windows兼容性。

Added full macOS support for Teaching Material Download Manager while maintaining Windows compatibility.

## 改动类型 / Change Type
- [x] 🎨 功能增强 / Feature Enhancement
- [x] 🐛 Bug修复 / Bug Fix
- [x] 📝 文档更新 / Documentation Update
- [x] ♻️ 代码重构 / Code Refactoring

## 详细改动 / Detailed Changes

### 1. 跨平台兼容性改进
#### UI.py
- **移除Windows依赖**: 将`winreg`模块改为条件导入，仅在Windows系统上使用
- **路径处理**: 所有路径使用`os.sep`和`os.path.join()`替代硬编码的`\\`
- **系统主题检测**: 
  - Windows: 继续使用注册表
  - macOS: 使用`darkdetect`库检测系统暗黑模式
  - 其他系统: 默认亮色模式
- **打开文件夹功能**:
  - Windows: `os.startfile()`
  - macOS: `os.system('open')`
  - Linux: `os.system('xdg-open')`

### 2. 下载功能适配
#### DOWNLOAD_FUNC.py
- **IDM下载器处理**:
  - Windows: 正常调用IDM
  - macOS: 自动回退到内置下载并提示用户
- **路径分隔符**: 使用`os.sep`替代硬编码的`\\`

### 3. 用户体验优化
- **默认下载路径**: macOS使用`~/Downloads/`作为默认路径
- **路径验证失败处理**: 提供友好的对话框，允许用户选择使用默认路径或选择其他路径
- **IDM选项提示**: 在macOS上选择IDM时自动提示不支持并切换到内置下载

### 4. 新增文件
- `start_mac.sh`: macOS快速启动脚本
- `README_macOS.md`: macOS版本使用说明

## 测试情况 / Testing
### macOS (已测试)
- ✅ Python 3.13 + macOS Sonoma
- ✅ 虚拟环境创建和依赖安装
- ✅ GUI正常显示和操作
- ✅ 内置下载功能正常
- ✅ 路径选择和验证
- ✅ 暗黑模式自动适配

### Windows (需要测试)
- ⏳ 需要在Windows系统上验证兼容性未被破坏
- ⏳ IDM功能是否正常
- ⏳ 注册表读取是否正常

## 兼容性 / Compatibility
- **Python版本**: 3.7+
- **操作系统**: 
  - Windows 7/8/10/11
  - macOS 10.14+ (Mojave及以上)
  - Linux (基本支持)

## 依赖变更 / Dependencies
新增可选依赖（仅macOS需要）:
- `darkdetect`: 用于检测macOS系统暗黑模式

## 代码示例 / Code Example
```python
# 跨平台路径处理
if sys.platform == 'win32':
    os.startfile(path)
elif sys.platform == 'darwin':
    os.system(f'open "{path}"')
else:
    os.system(f'xdg-open "{path}"')

# 条件导入Windows模块
if sys.platform == 'win32':
    import winreg
```

## 截图 / Screenshots
(如需要可以添加macOS运行截图)

## 注意事项 / Notes
1. 所有改动都使用`sys.platform`进行平台检测，确保不影响原有Windows功能
2. IDM功能在macOS上会自动降级到内置下载
3. 建议在合并前在Windows环境下进行完整测试

## 相关Issue / Related Issues
- 可能解决了用户提出的macOS支持需求

## 贡献者 / Contributors
- 修改和测试: @jasonair
- 原作者: @RicardoJackMC

---

## 给原作者的话

尊敬的RicardoJackMC：

您好！我是一名macOS用户，非常喜欢您开发的教材下载管理器。为了让更多macOS用户也能使用这个优秀的工具，我对代码进行了跨平台兼容性改造。

所有的修改都遵循了以下原则：
1. **不破坏原有功能**: 使用平台检测确保Windows功能完全不受影响
2. **最小化改动**: 只修改必要的部分
3. **保持代码风格**: 遵循您原有的代码风格和结构

希望这些改动能对项目有所帮助。如果您有任何问题或需要调整的地方，我很乐意配合修改。

感谢您开发这个实用的工具！

Best regards!
