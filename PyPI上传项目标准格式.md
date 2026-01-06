# PyPI上传项目标准格式指南

本指南详细说明了上传到PyPI的Python项目应遵循的标准格式，包括项目结构、必需文件及其编写规范。

## 项目标准结构

一个标准的Python包项目应具有以下目录结构：

```
your-project/
├── src/                    # 源代码目录
│   └── your_package/       # 主包目录
│       ├── __init__.py     # 包初始化文件
│       ├── module1.py      # 模块文件
│       ├── module2.py      # 模块文件
│       └── subpackage/     # 子包（可选）
│           ├── __init__.py
│           └── module3.py
├── tests/                  # 测试目录（可选但推荐）
│   ├── __init__.py
│   ├── test_module1.py
│   └── test_module2.py
├── docs/                   # 文档目录（可选但推荐）
│   └── ...
├── pyproject.toml          # 项目配置文件（必需）
├── README.md               # 项目说明（必需）
├── LICENSE                 # 许可证文件（必需）
├── CHANGELOG.md            # 更新日志（推荐）
├── MANIFEST.in             # 包含额外文件（可选）
├── .gitignore              # Git忽略文件（推荐）
└── .env.example            # 环境变量示例（如需要）
```

## 必需文件详解

### 1. pyproject.toml

这是现代Python包的核心配置文件，使用TOML格式。

#### 基本结构

```toml
[build-system]
requires = ["hatchling"]  # 或其他构建后端
build-backend = "hatchling.build"

[project]
name = "your-package-name"
version = "0.1.0"
description = "简短的包描述"
readme = "README.md"
license = {text = "MIT"}
requires-python = ">=3.8"
authors = [
    {name = "作者名", email = "author@example.com"},
]
maintainers = [
    {name = "维护者名", email = "maintainer@example.com"},
]
keywords = ["keyword1", "keyword2", "keyword3"]
classifiers = [
    "Development Status :: 3 - Alpha",
    "Intended Audience :: Developers",
    "License :: OSI Approved :: MIT License",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.8",
    "Programming Language :: Python :: 3.9",
    "Programming Language :: Python :: 3.10",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",
]
dependencies = [
    "dependency1>=1.0.0",
    "dependency2>=2.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=6.0",
    "black",
    "isort",
    "flake8",
]
docs = [
    "sphinx",
    "sphinx-rtd-theme",
]

[project.urls]
Homepage = "https://github.com/yourusername/your-package"
Documentation = "https://your-package.readthedocs.io/"
Repository = "https://github.com/yourusername/your-package.git"
"Bug Tracker" = "https://github.com/yourusername/your-package/issues"

[project.scripts]
your-command = "your_package.module:function_name"

[tool.hatch.build.targets.wheel]
packages = ["src/your_package"]
```

#### 字段说明

- **[build-system]**: 指定构建系统，通常使用hatchling
- **[project]**: 包的基本信息
  - `name`: 包名（必须唯一，只能包含小写字母、数字、连字符和下划线）
  - `version`: 版本号（遵循语义化版本控制）
  - `description`: 简短描述
  - `readme`: README文件路径
  - `license`: 许可证信息
  - `requires-python`: 最低Python版本要求
  - `authors`: 作者信息
  - `keywords`: 关键词列表
  - `classifiers`: PyPI分类器
  - `dependencies`: 运行时依赖
- **[project.optional-dependencies]**: 可选依赖组
- **[project.urls]**: 相关链接
- **[project.scripts]**: 命令行工具入口点

### 2. README.md

项目说明文件，使用Markdown格式。

#### 基本结构

```markdown
# 项目名称

简短的项目描述，一句话说明项目的主要功能。

## 功能特性

- 功能特性1
- 功能特性2
- 功能特性3

## 安装

### 使用pip安装

```bash
pip install your-package-name
```

### 使用uvx安装（推荐）

```bash
uvx your-package-name
```

## 快速开始

简要的使用示例：

```python
from your_package import function_name

# 示例代码
result = function_name()
print(result)
```

## 使用方法

详细的使用说明和API文档。

### API参考

#### 函数名

函数描述。

**参数:**
- `param1` (类型): 参数描述
- `param2` (类型): 参数描述

**返回值:**
- 返回值类型: 返回值描述

**示例:**
```python
# 使用示例
```

## 配置

如果需要配置，说明配置方法：

```bash
# 环境变量配置
export YOUR_PACKAGE_VAR=value
```

或创建配置文件：

```bash
cp .env.example .env
# 编辑.env文件
```

## 开发

### 安装开发依赖

```bash
pip install -e ".[dev]"
```

### 运行测试

```bash
pytest
```

### 代码格式化

```bash
black src/
isort src/
```

## 贡献

欢迎贡献！请遵循以下步骤：

1. Fork 项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开Pull Request

## 许可证

本项目采用 [许可证名称] 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 更新日志

查看 [CHANGELOG.md](CHANGELOG.md) 了解版本更新详情。

## 相关链接

- [项目主页](链接)
- [文档](链接)
- [问题反馈](链接)
```

### 3. LICENSE

许可证文件，选择适合的开源许可证。

#### MIT许可证示例

```
MIT License

Copyright (c) [年份] [版权所有者姓名]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### 4. src/your_package/__init__.py

包的初始化文件，定义包的公共接口。

```python
"""
包的简短描述。

详细描述包的功能和用途。
"""

__version__ = "0.1.0"
__author__ = "作者名"
__email__ = "author@example.com"

# 导出主要函数和类
from .module1 import function1, Class1
from .module2 import function2

__all__ = [
    "function1",
    "Class1",
    "function2",
]
```

## 推荐文件详解

### 1. CHANGELOG.md

版本更新日志，记录每个版本的重要变更。

```markdown
# 更新日志

所有重要的项目变更都会记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
并且本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [未发布]

### 新增
- 新功能描述

### 变更
- 变更描述

### 修复
- 修复描述

## [0.1.0] - 2023-01-01

### 新增
- 初始版本
- 基本功能实现
```

### 2. MANIFEST.in

指定包含在分发包中的额外文件。

```
# 包含文档文件
include README.md
include CHANGELOG.md
include LICENSE
include *.txt
include *.yaml
include *.yml
include *.json

# 包含配置文件示例
recursive-include src/your_package/templates *
recursive-include src/your_package/static *

# 排除不需要的文件
global-exclude *.pyc
global-exclude *.pyo
global-exclude *.pyd
global-exclude __pycache__
global-exclude .git*
global-exclude .DS_Store
```

### 3. .gitignore

Git版本控制忽略文件。

```
# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]
*$py.class

# C extensions
*.so

# Distribution / packaging
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg
MANIFEST

# PyInstaller
*.manifest
*.spec

# Installer logs
pip-log.txt
pip-delete-this-directory.txt

# Unit test / coverage reports
htmlcov/
.tox/
.coverage
.coverage.*
.cache
nosetests.xml
coverage.xml
*.cover
.hypothesis/
.pytest_cache/

# Translations
*.mo
*.pot

# Django stuff:
*.log
local_settings.py
db.sqlite3

# Flask stuff:
instance/
.webassets-cache

# Scrapy stuff:
.scrapy

# Sphinx documentation
docs/_build/

# PyBuilder
target/

# Jupyter Notebook
.ipynb_checkpoints

# pyenv
.python-version

# celery beat schedule file
celerybeat-schedule

# SageMath parsed files
*.sage.py

# Environments
.env
.venv
env/
venv/
ENV/
env.bak/
venv.bak/

# Spyder project settings
.spyderproject
.spyproject

# Rope project settings
.ropeproject

# mkdocs documentation
/site

# mypy
.mypy_cache/
.dmypy.json
dmypy.json
```

## 包命名规范

1. **小写字母**：包名应全部使用小写字母
2. **连字符和下划线**：可以使用连字符(-)和下划线(_)，但推荐使用连字符
3. **唯一性**：确保包名在PyPI上是唯一的
4. **描述性**：包名应能描述包的功能
5. **避免冲突**：避免与知名包名相似

## 版本控制规范

遵循[语义化版本](https://semver.org/lang/zh-CN/)：

- **主版本号**：不兼容的API修改
- **次版本号**：向下兼容的功能性新增
- **修订号**：向下兼容的问题修正

示例：`1.2.3`

## 最佳实践

1. **使用src布局**：将源代码放在src目录下，避免导入问题
2. **明确的依赖**：在pyproject.toml中明确指定所有依赖
3. **测试覆盖**：提供全面的测试套件
4. **文档完整**：提供详细的文档和使用示例
5. **CI/CD**：设置自动化测试和发布流程
6. **类型提示**：使用类型提示提高代码可读性
7. **代码风格**：遵循PEP 8代码风格指南

## 检查清单

上传前请确认：

- [ ] 项目结构符合标准
- [ ] pyproject.toml包含所有必需字段
- [ ] README.md提供完整的使用说明
- [ ] LICENSE文件存在且有效
- [ ] 所有依赖已在pyproject.toml中声明
- [ ] 版本号遵循语义化版本控制
- [ ] 包名在PyPI上是唯一的
- [ ] 代码符合PEP 8规范
- [ ] 提供了测试用例
- [ ] 构建和安装测试通过

遵循本指南，您的Python项目将符合PyPI上传标准，便于用户安装和使用。