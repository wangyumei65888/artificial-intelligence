# MCP Playwright 环境安装手册

## 前置要求

- Python 3.7 或更高版本
- 网络连接（用于下载依赖包和浏览器）

## 安装步骤

### 1. 检查 Python 安装

首先确认系统已安装 Python：

```bash
python --version
```

或

```bash
python3 --version
```

确保 Python 版本为 3.7 或更高。

### 2. 安装 Playwright Python 客户端库

使用 pip 安装 Playwright：

```bash
pip install playwright
```

或

```bash
pip3 install playwright
```

### 3. 安装 Playwright 浏览器

安装 Playwright 支持的浏览器（Chromium、Firefox、WebKit）：

```bash
playwright install
```

如果需要安装特定浏览器，可以使用：

```bash
playwright install chromium
playwright install firefox
playwright install webkit
```

### 4. 验证安装

检查 Playwright 是否正确安装：

```bash
playwright --version
```

如果显示版本号，说明安装成功。

## MCP 服务器配置

### 启动 MCP Playwright 服务器

在 Trae IDE 中，MCP Playwright 服务器会自动配置。确保在 IDE 设置中启用了 MCP Playwright 插件。

## 基本使用示例

### 示例 1：导航到网页

```python
# 使用 MCP Playwright 导航到网页
# 命令：mcp_playwright_playwright_navigate
# 参数：
#   - url: 目标网址
#   - headless: 是否无头模式（false 显示浏览器窗口）
```

### 示例 2：获取页面文本

```python
# 获取页面的可见文本内容
# 命令：mcp_playwright_playwright_get_visible_text
```

### 示例 3：页面截图

```python
# 对当前页面进行截图
# 命令：mcp_playwright_playwright_screenshot
# 参数：
#   - name: 截图名称
#   - fullPage: 是否截取整个页面
```

### 示例 4：填写表单

```python
# 在输入框中填写内容
# 命令：mcp_playwright_playwright_fill
# 参数：
#   - selector: CSS 选择器
#   - value: 要填写的值
```

### 示例 5：点击元素

```python
# 点击页面元素
# 命令：mcp_playwright_playwright_click
# 参数：
#   - selector: CSS 选择器
```

### 示例 6：执行 JavaScript

```python
# 在页面中执行自定义 JavaScript 代码
# 命令：mcp_playwright_playwright_evaluate
# 参数：
#   - script: JavaScript 代码
```

### 示例 7：关闭浏览器

```python
# 关闭浏览器并释放资源
# 命令：mcp_playwright_playwright_close
```

## 常见问题

### 问题 1：pip 安装失败

**解决方案**：
- 升级 pip：`python -m pip install --upgrade pip`
- 使用国内镜像源：`pip install playwright -i https://pypi.tuna.tsinghua.edu.cn/simple`

### 问题 2：浏览器下载失败

**解决方案**：
- 检查网络连接
- 使用代理或镜像源
- 手动下载浏览器并配置环境变量

### 问题 3：选择器定位失败

**解决方案**：
- 使用浏览器开发者工具检查元素
- 尝试不同的选择器策略（ID、class、XPath 等）
- 使用 JavaScript 评估作为备选方案

## 进阶功能

### 1. 等待元素

```python
# 等待特定元素出现
# 可以使用 playwright_evaluate 实现等待逻辑
```

### 2. 处理弹窗和对话框

```python
# 使用 JavaScript 处理原生弹窗
# 或配置浏览器自动接受/拒绝弹窗
```

### 3. 文件上传

```python
# 使用 mcp_playwright_playwright_upload_file
# 参数：
#   - selector: 文件输入元素的选择器
#   - filePath: 要上传的文件路径
```

### 4. 网络请求拦截

```python
# 使用 mcp_playwright_playwright_expect_response
# 监听和验证网络请求
```

## 最佳实践

1. **使用无头模式**：在生产环境中使用 `headless: true` 提高性能
2. **合理设置超时**：为操作设置适当的超时时间
3. **错误处理**：使用 try-catch 处理可能的异常
4. **资源清理**：操作完成后及时关闭浏览器释放资源
5. **选择器优化**：使用稳定、唯一的选择器定位元素

## 参考资源

- [Playwright 官方文档](https://playwright.dev/python/)
- [Trae IDE MCP 文档](https://docs.trae.cn/ide/tutorial-mcp-playwright)
- [MCP 协议规范](https://modelcontextprotocol.io/)

## 版本信息

- Python: 3.7+
- Playwright: 最新版本
- MCP Playwright Server: 最新版本

---

**注意**：本手册基于实际安装和使用经验编写，适用于 Trae IDE 环境下的 MCP Playwright 配置。
