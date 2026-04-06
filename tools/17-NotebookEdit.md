# NotebookEdit 工具提示词

**工具名称**: `NotebookEdit`
**源文件**: `restored-src/src/tools/NotebookEditTool/prompt.ts`

## 提示词内容

```
Completely replaces the contents of a specific cell in a Jupyter notebook (.ipynb file) with new source. Jupyter notebooks are interactive documents that combine code, text, and visualizations, commonly used for data analysis and scientific computing. The notebook_path parameter must be an absolute path, not a relative path. The cell_number is 0-indexed. Use edit_mode=insert to add a new cell at the index specified by cell_number. Use edit_mode=delete to delete the cell at the index specified by cell_number.
```

## 描述

```
Replace the contents of a specific cell in a Jupyter notebook.
```
