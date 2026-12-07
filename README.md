# 动物防疫与检疫 · 考点突击

面向手机端与微信分享的轻量级《动物防疫与检疫》课程复习 Web 应用：纯静态 HTML / CSS / 原生 JavaScript，无需后端或登录，打开即用，学习进度保存在浏览器 `localStorage` 中。

- **在线访问（GitHub Pages）**：https://stevengongqwe-code.github.io/dfjy-tuji/
- **离线单文件版**：`single.html`（下载后可直接本地打开）

## 主要功能

- **多维复习页签**：提纲、名词解释（58 条，支持搜索与已掌握标记）、简答题（50 道）、论述题（8 道重点 + 3 道思考题）、随机抽背（隐藏答案 + 薄弱题重练）、在线刷题（104 道选择/判断，即时判分解析）、计算例题（Reed-Muench 等）、模拟卷与考前速查。
- **专题冲刺页**：`chapter3.html`（第三章重点大题）与 `sprint.html`（临床 + 病理 18 个考点）。

> 详细题库来源与内容更新方式请参考 [使用说明.md](使用说明.md)。

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 主页面骨架与底部导航 |
| `style.css` | 移动端自适应样式 |
| `app.js` / `recall.js` | 页签渲染、搜索筛选、刷题与随机抽背交互逻辑 |
| `data.js` | 结构化课程题库数据（由 `build_data.py` 生成） |
| `build_data.py` | 数据源文件与构建脚本 |
| `chapter3.html` / `sprint.html` | 专题冲刺子页面 |
| `single.html` | 独立离线单文件版 |

## 本地预览与检查

```bash
python3 -m http.server 8777
# 浏览器打开 http://127.0.0.1:8777
```

语法与数据结构校验：

```bash
python3 -m py_compile build_data.py
node --check app.js recall.js data.js
```

## License

前端代码与构建脚本基于 [MIT License](LICENSE) 开源（课程复习题库内容仅供学习参考）。
