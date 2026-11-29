# Hi, I'm thuygom 👋

I'm Jeonghun Kim. I build speech and document tools at ISPark and publish model experiments as **bandlagom**.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/thuygom/thuygom/main/assets/profile/workbench-still.svg">
  <img src="assets/profile/workbench.svg" alt="My workbench at TieMing. Korean speech to speaker turns, business cards to contacts, and natural-language questions to SQL." width="800">
</picture>

[![Hugging Face · bandlagom](https://img.shields.io/badge/Hugging_Face-bandlagom-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/bandlagom)
[![LinkedIn · Jeonghun Kim](https://img.shields.io/badge/LinkedIn-Jeonghun_Kim-0A66C2?style=flat-square)](https://www.linkedin.com/in/jeonghun-kim-a68676395/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Jeonghun_Kim-36404A?style=flat-square)](https://portfolio.jhkim3ispark.work)

## 🚀 On my workbench

- **TieMing** turns Korean meeting recordings into speaker-attributed transcripts and business cards into contacts. [Try the demo](https://portfolio-tieming.jhkim3ispark.work)
- **DuCK** reopens a clinical prediction when the same finding supports two readings. [Run the kidney example](https://github.com/thuygom/DuCK#try-the-kidney-example)
- **Paper Studio MCP** lets a writer and an agent edit the same LaTeX paper with revision checks. [Compile a paper](https://github.com/thuygom/paper-studio-mcp#start-with-docker)
- **CLM-8B verdict head** distills a teacher model's choice probabilities into a small head on a frozen encoder. [Weights](https://huggingface.co/bandlagom/clm8b-treet-kd-verdict-demo) · [Dataset](https://huggingface.co/datasets/bandlagom/treet-kd-choice-demo)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cpytorch%2Cfastapi%2Cpostgres%2Cdocker%2Clinux&amp;theme=dark">
  <img src="https://skillicons.dev/icons?i=py%2Cpytorch%2Cfastapi%2Cpostgres%2Cdocker%2Clinux&amp;theme=light" alt="Python, PyTorch, FastAPI, PostgreSQL, Docker, Linux" width="300">
</picture>

## 📊 2026 on GitHub

<a href="https://github.com/thuygom?tab=overview&amp;from=2026-01-01&amp;to=2026-12-31">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=thuygom&amp;commits_year=2026&amp;hide_rank=true&amp;hide_title=true&amp;hide=stars%2Cprs%2Cissues%2Ccontribs&amp;show_icons=true&amp;line_height=24&amp;card_width=190&amp;hide_border=true&amp;theme=github_dark">
    <img src="https://github-readme-stats.vercel.app/api?username=thuygom&amp;commits_year=2026&amp;hide_rank=true&amp;hide_title=true&amp;hide=stars%2Cprs%2Cissues%2Ccontribs&amp;show_icons=true&amp;line_height=24&amp;card_width=190&amp;hide_border=true&amp;theme=default" alt="GitHub commit contributions in 2026" width="304" align="middle">
  </picture>
</a>
<a href="https://github.com/search?q=author%3Athuygom+is%3Apr+is%3Apublic+created%3A2026-01-01..2026-12-31&amp;type=pullrequests"><img src="https://img.shields.io/github/issues-search?query=author%3Athuygom+is%3Apr+is%3Apublic+created%3A2026-01-01..2026-12-31&amp;label=PRs+opened&amp;style=flat-square&amp;color=65569f" alt="Public pull requests opened in 2026" align="middle"></a>

[Open the 2026 contribution calendar ↗](https://github.com/thuygom?tab=overview&from=2026-01-01&to=2026-12-31)

<details>
<summary><b>🔎 Engineering notes</b> · TieMing, DuCK, Paper Studio, Overlay and Applied Opt</summary>

### TieMing · Speech and documents at work

On **TieMing**, I work on three ways to get information into and out of a customer record. Business-card OCR turns a photo into contact details. Speech recognition and speaker diarization turn a Korean meeting recording into a transcript that shows who said what. Natural-language queries let someone ask about a customer before the next call. [Try the demo](https://portfolio-tieming.jhkim3ispark.work) · [Development notes and product screens (Korean)](https://github.com/thuygom/thuygom/blob/main/TieMing.md)

### DuCK · Selective review of clinical predictions

A high creatinine reading can fit both acute kidney failure and a patient's chronic baseline. DuCK encodes that conflict in rules, retrieves earlier measurements, and gives a reviewer the evidence to keep or revise the original prediction. The kidney example lets you inspect both interpretations with Python's standard library and no patient data. [Run the example](https://github.com/thuygom/DuCK#try-the-kidney-example)

### Paper Studio MCP · A LaTeX workspace for a writer and an agent

I can edit a paragraph in the browser while an MCP client works on the same paper. Each edit carries the file revision the editor last read. If my paragraph has changed in the meantime, the agent gets a conflict and can reread it. The resulting PDF is tied to the source snapshot used for that build. [Start the workspace](https://github.com/thuygom/paper-studio-mcp#start-with-docker) · [MCP editing tools](https://github.com/thuygom/paper-studio-mcp/blob/main/docs/mcp.md)

### Overlay AI Data Gateway · Permission-aware retrieval

A document can be accessible when a search runs and restricted by the time the answer is ready. The gateway queries PostgreSQL under the requesting user's permissions, then checks the cited document chunks again before returning the answer. The offline tests let you explore that behavior without a model server. [Explore the gateway](https://github.com/thuygom/overlay-ai-gateway)

### Applied Opt · Measuring changes to AI pipelines

Would moving two calls into parallel actually help the person waiting for the result? Applied Opt compares baseline and candidate runs, then checks output assertions and per-case latency. Its local demo uses synthetic delays so you can inspect the traces and quality checks without paying for model calls. [Run the demo](https://github.com/thuygom/applied-opt#start-locally)

</details>

<details>
<summary><b>🤗 Model lab</b> · Distilling a verdict head on Qwen3-8B</summary>

For one distillation experiment, I kept a Qwen3-8B encoder frozen and trained a small projection head on the choice probabilities produced by Jev. The published weights are the head itself. I trained it on 1,889 verdict questions. On held-out cases, it picked the teacher's top choice 76.05% of the time. The companion dataset contains 56 cases derived from the public MIMIC-IV Demo, with each case assigned entirely to one split. It includes the teacher's choice distributions so you can inspect what the head learned from. [Verdict head](https://huggingface.co/bandlagom/clm8b-treet-kd-verdict-demo) · [Choice dataset](https://huggingface.co/datasets/bandlagom/treet-kd-choice-demo)

</details>

<details>
<summary><b>⌨️ Run Solo-API locally</b> · A SQLite tool call in four commands</summary>

Solo-API exposes a business operation through a registered SQL statement. With Python 3.11+, you can inspect the tool catalog and read a demo account's task list from a local SQLite database in a fresh checkout.

```sh
git clone --depth 1 https://github.com/thuygom/Solo-API.git
cd Solo-API/reference
python3 -m solo.demo catalog mcp
python3 -m solo.demo call task_list '{}' --account acct-a
```

On a fresh database, the task list is empty. To see how the account and statement are chosen, start with the [reference implementation](https://github.com/thuygom/Solo-API/blob/main/reference/solo/demo.py).

</details>
