<a href="https://2511367897-cpu.github.io"><img src="./banner.jpg" alt="Ning Li · Python 后端 · 大模型应用" width="100%"></a>

## 你好，我是 Ning Li 👋

河南工学院人工智能专业本科生，方向是 **Python 后端** 和 **大模型应用**。喜欢把想法做成能跑、能测、结果说得清的小工具。

*AI undergraduate at Henan Institute of Technology, focused on Python backend and LLM applications.*

🌐 **作品集网站：[2511367897-cpu.github.io](https://2511367897-cpu.github.io)**

### 作品

| 项目 | 做了什么 | 可验证的结果 |
|---|---|---|
| **[EvalPilot](https://github.com/2511367897-cpu/evalpilot-deepseek-evaluation)**（主项目） | 规则引擎 + DeepSeek 双层大模型回答评测，FastAPI 提供接口和本地网页 | `python -m pytest tests` 10 passed；`python -m app.offline_demo` 不需要 API Key，给 3 条样例打规则分，与人工标注一致 2/3（`prime_003` 不一致，已在输出里说明） |
| **[CSV Quality Inspector](https://github.com/2511367897-cpu/csv-quality-inspector)** | 只用 Python 标准库检查 CSV 的空字符串、重复行、首列重复和列数异常，只读不改原文件 | `python3 -m unittest discover -s tests` 10 项通过；示例输出与仓库里的 `examples/sample_report.txt` 一致 |

其他：[JDMatch Lite](https://github.com/2511367897-cpu/jdmatch-deepseek-resume-analyzer)：规则匹配 + DeepSeek 的简历与岗位关键词分析，支持纯本地规则模式。

### 技术栈（仓库里实际用到的）

- **语言**：Python
- **后端**：FastAPI、Uvicorn、Pydantic
- **大模型**：DeepSeek Chat Completions API（标准库 `urllib` 调用，JSON 输出校验）
- **测试与工程**：pytest、unittest、GitHub Actions、Docker / docker-compose、Makefile、Git
- **前端**：原生 HTML / CSS / JavaScript

---

<sub>以上测试结果为 2026-12-07 在本地实际运行所得，没有使用第三方统计卡片。顶部横幅为 AI 生成的风景图。</sub>
