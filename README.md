<div align="center">

# OVO++

**Delayed queries for streaming video question answering, built on OVO-Bench**

<img src="https://img.shields.io/badge/arXiv-Coming%20Soon-b31b1b?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv (soon)">
<img src="https://img.shields.io/badge/Paper-Coming%20Soon-4b4b4b?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Paper (soon)">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey?style=for-the-badge" alt="License"></a>

**arXiv** (soon) &nbsp;|&nbsp; **Paper** (soon) &nbsp;|&nbsp; [**Annotations**](ovopp.json) &nbsp;|&nbsp; [**Videos**](#videos) &nbsp;|&nbsp; [**License**](#license)

</div>

> **TL;DR.** Existing streaming benchmarks ask questions at their annotated times, with the latest supporting frame appearing only a few seconds before the query on average. OVO++ is an extension of OVO-Bench that asks questions two to seven minutes later while preserving the moments they refer to and their answers. Because the intervening video separates each query from its evidence, OVO++ tests delayed access to stored observations.

---

## News

- **[2026.12]** OVO++ v1 is released: 1,277 delayed queries with their query times, answers, and links to the OVO-Bench source questions and videos.

---

## Overview

A delayed query must refer to the same moment as its source question and retain the same answer.

- **Tasks.** We keep the seven perception and backward-tracing tasks from OVO-Bench whose answers are determined by observations up to the original query time. Future-prediction and hallucination-detection tasks are excluded, because subsequent video may reveal the predicted outcome or change whether a question is answerable.
- **Delays.** For an eligible question asked at time `t` in a source video of length `L`, a delayed query is created at `t + d` for each `d ∈ {2, 5, 7}` minutes satisfying `t + d ≤ L`. This constraint ensures that the delay is filled by the continuation of the source video.
- **Question rewriting.** Questions about a state or activity are rewritten in the past tense with a relative-time expression. Questions about preceding events use "As of about N minutes ago", so that later events cannot change the answer. The original answer options and correct answer are preserved.
- **Checks.** Automatic checks confirm that each eligible delay occurs once and that the options and answer indices are unchanged. Every rewritten question was also reviewed by hand. The review verified that the question refers to the original moment or to the state as of that moment, that the original correct option remains correct, and that no option conflicts with the revised tense in a way that changes the answer.

Applying the duration constraint yields **1,277 delayed queries from 699 original questions across 269 source videos**.

### Statistics

Query counts by task and delay:

| Delay | OCR | ACR | ATR | STU | OJR | EPM | ASI | All |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 2 min | 108 | 65 | 79 | 119 | 132 | 128 | 68 | 699 |
| 5 min | 61 | 28 | 49 | 68 | 71 | 45 | 25 | 347 |
| 7 min | 40 | 13 | 37 | 57 | 55 | 20 | 9 | 231 |
| **Total** | 209 | 106 | 165 | 244 | 258 | 193 | 102 | **1,277** |

Mean distance from the latest annotated supporting frame to the query:

| Benchmark | Asked at | Questions | Distance (s) |
| --- | --- | :---: | :---: |
| StreamingBench | original time | 3,250 | 1.2 |
| OVO-Bench | original time | 1,181 | 4.0 |
| **OVO++** | +2 min | 699 | 121.6 |
| | +5 min | 347 | 300.6 |
| | +7 min | 231 | 420.7 |
| | all | 1,277 | 224.3 |

Task abbreviations follow OVO-Bench: OCR (optical character recognition), ACR (action recognition), ATR (attribute recognition), STU (spatial understanding), OJR (object recognition), EPM (episodic memory), ASI (action sequence identification).

---

## Annotation Format

[`ovopp.json`](ovopp.json) is a list of 1,277 queries:

```json
{
  "id": "ACR_1215_d120",
  "task": "ACR",
  "ovo_id": 1215,
  "video": "Ego4D/video/f43e2a97-b81b-4271-befd-569552d8129c.mp4",
  "ovo_query_time": 103.0,
  "delay": 120,
  "query_time": 223.0,
  "rewrite": "relative_time",
  "question": "What was he doing about two minutes ago?",
  "options": ["He is connecting the pipe to the interface.", "He is disconnecting the pipe from the interface.",
              "He is inspecting the pipe for any damage.", "He is cleaning the pipe with a cloth."],
  "answer": "He is connecting the pipe to the interface.",
  "gt": 0
}
```

| Field | Description |
| --- | --- |
| `id` | Query id, `{task}_{ovo_id}_d{delay}`. |
| `task` | OVO-Bench task of the source question. |
| `ovo_id` | `id` of the source question in OVO-Bench `ovo_bench_new.json`. |
| `video` | Source video, as the relative path under OVO-Bench `src_videos/`. It is identical to the `video` field of the source question. |
| `ovo_query_time` | Original query time `t` in seconds (the `realtime` field of the source question). |
| `delay` | Delay `d` in seconds: 120, 300 or 420. |
| `query_time` | Delayed query time `t + d` in seconds. The question is revealed at this time. |
| `rewrite` | `relative_time` for questions about a state or activity, `as_of` for questions about preceding events. |
| `question` | Rewritten question. |
| `options`, `answer`, `gt` | Answer options, correct answer text and its index. They are unchanged from the source question. |

---

## Videos

OVO++ releases annotations only. **No video is redistributed.** All queries use the source videos of OVO-Bench, which must be obtained from the official OVO-Bench release:

- GitHub: https://github.com/JoeLeelyf/OVO-Bench (annotation file `data/ovo_bench_new.json`)
- Hugging Face: https://huggingface.co/datasets/JoeLeelyf/OVO-Bench (source videos `src_videos.tar.partaa` to `src_videos.tar.partae`)

Concatenate and extract the source-video archive following the OVO-Bench instructions. Then `video` in `ovopp.json` resolves to `src_videos/<video>`. The pre-chunked videos of OVO-Bench (`chunked_videos`) end at the original query time, so they cannot be used for OVO++.

---

## Evaluation Protocol

Each query is evaluated independently by processing the source video causally from its beginning to `query_time` and revealing the question only at that time. All memory is constructed before the question is revealed. No information from the original question or its answer is carried into the delayed evaluation. We report multiple-choice accuracy over all delayed queries, with each source question contributing once per eligible delay.

For models that take a video file rather than a stream, the source video can be cut at `query_time`, in the same way OVO-Bench cuts its chunked videos:

```bash
ffmpeg -i src_videos/<video> -t <query_time> -c copy -avoid_negative_ts make_zero videos/<id>.mp4
```

---

## License

The OVO++ annotations are released under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)**; see [`LICENSE`](LICENSE).

OVO++ is a derivative of OVO-Bench. The answer options and correct answers are taken unchanged from OVO-Bench, and the delayed questions are rewritten from its questions. OVO-Bench states that it is released under CC BY-NC-SA 4.0. OVO++ is released under the same terms, with attribution to OVO-Bench (see Acknowledgements).

The videos are not part of this release. OVO-Bench states that, by downloading its dataset, the user agrees to adhere to the terms of CC BY-NC-SA 4.0 and the licenses of the source datasets. OVO++ queries draw on source videos that OVO-Bench collects from Ego4D, YouCook2, CrossTask, HiREST, COIN and other sources. Use of these videos is governed by OVO-Bench and by the licenses of their original datasets, not by this release.

---

## Acknowledgements

OVO++ is built on [OVO-Bench](https://github.com/JoeLeelyf/OVO-Bench). We thank its authors for releasing the benchmark.

The BibTeX entry for OVO++ will be added when the paper is public.
