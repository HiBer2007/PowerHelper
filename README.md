# PowerHelper — Markdown 文档阅读器（C++）

> HiBer2007 系列软件的独立帮助文档阅读器（GUI + CLI 双模式）。
> 发布协议：**LGPL-2.1**（见 `LICENSE`）。命名空间 `PowerHelper`，
> 可选 WebView2 渲染（缺失运行时自动回退 QTextBrowser）。

## 这是什么

三个组成部分（同一仓库）：

| 目录 | target | 说明 |
|------|--------|------|
| `core/` | `PowerHelperCore` | 阅读器核心（默认 **SHARED** DLL；`POWERHELPER_STANDALONE_ONLY=ON` 独立模式 STATIC）：`MarkdownRenderer`（cmark-gfm 渲染）、`MarkdownViewer`（WebView2 网页视图，缺失运行时回退 QTextBrowser）、`scanDocGroup`（文档组扫描） |
| `bridge/` | **`PowerHelperBridgeLib`** | **集成依赖库**（STATIC，`PowerHelper::Bridge`）：定位外壳 EXE / 拉起阅读器 / 默认文档目录 / 目标分类。宿主（主程序/GUIWorker/编辑器）经 **NeoCore 依赖链**获得本库（NeoCore 链 PowerHelperBridgeLib） |
| `app/` | `PowerHelper` | 外壳 EXE（控制台子系统：GUI 阅读器 + CLI 模式 stdout 原生连接控制台） |

**依赖**：Qt6（Core/Widgets）、cmark-gfm、webview2、spdlog（vcpkg）；
`CrashTrackerHandleLib`（HiBerCTM 崩溃捕获）与 `CommonLoggerCPP`（CLogger）
为 git submodule（独立构建自动引入，宿主已提供 target 时跳过）。

## 目录结构

```
PowerHelper/
├── CMakeLists.txt            # 自包含: project + option(STANDALONE) + find_package + 守卫 + 三 target + 版本资源
├── vcpkg.json                # cmark-gfm + spdlog + webview2
├── LICENSE                   # LGPL-2.1
├── README.md
├── PR.ico                    # 版本资源图标
├── resources/version.rc.in   # VERSIONINFO 模板 (ph_add_version_info)
├── .gitmodules               # CrashTrackerHandleLib + CommonLoggerCPP
├── CrashTrackerHandleLib/    # git submodule (HiBerCTM)
├── CommonLoggerCPP/          # git submodule (CLogger)
├── core/ (include/ + src/)   # PowerHelperCore
├── bridge/ (include/ + src/) # PowerHelperBridgeLib (PowerHelper::Bridge)
├── app/                      # PowerHelper EXE (main/cli/reader_window)
└── test/                     # ph_rendertest (EXCLUDE_FROM_ALL) + 样例 md
```

## 快速构建（Debug）

```powershell
# 需先 call vcvars64.bat（MSVC 环境）; clone 用 --recursive 或先 submodule update --init
call "C:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools\VC\Auxiliary\Build\vcvars64.bat"
cmake -B build -S . `
    -DCMAKE_TOOLCHAIN_FILE=H:/vcpkg/scripts/buildsystems/vcpkg.cmake `
    -DCMAKE_PREFIX_PATH=H:/Qt/6.11.1/msvc2022_64
cmake --build build --config Debug
```

常规模式产物：`PowerHelperCore.dll` + `PowerHelper.exe`（POST_BUILD 自动部署
Core DLL + cmark-gfm DLL + windeployqt）。静态单文件模式：
`-DPOWERHELPER_STANDALONE_ONLY=ON`（core 切 STATIC，配合静态 Qt 与
x64-windows-static triplet）。

## 集成（CMake）——依赖关系说明

```cmake
# 宿主 (如 NeoServerUpdateModpack) 的 NeoCore:
target_link_libraries(NeoCore PUBLIC PowerHelperBridgeLib)   # NeoCore 依赖 BridgeLib

# 宿主内使用桥接的模块 (主程序/GUIWorker/编辑器) include:
#include <powerhelper_bridge.h>
PowerHelper::Bridge::launchReader(PowerHelper::Bridge::defaultDocsDir());
```

**注意依赖方向**：`NeoCore → PowerHelperBridgeLib → Qt（无领域依赖）`；
PowerHelper 仓库内的 `PowerHelper` EXE 依赖 `CrashTrackerHandleLib` 与
`CommonLoggerCPP`，**不依赖 NeoCore**（CLogger 直接来自 CommonLoggerCPP）。

## 公共 API（逐字摘自头文件）

### PowerHelperCore

**markdown_renderer.h**（`namespace PowerHelper`，`PH_API`）：

| 符号 | 说明 |
|------|------|
| `struct TocEntry { int level; QString text; }` | 目录条目 |
| `QString renderToHtml(const QString& markdown)` | Markdown → HTML（表格/围栏/任务列表/删除线） |
| `QString renderToTerminal(const QString& markdown)` | Markdown → 终端纯文本（ANSI 粗体、框线 U+2500 表格） |
| `void renderToDocument(QTextDocument* doc, const QString& markdown, bool darkMode = false)` | 渲染进 QTextDocument（回退视图用） |
| `QVector<TocEntry> extractToc(const QString& markdown)` | 提取目录（标题行 → level/text） |
| `int displayWidth(const QString& text)` | 终端显示宽度（宽字符计 2） |
| `QString expandTabs(const QString& text, int tabWidth = 4)` | 制表符展开 |
| `QString anchorName(int index)` | 目录锚点名（文档顺序） |

**markdown_viewer.h**（`class PH_API MarkdownViewer : public QWidget`）：

| 符号 | 说明 |
|------|------|
| `explicit MarkdownViewer(QWidget* parent = nullptr)` | 构造 |
| `void setMarkdown(const QString& markdown)` / `void loadFile(const QString& path)` | 设置内容 / 加载文件（含图片链接解析） |
| `QVector<TocEntry> toc() const` / `void scrollToHeading(int index)` / `void scrollToHeadingText(const QString& text)` | 目录与跳转 |
| `bool usingWebView() const` | WebView2 是否就绪（false = 回退 QTextBrowser） |
| `signals: void tocChanged(); void openFileRequested(const QString& absPath, const QString& anchor);` | 目录变化 / 文件打开请求（宿主接文件路由） |

**doc_group.h**：`struct DocFileInfo { QString relPath; QString absPath; QString title; QVector<TocEntry> toc; }` + `QVector<DocFileInfo> scanDocGroup(const QString& dir)`（相对路径正斜杠、标题 = 首个一级标题或文件名）。

### PowerHelperBridgeLib（`namespace PowerHelper::Bridge`）

| 符号 | 说明 |
|------|------|
| `QString findPowerHelperExe()` | 定位外壳 EXE（当前进程 exe 同目录 PowerHelper.exe） |
| `bool launchReader(const QString& target, const QStringList& extraArgs = QStringList())` | 拉起独立阅读器（文件或目录），成功返回 true |
| `QString defaultDocsDir()` | 默认文档组目录 = 当前 exe 目录/docs |
| `enum class TargetKind { File, Dir, Unknown }; TargetKind classifyTarget(const QString& path)` | 目标类型：目录 → 文档组，.md → 单文档 |

### PowerHelper EXE（命令行）

| 参数 | 行为 |
|------|------|
| 无参数 | GUI 窗口（文档组/文件），退出码 0 |
| `<file|dir>` | 打开指定文件（含 .trace 文本）或目录文档组 |
| `--anchor <text>` | 打开后滚动到指定标题（配合文件参数，任意位置可解析） |
| `render/toc/group` | CLI 渲染命令（stdout 输出，`--cli` 崩溃钩子模式） |
| 未知参数且非文件 | exit 2（不误开 GUI） |

## 注意事项

- **WebView2 回退**：系统缺失 WebView2 运行时 → `usingWebView()==false`，
  `MarkdownViewer` 自动回退 QTextBrowser（renderToDocument + anchorName 跳转），不崩溃。
- **source 布局陷阱**：`MarkdownViewer` 类成员变更后 EXE 与 core DLL **必须双方重建**
  （对象尺寸失配 → 关闭期崩溃，见主仓库 AGENTS 布局失配守则）。
- **clone 须知**：本仓库含两个依赖 submodule，必须 `git clone --recursive` 或
  `git submodule update --init --recursive`。
- **source 纯 ASCII 约束**：源码不写中文字面量（统一 `\uXXXX` 转义）。

## 在 HiBer2007 主工程中的使用

主工程（NeoServerUpdateModpack）以 **git submodule** 引用本仓库
（`modules/PowerHelper`）：主程序 done_page 警告/失败时显示「打开帮助文档」按钮、
编辑器「帮助 → 帮助文档」菜单，均经 **NeoCore → PowerHelperBridgeLib** 依赖链
调用 `PowerHelper::Bridge::launchReader(defaultDocsDir())` 拉起本仓库构建的
PowerHelper.exe（部署同目录）。

## 许可证

LGPL-2.1（GNU Lesser General Public License v2.1），见 `LICENSE`。