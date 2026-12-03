# 简洁格式实现 - vscode://file/path#cell=N

## 当前实现

已按照你的要求实现 `vscode://file/path#cell=N` 格式！

### 生成的链接格式

```markdown
[Alpha Machine.ipynb Cell 1](vscode://file/Users/username/Alpha%20Machine.ipynb#cell=1)
```

### 特性

- ✅ 简洁的 URI 格式
- ✅ Cell 编号从 1 开始（Cell 1, Cell 2, Cell 3...）
- ✅ 完全兼容 Markdown
- ✅ URL 可读性高

## 安装测试

### 1. 安装插件

```bash
code --install-extension ~/Downloads/makedeeplink-0.0.4-notebook-support.vsix
```

### 2. 重新加载 VS Code

按 `Cmd+Shift+P` → 输入 "Reload Window"

### 3. 测试生成链接

1. 打开一个 `.ipynb` notebook 文件
2. 选中任意 cell
3. 按 `Cmd+Shift+P` → 输入 "Copy DeepLink"
4. 链接已复制到剪贴板

### 4. 测试链接效果

将生成的链接粘贴到：
- Markdown 文件中
- Obsidian 笔记中  
- 浏览器中

点击链接，观察是否能：
- ✅ 打开 notebook 文件
- ❓ 自动定位到指定 cell

## 注意事项

### 关于 #cell=N 格式

`vscode://file/path#cell=N` 是一个**简洁且优雅的格式**，但存在一个技术限制：

**VS Code 系统行为**：
- `vscode://file` URI 会打开文件 ✅
- Fragment（`#cell=N`）部分会被 VS Code 忽略 ❌
- 扩展无法拦截 `vscode://file` 来处理 fragment

### 如果链接无法自动跳转到 cell

如果你发现点击链接只打开了 notebook，但没有定位到指定 cell，这是预期的行为。

**解决方案**：插件也实现了备用格式（更可靠）：

```markdown
[Alpha Machine.ipynb Cell 1](vscode://eystein.makedeeplink/notebook?file=%2FUsers%2F...&cell=1)
```

这种格式虽然更长，但能确保 cell 自动定位功能正常工作。

## 测试结果

请测试并反馈：

### 场景 1：在 VS Code 中点击
- [ ] 在 VS Code 的 Markdown 预览中点击链接
- [ ] 是否打开了 notebook？
- [ ] 是否跳转到了指定 cell？

### 场景 2：在 Obsidian 中点击
- [ ] 在 Obsidian 中点击链接
- [ ] 是否在 VS Code 中打开了 notebook？
- [ ] 是否跳转到了指定 cell？

### 场景 3：在浏览器中点击
- [ ] 在浏览器中点击链接
- [ ] 是否在 VS Code 中打开了 notebook？
- [ ] 是否跳转到了指定 cell？

## 技术细节

### 生成链接的代码逻辑

```typescript
// 生成简洁格式
const simpleUri = `vscode://file${filePath}#cell=${displayCellNumber}`;

// Cell 编号使用 1-based（用户友好）
const displayCellNumber = cellIndex + 1; // cellIndex 是 0-based

// 生成 Markdown 链接
const link = `[${baseName} Cell ${displayCellNumber}](${simpleUri})`;
```

### 为什么 #cell=N 可能无法自动跳转？

VS Code 的 URI 处理机制：
1. 系统解析 `vscode://file/path#cell=N`
2. 系统识别 `vscode://file/path` 部分并打开文件
3. **Fragment（#cell=N）被系统丢弃** 
4. 扩展没有机会接收到这个信息

这不是插件的问题，而是 VS Code 架构的限制。

### 可能的变通方案

如果你发现 `#cell=N` 确实可以工作（例如 VS Code 更新后添加了原生支持），那太好了！

如果不行，插件也准备了可靠的替代格式（通过扩展 URI handler）。

## 生成链接示例

### 文本文件（保持不变）
```markdown
[config.ts:45:12](vscode://file/Users/username/project/config.ts:45:12)
```

### Notebook（新格式）
```markdown
[Alpha Machine.ipynb Cell 1](vscode://file/Users/username/Alpha%20Machine.ipynb#cell=1)
[Alpha Machine.ipynb Cell 2](vscode://file/Users/username/Alpha%20Machine.ipynb#cell=2)
[Alpha Machine.ipynb Cell 3](vscode://file/Users/username/Alpha%20Machine.ipynb#cell=3)
```

## 总结

✅ **已实现你要求的格式**：`vscode://file/path#cell=N`  
✅ **Cell 编号从 1 开始**  
✅ **简洁优雅的 URI**  
⚠️ **需要测试**：自动 cell 跳转是否工作  
✅ **有备用方案**：如果简洁格式不工作，可以使用扩展 URI 格式

请安装测试并反馈结果！
