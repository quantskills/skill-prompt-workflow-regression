<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E5%9B%9B%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=Duzey&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院四期（2026年11月）** · 编号 `LSY04-E18` · 作者：**Duzey**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# 提示词与工作流回归测试

改了一句提示词，回答看起来更顺了，可原来能做的任务还做得对吗？这个工具适合在替换提示词、切换模型或修改工具调用流程前用。让新旧方案做同一批任务，再把运行记录交给它，它会告诉你哪些题做对了、哪些地方变差了，以及有没有足够理由换掉旧方案。

检查规则由你定。除了答案，也可以检查工具参数填没填对、失败有没有如实记录，还能比较记录中的耗时和成本。它在本地读记录和评分，实际调用模型仍由你自己的工作流负责。

## 第一次用，先跑一个示例

在 GitHub 点 **Code → Download ZIP**，解压后在能看到 `start.py` 的文件夹里打开 PowerShell。准备好 Python 3.11 或更新版本，然后依次运行下面三行。安装依赖通常需要联网，跑示例不用账号或密钥。

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python start.py --demo --output outputs/first-demo
```

用 macOS 或 Linux 时，把 `.venv\Scripts\python` 换成 `.venv/bin/python`。不想记参数，可以运行 `.venv\Scripts\python start.py` 打开中文菜单，选 `2` 跑示例，按提示填一个新的输出目录。每次换一个目录，旧报告会保留下来。

## 新提示词少填了一项，怎么查？

1. 打开 `outputs/first-demo/使用结果.md`。示例里「建议版本」是 `baseline`，也就是继续用原方案。想知道是哪道题出了问题，接着看明细。
2. 从报告打开 `evaluation/run_scores.csv`。找到任务 `2` 的 `broken` 行，这是示例中的新方案。`reasons` 显示缺少 `answer`，说明这道题的答案没有放在规则要求的位置。
3. 换成自己的任务后，也先查这种具体原因。修改时用开发任务反复试，等方案定下来，再用之前没拿来调过提示词的任务比较，避免刚修好几道熟题就误以为新方案更稳。

## 换成自己的任务

第一次整理记录，可以先跟着[完整例子](references/from-raw-runs.md)做一遍。从原始回答和超时日志出发，整理两版记录、运行比较，再找出哪道题退步、是哪一次运行出了问题。

手里已经有 EVO 保存的原始消息流，可以按[真实日志导入](references/evo-log-import.md)直接生成评分文件。有独立会话回读时会一起核对；普通聊天截图不能替代原始记录。

如果跑的是库存、发票一类会调用工具的固定文件任务，也可以[导入下载包评分](references/evo-tool-workflow-import.md)。结果、调用记录和回执证据会分开看。

把下面四个文件放在同一个目录里。可以先打开演示目录里同名的文件，对照看它们是怎么写的。

| 文件 | 放什么 |
| --- | --- |
| `suite.json` | 要做的题，以及每道题怎样算答对 |
| `manifest.json` | 确认评分时用的还是事先定好的那一套题 |
| `versions.json` | 哪个是现用方案，哪个是要比较的新方案 |
| `runs.jsonl` | 两个方案的实际运行记录，一次运行占一行 |

在中文菜单选 `3`，按提示填输入和输出目录。想直接运行也可以用下面这行。第一次准备自己的数据，先看[文件怎么准备](references/getting-started.md)。

```powershell
.venv\Scripts\python start.py --run --input-dir "我的输入" --output "outputs/我的结果"
```

## 文件放在哪

日常从 [`start.py`](start.py) 进，示例材料在 [`assets/`](assets/)，一般不用改 [`scripts/`](scripts/) 里的程序。更细的[数据格式](references/data-contract.md)和[工具参数与失败恢复怎么检查](references/semantic-workflow-tests.md)都放在参考文档。

<a name="复现这三组"></a>
<a name="历史-evo-验证记录"></a>

[本地任务复现](references/local-file-replay.md) · [EVO 验证记录](references/evo-recovery-20261105.md) · [历史软件复验](references/revalidation-r3.md)

## 风险边界、社区声明与开源协议

- **数据来源**：Caller-supplied JSONL run logs and frozen task-suite definitions (`examples/from-raw/` and `assets/` contain reproducible fixtures).
- **核心假设**：User-defined rubric checks and repeated sample sizes sufficiently reflect operational quality and variance on the target workflow.
- **关键参数**：Task-suite rules, minimum repeat count, regression tolerance thresholds, and cost/latency comparison metrics.
- **适用限制**：Evaluates supplied execution records only; cannot catch regressions outside the frozen task suite or guarantee behavior on unseen edge inputs.
- **风险边界**：Engineering evaluation utility for AI research workflows; passing local regressions does not certify downstream financial or trading correctness.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **Duzey** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
