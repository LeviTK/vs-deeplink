# DeepLink 测试

## 测试说明

请在 VS Code 中打开此文件的预览模式（Cmd+Shift+V），然后点击下面的链接测试。

## 测试链接

### 方法 1: 直接执行命令（在 VS Code 内部）
点击这个链接应该可以直接执行命令：

`vscode://command/deeplink.copyLocalLink`

### 方法 2: 测试 openNotebookCell 命令

生成一个测试链接：

```javascript
// Cell index = 0 (第一个 cell)
// Path 需要替换成你的实际路径
[Test Cell 1](vscode://command/deeplink.openNotebookCell?%5B%22/Users/example/projects/My%20Notebook.ipynb%22%2C0%5D)
```

### 方法 3: 使用 vscode.open 命令

这个可能可以工作：

`vscode://file//Users/example/projects/My%20Notebook.ipynb`

## 诊断步骤

1. 在 notebook 中选中一个 cell
2. 运行 "Copy DeepLink" 命令
3. 将生成的链接粘贴到此文件
4. 在预览模式中点击链接
5. 查看是否能定位到正确的 cell

## 当前问题

- Cell 索引：0-based（API）vs 1-based（用户显示）
- 命令 URI 可能无法从外部应用触发
- 需要验证 VS Code 是否能正确解析参数
