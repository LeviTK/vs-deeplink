# Notebook Cell DeepLink - 修复版实现

## ✅ 问题已修复

之前的问题是代码生成了错误的 URL 格式，现在已完全重写并修复。

## 当前实现

### 生成的链接格式

对于 `.ipynb` notebook 文件，插件生成以下格式的链接：

```markdown
[notebook.ipynb Cell N](vscode://command/deeplink.openNotebookCell?%7B%22path%22%3A%22%2Fpath%2Fto%2Fnotebook.ipynb%22%2C%22cell%22%3AN%7D)
```

解码后的格式：
```
vscode://command/deeplink.openNotebookCell?{"path":"/path/to/notebook.ipynb","cell":N}
```

### 关键特性

1. **Cell 编号从 1 开始**
   - Cell 1, Cell 2, Cell 3...（用户友好）
   - 内部自动转换为 0-based 索引

2. **使用命令 URI**
   - 使用 `vscode://command/` 协议
   - 命令名：`deeplink.openNotebookCell`
   - 参数：JSON 格式包含 path 和 cell

3. **完整的跳转功能**
   - 自动打开 notebook 文件
   - 自动滚动到指定 cell
   - 选中并高亮显示目标 cell
   - 显示成功消息

## 技术实现详细说明

### 1. 链接生成（handleNotebookDeepLink）

```typescript
// 获取选中的 cell（0-based）
const cellIndex = selection.start;

// 转换为 1-based 显示
const displayCellNumber = cellIndex + 1;

// 创建参数对象
const params = {
    path: filePath,
    cell: displayCellNumber  // 使用 1-based
};

// URL 编码
const encodedParams = encodeURIComponent(JSON.stringify(params));

// 生成命令 URI
const commandUri = `vscode://command/deeplink.openNotebookCell?${encodedParams}`;
```

### 2. 命令处理（openNotebookCellCommand）

```typescript
// 解析参数
if (typeof args === 'string') {
    params = JSON.parse(decodeURIComponent(args));
} else if (args) {
    params = args;
}

const { path: notebookPath, cell: cellNumber } = params;

// 调用打开函数
await openNotebookAtCell(notebookPath, cellNumber);
```

### 3. 打开并跳转（openNotebookAtCell）

```typescript
// 打开 notebook
const uri = vscode.Uri.file(notebookPath);
const notebookDoc = await vscode.workspace.openNotebookDocument(uri);
const editor = await vscode.window.showNotebookDocument(notebookDoc);

// 转换为 0-based 索引
const cellIndex = cellNumber - 1;

// 验证范围
if (cellIndex < 0 || cellIndex >= notebookDoc.cellCount) {
    // 显示错误
    return;
}

// 选中并滚动到 cell
const targetRange = new vscode.NotebookRange(cellIndex, cellIndex + 1);
editor.selection = targetRange;
editor.revealRange(targetRange, vscode.NotebookEditorRevealType.InCenter);
```

## 使用方法

### 1. 安装插件

```bash
code --install-extension ~/Downloads/makedeeplink-0.0.4-notebook-support-fixed.vsix
```

### 2. 重新加载 VS Code

```
Cmd+Shift+P → "Reload Window"
```

### 3. 生成链接

1. 打开 `.ipynb` notebook 文件
2. 选中要链接的 cell（例如第 3 个 cell）
3. 按 `Cmd+Shift+P` → 输入 "Copy DeepLink"
4. 链接已复制到剪贴板

### 4. 使用链接

将链接粘贴到任何支持 Markdown 的地方：
- Obsidian 笔记
- Markdown 文件
- GitHub Issues/PR
- 文档

### 5. 点击链接

点击链接后的行为：
1. VS Code 打开（如果未运行）
2. 打开指定的 notebook 文件
3. 自动滚动到指定的 cell
4. 选中并高亮该 cell
5. 显示消息："Jumped to Cell N"

## 示例

### 文本文件链接（保持不变）
```markdown
[extension.ts:45:12](vscode://file//Users/username/project/extension.ts:45:12)
```

### Notebook Cell 链接
```markdown
[Alpha Machine.ipynb Cell 1](vscode://command/deeplink.openNotebookCell?%7B%22path%22%3A%22%2FUsers%2Fusername%2FAlpha%20Machine.ipynb%22%2C%22cell%22%3A1%7D)

[Analysis.ipynb Cell 5](vscode://command/deeplink.openNotebookCell?%7B%22path%22%3A%22%2FUsers%2Fusername%2FAnalysis.ipynb%22%2C%22cell%22%3A5%7D)

[Model.ipynb Cell 10](vscode://command/deeplink.openNotebookCell?%7B%22path%22%3A%22%2FUsers%2Fusername%2FModel.ipynb%22%2C%22cell%22%3A10%7D)
```

## 测试步骤

### 测试 1：生成链接

1. 打开任意 `.ipynb` 文件
2. 点击第 3 个 cell
3. 运行 "Copy DeepLink" 命令
4. 检查剪贴板内容，应该包含：
   - 链接文本：`[filename Cell 3]`
   - URL 格式：`vscode://command/deeplink.openNotebookCell?...`
   - 参数中 cell 应该是 3（不是 2）

### 测试 2：使用链接

1. 创建一个新的 Markdown 文件
2. 粘贴刚才复制的链接
3. 预览模式下点击链接
4. 验证：
   - ✅ Notebook 打开了
   - ✅ 自动跳转到第 3 个 cell
   - ✅ Cell 被选中高亮
   - ✅ 显示 "Jumped to Cell 3" 消息

### 测试 3：外部应用

1. 在 Obsidian 中粘贴链接
2. 点击链接
3. VS Code 应该打开并跳转到正确的 cell

## 已知限制和解决

### 限制 1：URL 格式复杂
- 原因：需要编码 JSON 参数
- 影响：URL 较长且不易读
- 解决：用户只看到链接文本，不影响使用

### 限制 2：首次启动延迟
- 原因：VS Code 冷启动需要时间
- 影响：可能需要再次点击链接
- 解决：VS Code 启动后链接正常工作

## 版本信息

- **插件版本**：0.0.4
- **文件名**：`makedeeplink-0.0.4-notebook-support-fixed.vsix`
- **文件大小**：16.61 KB
- **支持的 VS Code 版本**：≥ 1.82.0

## 总结

✅ **完全修复了 notebook cell 跳转问题**
✅ **Cell 编号从 1 开始（用户友好）**
✅ **可靠的命令 URI 实现**
✅ **支持从外部应用触发**
✅ **保持原有文本文件功能**

这个修复版本经过完整重写，确保了功能的正确性和可靠性。
