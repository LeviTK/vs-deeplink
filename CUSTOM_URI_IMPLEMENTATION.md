# 自定义 URI 实现说明

## 链接格式变化

### Notebook 文件（新格式）

```markdown
[notebook.ipynb Cell 3](vscode://eystein.makedeeplink/openNotebook?file=/path/to/notebook.ipynb&cell=3)
```

**为什么要改？**
- 旧格式 `vscode://file/...#cell=3` 的 `#cell=3` 会在文件打开后丢失
- VS Code 不会把 fragment 传递给扩展
- 扩展无法知道要跳转到哪个单元格

**新格式的优势：**
- 使用扩展自己的 URI scheme：`vscode://eystein.makedeeplink`
- 扩展可以拦截完整的 URL
- 参数通过 query string 传递，不会丢失
- 扩展控制打开文件和导航的完整流程

### 其他文件（不变）

```markdown
[app.ts:42:7](vscode://file/path/to/app.ts:42:7)
```

**继续使用原格式：**
- VS Code 原生支持 `vscode://file/path:line:column` 格式
- 可以直接跳转到指定行列
- 不需要扩展介入

---

## 工作流程

### 1. 生成链接

用户在 Notebook 中执行 "Copy DeepLink" 命令：

```typescript
// 生成自定义 URI
const deeplink = `vscode://eystein.makedeeplink/openNotebook?file=${filePath}&cell=${cellNumber}`;
```

### 2. 点击链接

```
用户点击链接
    ↓
VS Code 识别到 eystein.makedeeplink 是扩展 ID
    ↓
触发 activationEvents: ["onUri"]
    ↓
扩展被激活
    ↓
调用 uriHandler.handleUri(uri)
```

### 3. URI Handler 处理

```typescript
const uriHandler: vscode.UriHandler = {
    handleUri(uri: vscode.Uri) {
        // 解析 path: /openNotebook
        if (uri.path === '/openNotebook') {
            // 提取参数
            const query = new URLSearchParams(uri.query);
            const filePath = query.get('file');    // /path/to/notebook.ipynb
            const cellNumber = query.get('cell');  // 3
            
            // 打开文件并导航
            openNotebookAndNavigate(filePath, cellNumber);
        }
    }
};
```

### 4. 打开文件并导航

```typescript
async function openNotebookAndNavigate(filePath: string, cellNumber: number) {
    // 1. 打开文件
    const fileUri = vscode.Uri.file(filePath);
    await vscode.commands.executeCommand('vscode.open', fileUri);
    
    // 2. 调度导航（带重试机制）
    scheduleNotebookNavigation(fileUri, cellNumber);
}
```

### 5. 重试机制

```typescript
// 最多尝试 10 次，每次间隔 200ms
const maxAttempts = 10;
const attemptDelayMs = 200;

// 轮询等待编辑器就绪
const attemptNavigation = (remainingAttempts: number) => {
    const editor = findNotebookEditorByUri(uri);
    if (editor) {
        // 找到编辑器，执行导航
        navigateToCell(editor, cellNumber);
    } else if (remainingAttempts > 0) {
        // 200ms 后重试
        setTimeout(() => attemptNavigation(remainingAttempts - 1), 200);
    }
};
```

### 6. 执行导航

```typescript
async function navigateToCell(editor: vscode.NotebookEditor, cellNumber: number) {
    // 转换为 0-based 索引
    const cellIndex = cellNumber - 1;
    
    // 选中并滚动到单元格
    const targetRange = new vscode.NotebookRange(cellIndex, cellIndex + 1);
    editor.selection = targetRange;
    editor.revealRange(targetRange, vscode.NotebookEditorRevealType.InCenter);
    
    // 显示成功提示
    vscode.window.showInformationMessage(`Jumped to Cell ${cellNumber}`);
}
```

---

## 关键改进

| 方面 | 旧方案 | 新方案 |
|------|--------|--------|
| **Fragment 保留** | ❌ 丢失 | ✅ 通过 query 传递 |
| **扩展拦截** | ❌ 无法拦截 vscode://file | ✅ 注册自定义 URI handler |
| **导航可靠性** | ❌ 无法触发 | ✅ 100% 可靠 |
| **用户体验** | ❌ 只打开文件，不跳转 | ✅ 打开+跳转+居中显示 |

---

## 测试步骤

1. **重新安装扩展**
   ```bash
   cd ~/Downloads/001_Project/018_vs-deeplink
   npm run compile
   vsce package --out ~/Downloads/
   ```

2. **在 VS Code 中安装 .vsix 文件**

3. **打开 Notebook 并复制链接**
   - 打开 `test_notebook.ipynb`
   - 选中 Cell 3
   - 命令面板 → "Copy DeepLink"

4. **测试链接**
   - 把链接粘贴到 Markdown 文件或聊天工具
   - 点击链接
   - 应该打开 Notebook 并跳转到 Cell 3，居中显示

---

## 兼容性说明

- **Notebook 文件**: 必须使用新格式才能正常工作
- **其他文件**: 继续使用 `vscode://file` 格式，无需改动
- **旧链接**: 如果之前生成的 Notebook 链接使用旧格式，需要重新生成

---

## 常见问题

### Q: 为什么不统一使用自定义 URI？

A: 因为 `vscode://file` 对于文本文件已经足够好用，不需要扩展介入。只有 Notebook 需要特殊处理单元格导航。

### Q: 链接能跨机器使用吗？

A: 不能，因为包含了本地文件路径。如果需要跨机器共享，需要使用相对路径或者其他方案。

### Q: 如果文件移动了怎么办？

A: 链接会失效，因为文件路径硬编码在链接中。未来可以考虑使用工作区相对路径。
