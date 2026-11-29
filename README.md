# Hi, I'm thuygom 👋

[![Hugging Face · bandlagom](https://img.shields.io/badge/Hugging_Face-bandlagom-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/bandlagom)
[![LinkedIn · Jeonghun Kim](https://img.shields.io/badge/LinkedIn-Jeonghun_Kim-0A66C2?style=flat-square)](https://www.linkedin.com/in/jeonghun-kim-a68676395/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Jeonghun_Kim-36404A?style=flat-square)](https://portfolio.jhkim3ispark.work)

I'm Jeonghun Kim. I build speech and document tools at ISPark, from choosing models for Korean meeting audio to writing the inference APIs that run them on GPUs. Here you'll also find tools I use to work with agents, from editing a LaTeX paper to timing two versions of an AI pipeline.

## 🎙️ What I'm building at work

On **TieMing**, I work on three ways to get information into and out of a customer record. Business-card OCR turns a photo into contact details. Speech recognition and speaker diarization turn a Korean meeting recording into a transcript that shows who said what. Natural-language queries let someone ask about a customer before the next call. [Try the demo](https://portfolio-tieming.jhkim3ispark.work) · [Development notes and product screens (Korean)](https://github.com/thuygom/thuygom/blob/main/TieMing.md)

![A business card in a scanning frame, a microphone beside a waveform, and a table of data represent the three parts of my work on TieMing.](assets/profile/research-desk.webp)

## 🛠 Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cpytorch%2Cfastapi%2Cpostgres%2Cdocker%2Clinux&amp;theme=dark">
  <img src="https://skillicons.dev/icons?i=py%2Cpytorch%2Cfastapi%2Cpostgres%2Cdocker%2Clinux&amp;theme=light" alt="Python, PyTorch, FastAPI, PostgreSQL, Docker, Linux" width="300">
</picture>

Most of my model experiments are in Python and PyTorch. On the service side, I work with FastAPI, PostgreSQL, and Docker on Linux. For an example that crosses that boundary, follow a search from the API handler into the retrieval code. [Gateway source](https://github.com/thuygom/overlay-ai-gateway/tree/main/Agentar/src/gateway)

## 🚀 Projects

### DuCK · Selective review of clinical predictions

A high creatinine reading can fit both acute kidney failure and a patient's chronic baseline. DuCK encodes that conflict in rules, retrieves earlier measurements, and gives a reviewer the evidence to keep or revise the original prediction. The kidney example lets you inspect both interpretations with Python's standard library and no patient data. [Run the example](https://github.com/thuygom/DuCK#try-the-kidney-example)

### Paper Studio MCP · A LaTeX workspace for a writer and an agent

I can edit a paragraph in the browser while an MCP client works on the same paper. Each edit carries the file revision the editor last read. If my paragraph has changed in the meantime, the agent gets a conflict and can reread it. The resulting PDF is tied to the source snapshot used for that build. [Start the workspace](https://github.com/thuygom/paper-studio-mcp#start-with-docker) · [MCP editing tools](https://github.com/thuygom/paper-studio-mcp/blob/main/docs/mcp.md)

### Overlay AI Data Gateway · Permission-aware retrieval

A document can be accessible when a search runs and restricted by the time the answer is ready. The gateway queries PostgreSQL under the requesting user's permissions, then checks the cited document chunks again before returning the answer. The offline tests let you explore that behavior without a model server. [Explore the gateway](https://github.com/thuygom/overlay-ai-gateway)

### Applied Opt · Measuring changes to AI pipelines

Would moving two calls into parallel actually help the person waiting for the result? Applied Opt compares baseline and candidate runs, then checks output assertions and per-case latency. Its local demo uses synthetic delays so you can inspect the traces and quality checks without paying for model calls. [Run the demo](https://github.com/thuygom/applied-opt#start-locally)

## 🤗 A model you can inspect

For one distillation experiment, I kept a Qwen3-8B encoder frozen and trained a small projection head on the choice probabilities produced by Jev. The published weights are the head itself. I trained it on 1,889 verdict questions. On held-out cases, it picked the teacher's top choice 76.05% of the time. The companion dataset contains 56 cases derived from the public MIMIC-IV Demo, with each case assigned entirely to one split. It includes the teacher's choice distributions so you can inspect what the head learned from. [Verdict head](https://huggingface.co/bandlagom/clm8b-treet-kd-verdict-demo) · [Choice dataset](https://huggingface.co/datasets/bandlagom/treet-kd-choice-demo)

## ⌨️ Try Solo-API locally

Solo-API exposes a business operation through a registered SQL statement. With Python 3.11+, you can inspect the tool catalog and read a demo account's task list from a local SQLite database in a fresh checkout.

```sh
git clone --depth 1 https://github.com/thuygom/Solo-API.git
cd Solo-API/reference
python3 -m solo.demo catalog mcp
python3 -m solo.demo call task_list '{}' --account acct-a
```

On a fresh database, the task list is empty. To see how the account and statement are chosen, start with the [reference implementation](https://github.com/thuygom/Solo-API/blob/main/reference/solo/demo.py).

<details>
<summary>📊 GitHub activity</summary>

<a href="https://github.com/thuygom?tab=repositories">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=thuygom&amp;hide_rank=true&amp;hide_title=true&amp;hide=stars%2Cissues%2Ccontribs&amp;show_icons=true&amp;line_height=24&amp;card_width=310&amp;theme=github_dark&amp;hide_border=true">
    <img src="https://github-readme-stats.vercel.app/api?username=thuygom&amp;hide_rank=true&amp;hide_title=true&amp;hide=stars%2Cissues%2Ccontribs&amp;show_icons=true&amp;line_height=24&amp;card_width=310&amp;hide_border=true" alt="GitHub commits over the past year and total pull requests by thuygom" width="310">
  </picture>
</a>

[Browse all my repositories](https://github.com/thuygom?tab=repositories)

</details>
