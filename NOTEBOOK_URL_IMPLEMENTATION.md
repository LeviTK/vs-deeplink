# Notebook Cell Deep Link Implementation

## Overview
This implementation modifies the VS Code DeepLink extension to support the desired URL format for Jupyter notebook cells:
- **Format**: `vscode://file/path/to/notebook.ipynb#cell=N`
- Where `N` is the 1-based cell number (Cell 1, Cell 2, etc.)

## Implementation Details

### 1. URL Generation
The extension now generates URLs in the clean format `vscode://file/path/to/notebook.ipynb#cell=N` when copying a deep link from a notebook cell.

### 2. URL Handling
Since VS Code doesn't natively support the `#cell=N` fragment for notebooks, we've implemented custom handling:

- **URI Handler**: Intercepts URIs with the `file` scheme and checks for the `#cell=N` fragment
- **Notebook Navigation**: When a notebook URL with a cell fragment is detected, the extension:
  1. Parses the cell number from the fragment
  2. Opens the notebook file
  3. Navigates to the specified cell
  4. Highlights and centers the cell in the viewport

### 3. Backward Compatibility
The extension still supports the previous command-based URL format for compatibility.

## How to Test

### 1. Build and Install the Extension
```bash
# Build the extension
npm run compile

# Package the extension (optional)
npm run package
```

### 2. Test with a Jupyter Notebook
1. Open any `.ipynb` file in VS Code
2. Click on a specific cell to select it
3. Run the command: **"Copy DeepLink"** (from Command Palette or context menu)
4. The clipboard will contain a link like:
   ```markdown
   [notebook.ipynb Cell 3](vscode://file/path/to/notebook.ipynb#cell=3)
   ```

### 3. Test the Deep Link
1. Paste the link into a Markdown file or any document
2. Click on the link
3. The notebook should open and automatically navigate to the specified cell

## Technical Implementation

### Key Components Modified:

1. **handleNotebookDeepLink()**: 
   - Generates URLs in the format `vscode://file/path#cell=N`
   - Creates clean, readable links

2. **handleDeepLinkUri()**: 
   - Intercepts file URIs with cell fragments
   - Handles notebook cell navigation

3. **openNotebookAtCell()**: 
   - Opens the notebook document
   - Navigates to the specified cell
   - Highlights and reveals the cell

4. **navigateToCell()**: 
   - Helper function for cell navigation in already-open notebooks

## Known Limitations

1. **VS Code Native Support**: Since VS Code doesn't natively recognize the `#cell=N` fragment for notebooks, we intercept and handle these URLs through the extension
2. **Cell Numbering**: Uses 1-based numbering for user-friendliness (Cell 1, Cell 2, etc.)
3. **Validation**: If the cell number is out of range, a warning message is displayed

## Alternative Approach (If Current Implementation Doesn't Work)

If VS Code's URI handling prevents intercepting `vscode://file` URLs properly, we can fall back to using command URLs that visually appear as file URLs:

```typescript
// Generate display-friendly URL
const displayUrl = `vscode://file${encodedPath}#cell=${cellNumber}`;

// But actually use command URL for functionality
const actualUrl = `vscode://command/deeplink.openNotebookCell?${params}`;

// Create link with clean display text
const link = `[${baseName} Cell ${cellNumber}](${actualUrl})`;
```

This gives users the visual appearance of the desired format while maintaining functionality.

## Future Enhancements

1. Support for cell ranges (e.g., `#cells=2-5`)
2. Support for cell IDs in addition to indices
3. Support for scrolling to specific line within a cell
4. Integration with VS Code's native notebook URI handling when/if it becomes available
