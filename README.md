<p align="center">
  <img src="assets/readme/scansci-find.svg" alt="ScanSci Find" width="116">
</p>

<div align="center">

# ScanSci Find

**简体中文** · [English](./README.en.md)

**跨库检索学术文献，核实 DOI，并查看每次检索实际覆盖了哪些来源。** 可以使用命令行、Agent Skill 或 MCP。先审查候选论文和获取队列，需要全文时再交给 ScanSci PDF。

[一分钟开始](#一分钟开始) · [使用案例](#使用案例) · [结果文件](#结果文件) · [命令速查](#命令速查)

</div>

## 一分钟开始

在仓库根目录使用 Python 3.11 或更高版本。检索会访问外部数据库，第一次可以用公开主题试跑。

```powershell
python -m pip install -e .          # Python 3.11+，核心零依赖
scansci-find search "urban heat island" --depth standard --verify-identifiers --resolve-oa --find-preprints --out runs/heat
```

在 `runs/heat` 里查看 `candidates.json` 和覆盖报告。任选一条，回到来源核对 DOI，再看哪些库实际参与了检索。没有查询某个库时，不能据此判断该库没有相关论文。

## 使用案例

### 让 Agent 整理候选文献

```text
查找城市热岛与绿地降温研究，按 DOI 合并重复记录。
列出最相关的五篇、各自的来源以及未覆盖的数据库。先不下载全文，也不写入 Zotero。
```

### 分两轮检索或单独评估覆盖率

前两条命令演示两轮探索。先检查第一轮的结果，确认文件路径，再执行第二条。最后一条用于独立的覆盖率测试。

```powershell
scansci-find explore "diffusion models" --domain medicine --limit 30    # 两遍交互：先出摘要表
scansci-find deep-fetch runs/explore.json --out runs/explore-deep.json # 确认核心论文后深拉
scansci-find benchmark "urban heat island" --sample-size 100 --out runs/bench   # 可复现的覆盖率基准
```

## 结果文件

`candidates.json`、`download_queue.json`、`oa_manifest.json`（open_pdf 直接下载 / needs_institution 走机构阶段的路由清单）、`coverage_report`、`PRISMA.md`、`benchmark_report`、`preprint_report.json`、`code_report.json` 等。

交给 ScanSci PDF 前请检查清单，限定为开放副本和你有权访问的机构来源。把 `runs/x` 替换成实际目录。

```powershell
scansci-pdf manifest runs/x/oa_manifest.json --output runs/x/pdfs   # 按 manifest 路由下载
scansci-find reconcile runs/x                                       # 下载结果回写候选：downloaded / anti_bot_blocked / html_not_pdf
```

## 产品边界

- **MCP** 是能力层。
- **Skill** 是认知编排层。
- **CLI** 是可复现的人工与测试入口。
- **Journal Scout** 提供期刊级证据，但不判定单篇文章是否有效。
- **ScanSci PDF** 负责合法全文获取；ScanSci Find 只产出队列与访问证据。
- 浏览器与机构源始终是显式适配器。ScanSci Find 不绕过登录、验证码、订阅或出版商管控。

医学通过可选 domain profile 支持：默认身份与查询模型是一般学术研究，PICO、PubMed、Europe PMC 与临床试验源只在任务需要时激活。

## 检索流水线

```text
question -> protocol -> volume estimate -> 4-record smoke test
         -> 100-record calibration -> budgeted paginated retrieval
         -> normalization/deduplication -> screening -> citation chasing
         -> identifier/OA verification -> coverage/PRISMA -> PDF/Zotero handoff
```

协议把旧式检索工具常混淆的四件事严格分开：

1. 源被注册 ≠ 在当前机器可执行。
2. 源可查询 ≠ 提供全文。
3. 期刊证据 ≠ 文章级证据。
4. 分页、源覆盖、金标准与引文闭包全部完成，才谈得上 systematic。

## 能做什么

### 检索与路由

| 能力 | 说明 |
|---|---|
| 多源检索 | OpenAlex / Crossref / Semantic Scholar / arXiv / DBLP / PubMed / Europe PMC / Zenodo / DataCite / OpenML / Hugging Face / Kaggle / 百度学术 / CNKI，按 domain 路由 |
| CDP 浏览器源 | Google Scholar 与 CNKI 驱动用户自己的 Chrome（远程调试），登录态自动携带、无凭证处理；`pip install scansci-find[cdp]` |
| query 扩展 | 内置缩写-全称双向对与学科同义词，纯函数、协议指纹稳定；`SCANSCI_FIND_VOCAB_DIR` 可加自定义词表 |
| 排序 | `--sort relevance\|recency\|citations`；recency 把近 6 个月文献标 `[新]` 置顶 |
| 中文路由 | `--domain chinese_general --cn`，CNKI / 百度学术 / Wanfang / CQVIP / NSSD |

### 增强

- **预印本匹配**：付费墙论文按"标题相似 + 作者或年份"保守匹配 arXiv 与 Europe PMC PPR（bioRxiv / medRxiv / SSRN / Research Square）的开放版本，只增不改。
- **代码补全**：Papers with Code 免 key 补全代码仓库（官方优先、按 star 排序）。
- **OA 解析**：聚合候选自带的 OpenAlex / Semantic Scholar / Europe PMC 链接后再消耗 Unpaywall 配额，并发解析。
- **标识符验证**：DOI→Crossref、PMID→PubMed、arXiv→arXiv 交叉验证，区分 verified / partial / mismatch / not_found。
- **引文闭包**：Semantic Scholar + OpenCitations 双向扩展，连续两轮 novelty 低于阈值才算饱和。

### 交互

- **explore**（两遍策略第一遍）：quick 检索 → 轻量摘要表（标题/年份/Venue/引用数/PDF 提示/`[新]`），不拉摘要。
- **deep-fetch**（第二遍）：对确认的核心论文跑 验证 + OA + 预印本 + 代码 + BibTeX。

### 测量与审计

- **Chapman 捕获-再捕获**：PubMed∩OpenAlex 重叠估算文献总量与 95% CI，进 coverage report。
- **PRISMA 拒渲染**：计数不自洽时拒绝出 PRISMA.md，改写 `prisma_inconsistency.md`。
- **`benchmark` 命令**：按 DOI 前缀分类出版商，实测各源摘要覆盖率——可复现的测量，而非一次性声明。
- **金标准窗口召回**：`found_in_window` / `found_out_of_window` / `found_undated` 分桶。

## 命令速查

| 命令 | 用途 |
|---|---|
| `scansci-find plan / estimate / smoke / calibrate` | 协议先行：构建检索协议、预估量级、4 条冒烟契约校验、100 条校准（人工队列 >15% 即停） |
| `scansci-find search` | 全量检索 + 审计产物（`--expand-citations --verify-identifiers --resolve-oa --find-preprints --code-links --sort`） |
| `scansci-find explore / deep-fetch` | 两遍交互 |
| `scansci-find verify / resolve-oa / preprints / codes` | 对已有候选文件单独跑验证/OA/预印本/代码补全 |
| `scansci-find benchmark` | 可复现覆盖率基准 |
| `scansci-find reconcile <runs-dir>` | 把 ScanSci PDF 下载结果回写候选 |
| `scansci-find browser-doctor / sources` | 浏览器运行时探测 / 源目录 |

## 深度与领域

| 深度 | 用途 | 每源上限 | 引文轮数 | 结论边界 |
|---|---:|---:|---|
| `quick` | 方向感与种子发现 | 20 | 0 | bounded search |
| `standard` | 常规综述 | 100 | 1 计划 | 闭包完成前保持 bounded |
| `systematic` | 高召回协议 | 500 | 至多 3 | 无审计证据绝不称 complete |

领域 profile：`general`（默认）、`interdisciplinary`、`computer_science`、`engineering`、`natural_sciences`、`mathematics`、`physics_astronomy`、`chemistry_materials`、`earth_sciences`、`agriculture`、`medicine`、`life_sciences`、`public_health`、`social_sciences`、`education`、`psychology`、`law`、`humanities`、`economics`、`environmental_science`、`chinese_general`、`research_data`。PICO/PECO、SPIDER/PICo 等是可选模板，不是默认前提。

## MCP 工具

新工作流：`plan_search`、`estimate_search`、`smoke_search`、`calibrate_search`、`search_academic`、`expand_citations`、`verify_identifiers`、`resolve_open_access`、`find_preprints`、`enrich_code_links`、`explore`、`deep_fetch`。

v0.1 兼容工具：`health_check`、`list_sources`、`search_science`、`screen_candidates`、`explain_candidate`、`build_download_queue`、`browser_doctor`。

## 配置

把 `.env.example` 的值复制到自己的环境或本地忽略文件。绝不提交 API key、机构凭证、cookie 或浏览器 profile。

- `OPENALEX_API_KEY`：OpenAlex 自 2026-02-13 起每个请求都需要免费 key；缺失时该源报告 `blocked_configuration`，其余源继续。
- `UNPAYWALL_EMAIL` 或 `SCANSCI_FIND_CONTACT_EMAIL`：Unpaywall 解析必需；联系邮箱用于负责任的 API 识别。
- 并发：源循环与验证默认 8 worker（`SCANSCI_FIND_SEARCH_WORKERS`），Unpaywall 并发 `SCANSCI_FIND_OA_WORKERS`；设为 `1` 强制串行。引文扩展保持串行（OpenCitations 限速器为实例状态）。
- `SCANSCI_FIND_VOCAB_DIR`：自定义 query 扩展词表（`{"pairs": {...}, "synonyms": {...}}` JSON）。
- CDP 源（Google Scholar / CNKI）需要 `pip install scansci-find[cdp]` 与开启远程调试的 Chrome（`chrome://inspect/#remote-debugging`）；否则优雅降级为 `blocked_configuration`。`scansci-find browser-doctor` 会报告 `cdp_chrome` 候选。
- CNKI 兼容既有变量：

```powershell
$env:SCANSCI_FIND_CNKI_MCP_COMMAND='["uvx","--from","git+https://github.com/h-lu/cnki-mcp","cnki-mcp"]'
```

## 合规边界

- 不绕过付费墙、验证码、登录、机构访问或出版商管控。
- CDP 源驱动用户自己的 Chrome，不接触任何凭证；遇 CAPTCHA 即停，单会话有检索预算。
- JCR / CCF / 中科院分区等商业或版权数据不内置，由用户自行提供。
- 不下载：全文获取交给 ScanSci PDF，本层只产出队列与访问证据。

## 兼容性

既有 `scansci-find search`、`search_science`、候选字段、Journal Scout 策略与 ScanSci PDF 队列全部保留。参见 `docs/migration-v0.2.md`（领域中立基础）与 `docs/migration-v0.3.md`（分阶段检索、引文、验证、OA）。

## 致谢

本项目的检索协议、测量机制与浏览器源设计受两个开源项目启发：

- [lit-search](https://github.com/luwill/research-skills) — 协议先行的查全检索、金标准召回、饱和判据与 PRISMA 诚实；其记录在案的覆盖率测量促成了我们可复现的 `benchmark` 命令。
- [Academic-Search](https://github.com/ustc-ai4science/academic-search) — 复用用户自己 Chrome 登录态的 CDP 方案、两遍 explore/deep-fetch 流程与全文状态分类。

两者均为 MIT 许可；本项目在自己的引擎里重实现并扩展了这些思路，而非内嵌它们的代码。

## 许可

MIT

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Feasyseek&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Feasyseek&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Feasyseek&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/easyseek">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Feasyseek&type=date&legend=top-left)
