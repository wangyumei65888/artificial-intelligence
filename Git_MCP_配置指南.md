# Git MCP 服务器配置指南

## 配置文件位置

Trae IDE 的 MCP 配置文件位于：
```
C:\Users\PC\AppData\Roaming\Trae CN\User\mcp.json
```

## 当前配置状态

Git MCP 服务器已经添加到配置中，但需要更新仓库路径。

## 配置步骤

### 1. 打开配置文件

使用文本编辑器（如记事本、VS Code等）打开：
```
C:\Users\PC\AppData\Roaming\Trae CN\User\mcp.json
```

### 2. 找到 Git 配置项

在 `mcpServers` 对象中找到 `"Git"` 配置项。

### 3. 更新仓库路径

将 `"path/to/git/repo"` 替换为您的实际 Git 仓库路径。

**示例配置：**

```json
"Git": {
    "command": "uvx",
    "args": [
        "mcp-server-git",
        "--repository",
        "D:\\MCP"
    ],
    "env": {},
    "fromGalleryId": "modelcontextprotocol.servers_git"
}
```

### 4. 保存文件

保存配置文件后，需要重启 Trae IDE 使配置生效。

## 可用的 Git MCP 工具

配置完成后，您可以使用以下 Git 工具：

### 1. git_status
查看工作树状态
- `repo_path`: Git 仓库路径

### 2. git_diff_unstaged
查看未暂存的更改
- `repo_path`: Git 仓库路径
- `context_lines`: 显示的上下文行数（默认：3）

### 3. git_diff_staged
查看已暂存的更改
- `repo_path`: Git 仓库路径
- `context_lines`: 显示的上下文行数（默认：3）

### 4. git_diff
查看分支或提交之间的差异
- `repo_path`: Git 仓库路径
- `target`: 要比较的目标分支或提交
- `context_lines`: 显示的上下文行数（默认：3）

### 5. git_commit
提交更改到仓库
- `repo_path`: Git 仓库路径
- `message`: 提交消息

### 6. git_add
将文件内容添加到暂存区
- `repo_path`: Git 仓库路径
- `files`: 要暂存的文件路径数组

### 7. git_reset
取消所有已暂存的更改
- `repo_path`: Git 仓库路径

### 8. git_log
查看提交日志（可选日期过滤）
- `repo_path`: Git 仓库路径
- `max_count`: 显示的最大提交数（默认：10）
- `start_timestamp`: 过滤提交的开始时间戳
- `end_timestamp`: 过滤提交的结束时间戳

### 9. git_create_branch
创建新分支
- `repo_path`: Git 仓库路径
- `branch_name`: 新分支的名称
- `base_branch`: 基于哪个分支创建（默认：当前分支）

### 10. git_checkout
切换分支
- `repo_path`: Git 仓库路径
- `branch_name`: 要切换的分支名称

### 11. git_show
显示提交的内容
- `repo_path`: Git 仓库路径
- `revision`: 要显示的版本（提交哈希、分支名、标签）

### 12. git_branch
列出 Git 分支
- `repo_path`: Git 仓库路径
- `branch_type`: 列出本地分支（'local'）、远程分支（'remote'）或所有分支（'all'）
- `contains`: 分支应包含的提交 sha
- `not_contains`: 分支不应包含的提交 sha

## 测试配置

配置完成后，您可以通过以下方式测试：

1. 重启 Trae IDE
2. 尝试使用 `git_status` 工具查看仓库状态
3. 使用 `git_log` 查看提交历史
4. 使用 `git_branch` 列出所有分支

## 注意事项

1. **路径格式**：Windows 路径需要使用双反斜杠 `\\` 或正斜杠 `/`
2. **仓库要求**：指定的路径必须是一个有效的 Git 仓库
3. **权限要求**：确保 Trae IDE 有权限访问指定的仓库路径
4. **重启 IDE**：修改配置后必须重启 Trae IDE 才能生效

## 多仓库配置

如果您需要为多个仓库配置 Git MCP，可以：

1. 为每个仓库创建单独的 MCP 服务器配置
2. 使用不同的名称（如 "Git-project1", "Git-project2"）
3. 每个配置指向不同的仓库路径

**示例：**

```json
"Git-project1": {
    "command": "uvx",
    "args": [
        "mcp-server-git",
        "--repository",
        "D:\\Projects\\project1"
    ],
    "env": {},
    "fromGalleryId": "modelcontextprotocol.servers_git"
},
"Git-project2": {
    "command": "uvx",
    "args": [
        "mcp-server-git",
        "--repository",
        "D:\\Projects\\project2"
    ],
    "env": {},
    "fromGalleryId": "modelcontextprotocol.servers_git"
}
```

## 故障排除

### 问题：Git MCP 服务器无法启动
**解决方案：**
- 检查 uv 是否正确安装
- 验证仓库路径是否正确
- 确认仓库是否是有效的 Git 仓库

### 问题：无法访问仓库
**解决方案：**
- 检查文件权限
- 确认路径格式正确
- 尝试使用绝对路径

### 问题：工具执行失败
**解决方案：**
- 查看错误消息
- 确认 Git 命令在终端中可以正常工作
- 检查仓库状态

## 参考资源

- [MCP Git 服务器文档](https://github.com/modelcontextprotocol/servers/tree/main/src/git)
- [Trae IDE MCP 文档](https://docs.trae.cn/ide/tutorial-mcp-playwright)
- [Git 官方文档](https://git-scm.com/doc)
