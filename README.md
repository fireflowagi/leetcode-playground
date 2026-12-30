# leetcode-playground

LeetCode 浏览器刷题页：CodeMirror 编辑 Python 代码 + Pyodide（WebAssembly CPython）在浏览器里运行测试用例，无需后端。

- 在线地址：https://fireflowagi.github.io/leetcode-playground/
- 用法：打开页面 → 在编辑器里写 `class Solution` → 点「▶ 运行测试」或按 `Ctrl+Enter` → 查看每个用例的通过情况与耗时
- 测试用例：每行一个 JSON 数组，最后一项是期望返回值（只写参数则仅显示返回值），如 `["abcabcbb", 3]`
- `current.json`：当前题目的默认值（`title` / `method` / `code` / `tests`），由刷题仓库 `fireflowagi/leetcode` 的 agent 每轮更新，页面加载时自动读取
- 代码与用例按题目名自动保存在浏览器 localStorage，「重置」可恢复当前题目的默认模板与用例

## 技术栈

- [CodeMirror 5](https://codemirror.net/)（cdnjs）
- [Pyodide 0.29.5](https://pyodide.org/)（jsDelivr CDN）