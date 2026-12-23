视频学习内容：

https://www.bilibili.com/video/BV1H79cBuEia/?utm_source=chatgpt.com&vd_source=ba506b40f0d2b0a17b3e6d4604b73ee3


<html>
<body>
<!--StartFragment--><h1>课程综合实践：Multi-Agent System Design Challenge</h1>
<p><strong>基于 Python、MCP 和 AppWorld 的多智能体系统设计与评估</strong></p>
<ul>
<li>作业形式：1-2人组队完成</li>
<li>作业周期：3周（21天）</li>
<li>作业总分：100分</li>
</ul>
<h2>一、作业目标</h2>
<p>综合运用吴恩达《Agentic AI》课程中学习的 Reflection、Tool Use、Planning 和 Multi-Agent Collaboration 等设计模式，使用原生 Python 自主设计并实现一个完整的多智能体框架。</p>
<p>该框架能够接收自然语言任务，自主进行任务规划、智能体协作、工具调用和结果验证，通过 MCP 与 AppWorld 环境交互，并在统一的30个任务上开展实验，评估系统设计的有效性与执行效率。</p>
<h2>二、开发环境</h2>
<p>所有学生必须在 Windows Subsystem for Linux（WSL2）环境中完成系统开发、部署及测试。</p>

项目 | 要求
-- | --
操作系统 | WSL2 + Ubuntu
Python | 遵循AppWorld官方版本要求，建议Python 3.11
环境管理 | Conda或venv
大语言模型 | Deepseek-flash API
Agent开发语言 | Python
工具调用协议 | MCP
Benchmark | AppWorld
评估器 | AppWorld Official Evaluator


<p>此外，需要分别绘制不同难度下的任务成功率、Token消耗和执行延迟对比图。</p>
<h2>十、实验分析</h2>
<p>结合系统设计、实验结果和开发集执行轨迹，回答以下问题：</p>
<ol>
<li>为什么采用当前的多智能体角色分工与协作架构？</li>
<li>相比Single-Agent，Multi-Agent是否提升了任务成功率？</li>
<li>不同难度下，Multi-Agent的表现是否存在明显差异？</li>
<li>多智能体协作是否增加了Token、延迟及通信开销？</li>
<li>系统设计的主要优势、局限及潜在优化方向是什么？</li>
</ol>
<p>不要求Multi-Agent必须优于Single-Agent，但需要通过合理的实验解释产生相应结果的原因。</p>
<h2>十一、提交材料</h2>
<p>每位学生独立提交：</p>
<ul>
<li>完整Python源代码；</li>
<li>README及环境安装、运行说明；</li>
<li>Multi-Agent系统架构图；</li>
<li>60次任务执行对应的原始统计结果；</li>
<li>开发集代表性任务执行轨迹；</li>
<li>3～5页项目报告。</li>
</ul>
<p>项目应支持命令行运行，并能够复现实验结果。</p>
<p>不得在源代码、报告及日志中公开真实API Key，不得公开AppWorld受保护的任务数据、参考解法和评估代码。</p>
<h2>十二、参考资料</h2>
<ol>
<li>Andrew Ng, Agentic AI：<a href="https://www.deeplearning.ai/courses/agentic-ai">https://www.deeplearning.ai/courses/agentic-ai</a></li>
<li>AppWorld：<a href="https://github.com/StonyBrookNLP/appworld">https://github.com/StonyBrookNLP/appworld</a></li>
<li>AppWorld API Explorer：<a href="https://appworld.dev/appworld/api-explorer">https://appworld.dev/appworld/api-explorer</a></li>
<li>Model Context Protocol：<a href="https://modelcontextprotocol.io/">https://modelcontextprotocol.io/</a></li>
<li>MCP Python SDK：<a href="https://github.com/modelcontextprotocol/python-sdk">https://github.com/modelcontextprotocol/python-sdk</a></li>
</ol>
<p><strong>作业最终目标：自主设计一个完整的多智能体系统，并通过统一、客观、可复现的实验，验证系统设计的合理性与有效性。</strong></p>
<!-- notionvc: 7f59dfd1-ea04-4c29-b0cd-db480480187f --><!--EndFragment-->
</body>
</html>
