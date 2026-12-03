# Test Notebook Deep Links

## Generated Link Format
When you copy a deep link from a notebook cell, it will be in this format:
```
[notebook.ipynb Cell N](vscode://file/path/to/notebook.ipynb#cell=N)
```

## Example Links for test_notebook.ipynb

Here are example links that would be generated for the test notebook:

### Cell 1 - Title Cell
```markdown
[test_notebook.ipynb Cell 1](vscode://file/Users/example/projects/vs-deeplink/test_notebook.ipynb#cell=1)
```

### Cell 2 - First Code Cell
```markdown
[test_notebook.ipynb Cell 2](vscode://file/Users/example/projects/vs-deeplink/test_notebook.ipynb#cell=2)
```

### Cell 3 - Markdown Cell
```markdown
[test_notebook.ipynb Cell 3](vscode://file/Users/example/projects/vs-deeplink/test_notebook.ipynb#cell=3)
```

### Cell 4 - Function Definition Cell
```markdown
[test_notebook.ipynb Cell 4](vscode://file/Users/example/projects/vs-deeplink/test_notebook.ipynb#cell=4)
```

### Cell 5 - Data Processing Cell
```markdown
[test_notebook.ipynb Cell 5](vscode://file/Users/example/projects/vs-deeplink/test_notebook.ipynb#cell=5)
```

## How the Extension Handles These Links

1. **URL Generation**: When you use "Copy DeepLink" in a notebook, the extension generates a URL in the format `vscode://file/path#cell=N`

2. **URL Interception**: Since VS Code doesn't natively understand the `#cell=N` fragment for notebooks, our extension intercepts these URLs

3. **Navigation**: The extension:
   - Parses the cell number from the fragment
   - Opens the notebook file
   - Navigates to the specific cell
   - Highlights and centers the cell in the viewport

## Testing Steps

1. Open `test_notebook.ipynb` in VS Code
2. Click on any cell to select it
3. Open Command Palette (Cmd+Shift+P) and run "Copy DeepLink"
4. Paste the link somewhere (e.g., in this markdown file)
5. Click the link to test navigation

## Troubleshooting

If the links don't work as expected:

1. **Check Extension Activation**: Make sure the extension is installed and activated
2. **Check Console**: Open Developer Tools (Help > Toggle Developer Tools) and check for error messages
3. **Verify Format**: Ensure the generated links match the expected format
4. **Fallback**: The extension also maintains backward compatibility with command-based URLs

## Implementation Note

The extension uses a hybrid approach:
- Generates clean URLs in the desired format (`vscode://file/...#cell=N`)
- Internally handles navigation since VS Code doesn't natively support notebook cell fragments
- Falls back to command URLs if needed for compatibility
