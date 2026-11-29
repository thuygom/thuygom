<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/thuygom/thuygom/main/assets/profile/cover.svg#still">
  <img src="assets/profile/cover.svg" alt="thuygom, Jeonghun Kim. An amber-lit silver bear beside a typing line: speech to text, cards to contacts, questions to SQL." width="100%">
</picture>

# Hi, I'm Jeonghun 👋

I build speech and document tools at ISPark and publish model experiments as **bandlagom**.

[Hugging Face](https://huggingface.co/bandlagom) · [LinkedIn](https://www.linkedin.com/in/jeonghun-kim-a68676395/) · [Portfolio](https://portfolio.jhkim3ispark.work)

**TieMing**, the product I work on, turns Korean meeting recordings into speaker-attributed transcripts and business cards into contacts. [Try the demo](https://portfolio-tieming.jhkim3ispark.work)

## 🚀 On my workbench

- **Paper Studio MCP** lets a writer and an agent edit the same LaTeX paper with revision checks. [Compile a paper](https://github.com/thuygom/paper-studio-mcp#start-with-docker)
- **DuCK** reopens a clinical prediction when the same finding supports two readings. [Run the kidney example](https://github.com/thuygom/DuCK#try-the-kidney-example)
- **Applied Opt** measures whether a change to an AI pipeline helps the person waiting, with output checks and per-case latency. [Run the demo](https://github.com/thuygom/applied-opt#start-locally)
- **Overlay AI Data Gateway** checks document permissions again just before an answer goes out. [Explore the gateway](https://github.com/thuygom/overlay-ai-gateway)
- **Sephirot** maps the way to a goal as two mirrored knowledge graphs, one for what must become true and one for how each part fails. It is the thought DuCK grew out of. [Build the example](https://github.com/thuygom/Sephirot#build-the-example) · [The mirror at work](https://github.com/thuygom/Sephirot#the-mirror-at-work-duck)

## 🐻 Gom series

*Gom* is Korean for bear. A bear forages, then digests, and the first two tools research a company the same way. They are built to run **under data governance**, because careless collection gets a company IP blocked and its accounts suspended.

- **forage** finds public evidence about a company through official search APIs, then collects pages with robots checks, per-host delays and a rest for any host that refuses, all on by default. [Read the risks first](https://github.com/thuygom/forage#위험과-책임-있는-사용) · [Claude skill](https://github.com/thuygom/forage/tree/main/skills/forage)
- **digest** turns that evidence into a quarterly company report in which every claim carries a quotation checked against its source. [Quick start](https://github.com/thuygom/digest#quick-start) · [Claude skill](https://github.com/thuygom/digest/tree/main/skills/digest)
- **GomAutoOntology** runs NVIDIA Auto Ontology on a small synthetic PostgreSQL schema and reads the stored model back. It also carries session-context, my skill for tracing what an agent session did from its own logs. [Reproduce the run](https://github.com/thuygom/GomAutoOntology#직접-실행-재현) · [Claude skill](https://github.com/thuygom/GomAutoOntology/tree/main/skills/session-context)

`Python` · `PyTorch` · `FastAPI` · `PostgreSQL` · `Docker` · `Linux`

**GitHub contributions** · [Past 12 months](https://github.com/thuygom?tab=overview#js-contribution-activity-description) · [2026 calendar year](https://github.com/thuygom?tab=overview&from=2026-01-01&to=2026-12-31#js-contribution-activity-description)

<details>
<summary><b>🔎 Engineering notes</b> · TieMing, DuCK, Paper Studio, Overlay, Applied Opt, Forage and Digest</summary>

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

### Forage and Digest · Company research under data governance

[last30days](https://github.com/mvanhorn/last30days-skill) is an excellent skill for researching a topic across communities, and it showed me how well research fits an agent skill. Forage and Digest are my B2B take on that idea. The setting changes the problem. On a company network, careless collection gets the company IP blocked and the accounts used for it suspended, and everyone who shares them pays.

Forage keeps request rate, block signals and usage records under the code's control. It checks robots.txt by default, spaces requests per host, and rests a host after repeated refusals. Digest then writes a quarterly company report in which each claim carries a quotation checked against the stored source, and it withholds a report that fails its checks. Some paths in both projects leave those defaults, such as stealth browser engines and collection with robots checks off. Each README lists them with the risk, and each project ships a Claude skill that keeps an agent inside the defaults. [Forage](https://github.com/thuygom/forage) · [Digest](https://github.com/thuygom/digest)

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
