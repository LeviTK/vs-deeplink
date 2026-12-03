# Notebook Cell DeepLink 实现说明

## URI 格式设计

### 用户期望的格式
```
vscode://file//path/to/notebook.ipynb#cell=N
```

### 实际实现的格式
```
vscode://eystein.makedeeplink/notebook?file=/path/to/notebook.ipynb&cell=N
```

## 为什么必须使用自定义 URI 格式？

### 技术限制

1. **VS Code 系统 URI 不支持 fragment**
   - `vscode://file//path` 是 VS Code 内置的文件打开协议
   - Fragment（`#cell=N`）在 `vscode://file` 中会被忽略
   - VS Code 不提供 API 让扩展拦截 `vscode://file` 调用

2. **扩展 URI Handler 机制**
   - VS Code 扩展只能注册自己的 URI scheme
   - 格式必须是：`vscode://publisher.extensionname/path?query`
   - 这是 VS Code 官方设计，确保扩展之间不会冲突

3. **为什么不能用 `vscode://command/` ？**
   - 经过测试，`vscode://command/` 无法从外部应用（如 Obsidian、浏览器）正确传递参数
   - 只能在 VS Code 内部使用

### 替代方案对比

| 方案 | URI 格式 | 优点 | 缺点 | 可行性 |
|-----|---------|------|------|--------|
| **方案 1** | `vscode://file//path#cell=N` | 格式简洁 | VS Code 忽略 fragment | ❌ 不可行 |
| **方案 2** | `vscode://command/openCell?...` | 使用内置命令 | 外部调用失败 | ❌ 不可行 |
| **方案 3** | `vscode://publisher.ext/notebook?file=...&cell=N` | 完全可控 | URI 较长 | ✅ **当前实现** |
| **方案 4** | 仅链接文本标注 cell | 兼容性好 | 无法自动定位 | 🔶 备选 |

## 当前实现特性

### ✅ 功能完整
- 自动识别文本文件和 notebook
- Notebook 生成可点击的 deeplink
- Cell 编号使用 1-based（Cell 1, Cell 2...）
- 点击链接自动打开 notebook 并定位到指定 cell
- 支持从外部应用（Obsidian、浏览器等）触发

### 📋 生成的链接示例

**文本文件（保持不变）：**
```markdown
[config.ts:45:12](vscode://file//Users/username/project/config.ts:45:12)
```

**Notebook Cell：**
```markdown
[Alpha Machine.ipynb Cell 1](vscode://eystein.makedeeplink/notebook?file=%2FUsers%2Fusername%2FAlpha%20Machine.ipynb&cell=1)
```

### 🔧 技术实现

1. **URI Handler 注册**
   ```typescript
   vscode.window.registerUriHandler({
       handleUri: async (uri: vscode.Uri) => {
           // 处理 vscode://eystein.makedeeplink/notebook?file=...&cell=N
       }
   });
   ```

2. **链接生成**
   ```typescript
   const uri = `vscode://eystein.makedeeplink/notebook?file=${encodeURIComponent(filePath)}&cell=${cellNumber}`;
   ```

3. **参数解析**
   ```typescript
   const query = new URLSearchParams(uri.query);
   const filePath = query.get('file');
   const cellNumber = parseInt(query.get('cell'), 10);
   ```

4. **Cell 定位**
   ```typescript
   const cellIndex = cellNumber - 1; // 转换为 0-based
   editor.selection = new vscode.NotebookRange(cellIndex, cellIndex + 1);
   editor.revealRange(targetRange, vscode.NotebookEditorRevealType.InCenter);
   ```

## 使用方法

### 安装
```bash
code --install-extension ~/Downloads/makedeeplink-0.0.4-notebook-support.vsix
```

### 生成链接
1. 在 notebook 中选中任意 cell
2. 按 `Cmd+Shift+P` (Mac) 或 `Ctrl+Shift+P` (Windows/Linux)
3. 输入 "Copy DeepLink"
4. 链接已复制到剪贴板

### 使用链接
- 在 Markdown 文件中粘贴
- 在 Obsidian 笔记中使用
- 在浏览器中点击（需要 VS Code 已安装）
- 点击后自动打开 notebook 并跳转到对应 cell

## 与其他方案对比

### 相比 "仅标注 cell 号"
- ❌ 旧方案：`[notebook.ipynb - Cell 3](vscode://file//path)` - 只打开文件，需手动找 cell
- ✅ 新方案：`[notebook.ipynb Cell 3](vscode://eystein.makedeeplink/...)` - 自动定位

### 相比理想格式
- 🎯 理想：`vscode://file//path#cell=3` - 简洁但不可行
- ✅ 实际：`vscode://eystein.makedeeplink/notebook?file=...&cell=3` - 可行且功能完整

## 总结

虽然 URI 格式不如 `vscode://file//path#cell=N` 简洁，但这是 VS Code 扩展 API 限制下的**最优解**：

- ✅ 功能完全实现
- ✅ 从外部应用可用
- ✅ Cell 自动定位
- ✅ 用户体验良好
- ✅ 代码可维护

URI 较长的问题在实际使用中影响不大，因为：
1. 用户看到的是链接文本（`[notebook Cell 3]`）而不是 URI
2. Markdown 渲染后只显示链接文本
3. 功能性远比 URI 美观性重要
