# 测试简洁格式

## 测试链接

点击下面的链接测试（需要在 VS Code 中打开此文件的预览）：

### 格式 1: vscode://file/path#cell=1
[Test Link 1](vscode://file/Users/example/projects/vs-deeplink/src/extension.ts#cell=1)

### 格式 2: vscode://file/path#L10 (VS Code 原生行号)
[Test Link 2](vscode://file/Users/example/projects/vs-deeplink/src/extension.ts#L10)

### 格式 3: 扩展自定义 URI
[Test Link 3](vscode://eystein.makedeeplink/notebook?file=%2FUsers%2Fexample%2Fprojects%2Fvs-deeplink%2Fsrc%2Fextension.ts&cell=1)

## 测试结果

请测试上面的链接并记录：
- 格式 1: 是否打开文件？是否跳转到指定位置？
- 格式 2: 是否打开文件？是否跳转到第 10 行？
- 格式 3: 是否触发扩展的 URI handler？

## 发现

如果格式 1 可以工作，说明 VS Code 支持 `#cell=N` 语法（可能是新功能）。
如果格式 2 可以工作，说明 VS Code 支持 `#L10` 语法（已知功能）。
格式 3 是我们当前的实现。
