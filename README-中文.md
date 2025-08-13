# ModernCppStarter

# 现代 C++ 项目模板（ModernCppStarter）

搭建一个新的 C++ 项目通常需要大量的准备工作和样板代码，对于带有测试、可执行文件和持续集成的现代 C++ 项目来说更是如此。这个模板是从许多先前项目中总结经验的成果，旨在减少搭建现代 C++ 项目所需的工作量。

## 特性



*   [现代 CMake 实践](https://pabloariasal.github.io/2018/02/19/its-time-to-do-cmake-right/)

*   适用于单头文件库和任何规模的项目

*   库代码和可执行代码清晰分离

*   集成测试套件

*   通过[GitHub Actions](https://help.github.com/en/actions/)实现持续集成

*   通过[codecov](https://codecov.io)实现代码覆盖率分析

*   通过[Format.cmake](https://github.com/TheLartians/Format.cmake)，利用[clang-format](https://clang.llvm.org/docs/ClangFormat.html)和[cmake-format](https://github.com/cheshirekow/cmake_format)强制代码格式化

*   通过[CPM.cmake](https://github.com/TheLartians/CPM.cmake)实现可重现的依赖管理

*   可安装的目标，通过[PackageProject.cmake](https://github.com/TheLartians/PackageProject.cmake)自动生成版本信息和头文件

*   利用[Doxygen](https://www.doxygen.nl)和[GitHub Pages](https://pages.github.com)自动生成[文档](https://thelartians.github.io/ModernCppStarter)并部署

*   支持[ sanitizer 工具及更多](#additional-tools)

## 用法

### 根据需求调整模板



*   将此仓库用作[模板](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-repository-from-a-template)。

*   在相关的 CMakeLists.txt 中，将所有 "Greeter" 替换为你的项目名称


    *   大小写很重要：`Greeter`表示项目名称，而`greeter`用于文件名。
    
    *   记住将`include/greeter`目录重命名为你的项目的小写名称，并相应地更新所有相关的`#include`。

*   用你自己的源文件替换现有源文件

*   对于仅头文件库：参见[CMakeLists.txt](CMakeLists.txt)中的注释

*   将[你的项目的 codecov 令牌](https://docs.codecov.io/docs/quick-start)添加到项目的 github 密钥中，命名为`CODECOV_TOKEN`

*   开始愉快地编码吧！

最后，你可以删除任何未使用的文件，例如独立目录或与你的项目无关的 github 工作流文件。可以随意将许可证替换为适合你项目的许可证。

为了清晰地分离库和子项目代码，外部的`CMakeList.txt`只定义库本身，而测试和其他子项目则在它们自己的目录中独立存在。在开发过程中，通常[一次性构建所有子项目](#build-everything-at-once)会很方便。

### 构建并运行独立目标

使用以下命令构建并运行可执行目标。



```
cmake -S standalone -B build/standalone

cmake --build build/standalone

./build/standalone/Greeter --help
```

### 构建并运行测试套件

从项目的根目录使用以下命令运行测试套件。



```
cmake -S test -B build/test

cmake --build build/test

CTEST\_OUTPUT\_ON\_FAILURE=1 cmake --build build/test --target test

\# 或者直接调用可执行文件：

./build/test/GreeterTests
```

要收集代码覆盖率信息，请使用`-DENABLE_TEST_COVERAGE=1`选项运行 CMake。

### 运行 clang-format

从项目的根目录使用以下命令检查并修复 C++ 和 CMake 源代码样式。这需要在当前系统上安装\_clang-format\_、*cmake-format\_和\_pyyaml*。



```
cmake -S test -B build/test

\# 查看更改

cmake --build build/test --target format

\# 应用更改

cmake --build build/test --target fix-format
```

有关详细信息，请参见[Format.cmake](https://github.com/TheLartians/Format.cmake)。这些依赖项可以使用 pip 轻松安装。



```
pip install clang-format==14.0.6 cmake\_format==0.6.11 pyyaml
```

### 构建文档

每当创建[GitHub Release](https://help.github.com/en/github/administering-a-repository/managing-releases-in-a-repository)时，文档都会自动构建并[发布](https://thelartians.github.io/ModernCppStarter)。要手动构建文档，请调用以下命令。



```
cmake -S documentation -B build/doc

cmake --build build/doc --target GenerateDocs

\# 查看文档

open build/doc/doxygen/html/index.html
```

要在本地构建文档，你需要在系统上安装 Doxygen、jinja2 和 Pygments。

### 一次性构建所有内容

该项目还包括一个`all`目录，允许同时构建所有目标。这在开发过程中很有用，因为它会向你的 IDE 暴露所有子项目，并避免库的冗余构建。



```
cmake -S all -B build

cmake --build build

\# 运行测试

./build/test/GreeterTests

\# 格式化代码

cmake --build build --target fix-format

\# 运行独立程序

./build/standalone/Greeter --help

\# 构建文档

cmake --build build --target GenerateDocs
```

### 其他工具

测试和独立子项目包含[tools.cmake](cmake/tools.cmake)文件，该文件用于通过 CMake 配置参数按需导入其他工具。目前支持以下工具。

#### sanitizers（消毒剂）

可以通过将 CMake 配置为`-DUSE_SANITIZER=<Address | Memory | MemoryWithOrigins | Undefined | Thread | Leak | 'Address;Undefined'>`来启用 sanitizers。

#### 静态分析器

可以通过设置`-DUSE_STATIC_ANALYZER=<clang-tidy | iwyu | cppcheck>`或在引号中设置这些的组合（用分号分隔）来启用静态分析器。默认情况下，分析器会自动查找配置文件，如`.clang-format`。可以通过设置`CLANG_TIDY_ARGS`、`IWYU_ARGS`或`CPPCHECK_ARGS`变量将其他参数传递给分析器。

#### Ccache

可以通过配置`-DUSE_CCACHE=<ON | OFF>`来启用 Ccache。

## 常见问题

> 我可以将其用于仅头文件库吗？

是的，但是你需要将库类型更改为`INTERFACE`库，如[CMakeLists.txt](CMakeLists.txt)中所述。参见[这里](https://github.com/TheLartians/StaticTypeInfo)了解一个基于该模板的仅头文件库示例。

> 我不需要独立目标 / 文档。如何删除它们？

只需删除独立 / 文档目录和相应的 github 工作流文件。

> 我可以同时构建独立程序和测试吗？/ 如何告诉我的 IDE 所有子项目？

为了保持模板的模块化，所有从库派生的子项目都已分离到它们自己的 CMake 模块中。这种方法使第三方项目可以轻松重用项目库代码。为了让 IDE 能够看到项目的全部范围，该模板包含`all`目录，该目录将为所有子项目创建一个单独的构建。使用此目录作为主要目录以获得最佳的 IDE 支持。

> 我看到你在 CMakeLists.txt 中使用
>
> `GLOB`
>
> 来添加源文件。这不是不好的做法吗？

GLOB 被认为不好，因为对源文件结构的任何更改[可能不会被](https://cmake.org/cmake/help/latest/command/file.html#filesystem)CMake 的构建器自动捕获，并且你需要在更改时手动调用 CMake。就我个人而言，我更喜欢`GLOB`解决方案，因为它简单，但你也可以改为显式列出源文件。

> 我想创建依赖于我的库的其他目标。我应该修改主 CMakeLists 以包含它们吗？

避免从库的 CMakeLists 中包含派生项目（尽管这在 C++ 世界中很常见），因为这实际上会反转依赖树并使构建系统难以理解。相反，创建一个新目录或带有 CMakeLists 的项目，将该库添加为依赖项（例如像[standalone](standalone/CMakeLists.txt)目录一样）。根据类型，将这些组件移动到单独的存储库中并引用库的特定提交或版本可能是有意义的。这样做的好处是各个库和组件可以独立改进和更新。

> 你建议使用 CPM.cmake 添加外部依赖项。这会迫使我的库的用户也使用 CPM.cmake 吗？

[CPM.cmake](https://github.com/TheLartians/CPM.cmake)对库用户应该是不可见的，因为它是一个自包含的 CMake 脚本。如果出现问题，用户始终可以通过定义 CMake 或环境变量[CPM\_USE\_LOCAL\_PACKAGES](https://github.com/cpm-cmake/CPM.cmake#options)来选择退出，这将用相应的`find_package`调用覆盖所有对`CPMAddPackage`的调用。这也应该允许用户使用他们喜欢的外部 C++ 依赖管理器（如 vcpkg 或 Conan）来使用该项目。

> 我可以离线配置和构建我的项目吗？

构建项目不需要互联网连接，但是当使用 CPM 时，缺失的依赖项会在配置时下载。为避免重复下载，强烈建议设置一个 CPM.cmake 缓存目录，例如：`export CPM_SOURCE_CACHE=$HOME/.cache/CPM`。这将启用浅克隆，并允许在缓存中已存在依赖项的情况下进行离线配置。

> 我可以使用 CPack 为我的项目创建包安装程序吗？

由于有很多可能的选项和配置，这还不在此模板的范围内。有关设置 CPack 安装程序的更多信息，请参见[CPack 文档](https://cmake.org/cmake/help/latest/module/CPack.html)。

> 这太复杂了，我只想玩一下 C++ 代码并测试一些库。

也许[MiniCppStarter](https://github.com/TheLartians/MiniCppStarter)适合你！

## 相关项目和替代方案



*   [ModernCppStarter & PVS-Studio 静态代码分析器](https://github.com/viva64/pvs-studio-cmake-examples/tree/master/modern-cpp-starter)：关于如何将 ModernCppStarter 与 PVS-Studio 静态代码分析器一起使用的官方说明。

*   [cpp-best-practices/gui\_starter\_template](https://github.com/cpp-best-practices/gui_starter_template/)：一个流行的 C++ 启动项目，创建于 2017 年。

*   [filipdutescu/modern-cpp-template](https://github.com/filipdutescu/modern-cpp-template)：一个最近的启动项目，采用更传统的 CMake 结构和依赖管理方法。

*   [vector-of-bool/pitchfork](https://github.com/vector-of-bool/pitchfork/)：Pitchfork 是一套 C++ 项目约定。

## 星级历史



![星级历史图表](https://api.star-history.com/svg?repos=TheLartians/ModernCppStarter,cpp-best-practices/gui_starter_template,filipdutescu/modern-cpp-template\&type=Date)

> （注：文档部分内容可能由 AI 生成）