# PyPI包上传全流程教程

本教程将详细介绍如何将Python包上传到PyPI（Python Package Index）仓库。

## 前置准备

### 1. 安装必要的工具

```bash
# 安装构建工具
pip install build

# 安装上传工具
pip install twine

# 安装uvx（可选，用于测试安装）
pip install uv
```

### 2. 注册PyPI账号

1. 访问 [PyPI官网](https://pypi.org/)
2. 点击右上角的"Register"注册账号
3. 验证邮箱并完成账号设置

### 3. 获取API令牌

1. 登录PyPI账号
2. 进入"Account settings"页面
3. 找到"API tokens"部分
4. 点击"Add API token"
5. 输入令牌名称（如"project-upload"）
6. 选择权限范围（通常选择"Entire account"）
7. 复制生成的令牌（**注意：令牌只显示一次，请妥善保存**）

## 项目准备

### 1. 项目结构

确保您的项目结构符合Python包标准：

```
your-project/
├── src/
│   └── your_package/
│       ├── __init__.py
│       └── module.py
├── pyproject.toml
├── README.md
├── LICENSE
└── .gitignore
```

### 2. 创建pyproject.toml文件

这是现代Python包的核心配置文件，包含包的元数据和构建配置。

### 3. 编写README.md

提供项目说明、安装和使用指南。

### 4. 添加许可证文件

选择合适的开源许可证，如MIT、Apache 2.0等。

## 构建包

### 1. 清理旧的构建文件

```bash
rm -rf dist/ build/ *.egg-info/
```

### 2. 构建分发包

```bash
python -m build
```

这将创建两种类型的分发包：
- 源码分发包（.tar.gz）
- 二进制分发包（.whl）

构建完成后，`dist/`目录将包含这些文件。

## 测试包

### 1. 本地测试安装

```bash
pip install dist/your-package-name-version-py3-none-any.whl
```

### 2. 使用uvx测试（推荐）

```bash
uvx --from /path/to/dist your-package-name
```

## 上传到PyPI

### 1. 上传到TestPyPI（推荐先测试）

```bash
# 安装TestPyPI特定的twine
pip install twine

# 上传到TestPyPI
python -m twine upload --repository testpypi dist/*
```

### 2. 从TestPyPI测试安装

```bash
pip install --index-url https://test.pypi.org/simple/ your-package-name
```

### 3. 上传到正式PyPI

```bash
# 方法1：使用交互式输入令牌
python -m twine upload dist/*

# 方法2：使用环境变量（推荐）
export TWINE_PASSWORD=pypi-xxxxxx  # 您的API令牌
python -m twine upload dist/*
```

## 上传后验证

### 1. 检查PyPI页面

访问 [PyPI](https://pypi.org/) 并搜索您的包名，确认包已成功上传。

### 2. 测试安装

```bash
# 创建新的虚拟环境测试
python -m venv test_env
source test_env/bin/activate  # Windows: test_env\Scripts\activate

# 安装并测试
pip install your-package-name
your-package-name --help
```

### 3. 使用uvx测试

```bash
uvx your-package-name
```

## 常见问题与解决方案

### 1. 包名已存在

**问题**：上传时提示包名已存在
**解决**：选择一个唯一的包名，可以在pyproject.toml中修改

### 2. 版本号冲突

**问题**：上传时提示版本已存在
**解决**：在pyproject.toml中增加版本号（遵循语义化版本控制）

### 3. 认证失败

**问题**：403 Forbidden错误
**解决**：
- 检查API令牌是否正确
- 确认令牌权限范围
- 尝试重新生成令牌

### 4. 文件名重用

**问题**：上传时提示文件已存在
**解决**：增加版本号，PyPI不允许同一版本的文件重复上传

### 5. 元数据验证失败

**问题**：包的元数据不符合PyPI要求
**解决**：
- 检查pyproject.toml中的必填字段
- 确保README.md存在
- 添加有效的许可证

## 高级技巧

### 1. 自动化上传

使用GitHub Actions等CI/CD工具自动化上传流程：

```yaml
name: Publish to PyPI

on:
  release:
    types: [published]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python
      uses: actions/setup-python@v2
      with:
        python-version: '3.x'
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install build twine
    - name: Build package
      run: python -m build
    - name: Publish to PyPI
      env:
        TWINE_USERNAME: __token__
        TWINE_PASSWORD: ${{ secrets.PYPI_API_TOKEN }}
      run: |
        twine upload dist/*
```

### 2. 版本管理

使用语义化版本控制（SemVer）：
- 主版本号：不兼容的API修改
- 次版本号：向下兼容的功能性新增
- 修订号：向下兼容的问题修正

### 3. 文档和示例

- 提供详细的README.md
- 包含使用示例
- 添加API文档链接

## 总结

上传Python包到PyPI的主要步骤：

1. 准备项目结构和配置文件
2. 构建分发包
3. 测试包的安装和运行
4. 上传到PyPI
5. 验证上传结果

遵循本教程，您应该能够成功地将Python包上传到PyPI，使其可以被全球Python开发者使用。