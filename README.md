# 👉🏻 C<sup>3</sup> Benchmark 👈🏻

🌐 <a href="https://step-out.github.io/C3-web" target="_blank">Website</a>  •  🤗 <a href="https://huggingface.co/datasets/ChengqianMa/C3" target="_blank">Hugging Face</a>  •  📃 <a href="https://arxiv.org/abs/2507.22968" target="_blank">arXiv Paper</a>  •  🔥 <a href="https://docs.vllm.ai/projects/vllm-omni/en/latest/cli/bench/serve/#c3-spoken-dialogue-benchmark" target="_blank">vLLM-Omni Benchmark</a>  •  ⚡ <a href="https://github.com/sgl-project/sglang-omni/blob/main/benchmarks/README.md#c3-bilingual-complex-spoken-dialogue-benchmark" target="_blank">SGLang-Omni Benchmark</a>

## 📰 News

- **December 2026**: C3 is officially integrated into **[vLLM-Omni](https://github.com/vllm-project/vllm-omni)** ([PR #11343](https://github.com/vllm-project/vllm-omni/pull/11343) · [Official Docs](https://docs.vllm.ai/projects/vllm-omni/en/latest/cli/bench/serve/#c3-spoken-dialogue-benchmark)) via `vllm bench serve --omni --dataset-name c3` and `vllm bench c3 --omni` — see [Evaluate with vLLM-Omni](#-evaluate-with-vllm-omni) below.
- **December 2026**: C3 is officially integrated into **[SGLang-Omni](https://github.com/sgl-project/sglang-omni)** ([PR #4769](https://github.com/sgl-project/sglang-omni/pull/4769) · [PR #4992](https://github.com/sgl-project/sglang-omni/pull/4992) · [Benchmark Guide](https://github.com/sgl-project/sglang-omni/blob/main/benchmarks/README.md#c3-bilingual-complex-spoken-dialogue-benchmark)) for one-command `/v1/chat/completions` evaluation — see [Evaluate with SGLang-Omni](#-evaluate-with-sglang-omni) below.
- **August 21, 2025**: C3 Benchmark has been accepted to **EMNLP 2025 main conference**.

## ✨ Key Features

* 🌍 **Bilingual Coverage**: Comprehensive evaluation in both English and Chinese.

* 🎯 **Real-world Complexity**: Based on empirical analysis of actual spoken dialogues, covering 1,079 instances with 1,586 audio-text paired samples.

* 💪 **LLM-based Automatic Evaluation**: Reliable evaluation with >0.87 correlation to human judgments using GPT-4o and DeepSeek-R1. See [prompts.md](prompts.md) for evaluation prompts.
* 🎵 **End-to-End Focus**: Specifically designed for end-to-end spoken dialogue models, considering crucial phonological features.

* 📊 **Challenging Benchmark** (as of 29 July 2025): Comprehensive evaluation of 10 leading SDMs reveals the benchmark’s difficulty. Top scores reach only 40.08 % (Chinese) and 55.68 % (English).

## 🔥 Evaluate with vLLM-Omni

C3 is natively merged into **[vLLM-Omni](https://github.com/vllm-project/vllm-omni)** ([PR #11343](https://github.com/vllm-project/vllm-omni/pull/11343)) under `vllm bench` (`vllm bench serve --omni --dataset-name c3` for online serving + post-timing judging, and `vllm bench c3 --omni {prepare,evaluate,summarize}` for dataset preparation and offline re-scoring):

- **Official Documentation**: [`docs.vllm.ai/.../cli/bench/serve/#c3-spoken-dialogue-benchmark`](https://docs.vllm.ai/projects/vllm-omni/en/latest/cli/bench/serve/#c3-spoken-dialogue-benchmark) · [`docs/cli/bench/serve.md`](https://github.com/vllm-project/vllm-omni/blob/main/docs/cli/bench/serve.md#c3-spoken-dialogue-benchmark)
- **Evaluation CLI & Modules**: [`vllm_omni/entrypoints/cli/benchmark/c3.py`](https://github.com/vllm-project/vllm-omni/blob/main/vllm_omni/entrypoints/cli/benchmark/c3.py) · [`vllm_omni/benchmarks/c3/serving.py`](https://github.com/vllm-project/vllm-omni/blob/main/vllm_omni/benchmarks/c3/serving.py) · [`vllm_omni/benchmarks/c3/judge.py`](https://github.com/vllm-project/vllm-omni/blob/main/vllm_omni/benchmarks/c3/judge.py) · [`vllm_omni/benchmarks/c3/metrics.py`](https://github.com/vllm-project/vllm-omni/blob/main/vllm_omni/benchmarks/c3/metrics.py) · [`vllm_omni/benchmarks/c3/dataset.py`](https://github.com/vllm-project/vllm-omni/blob/main/vllm_omni/benchmarks/c3/dataset.py) · [`vllm_omni/benchmarks/c3/prompts.py`](https://github.com/vllm-project/vllm-omni/blob/main/vllm_omni/benchmarks/c3/prompts.py)

```bash
# 1. (Optional) Pre-fetch and verify the pinned ChengqianMa/C3 snapshot + SHA256SUMS
vllm bench c3 --omni prepare --output-dir ./c3_data

# 2. Start a vLLM-Omni server (Qwen3-Omni or MiniCPM-o 4.5)
vllm serve Qwen/Qwen3-Omni-30B-A3B-Instruct --omni --port 8091
# For MiniCPM-o 4.5 (raise stage-0 audio limit for up-to-16-turn C3 dialogues):
# vllm serve openbmb/MiniCPM-o-4_5 --omni --port 8091 --trust-remote-code \
#     --stage-overrides '{"0":{"limit_mm_per_prompt":{"audio":16}}}'

# 3a. Smoke test on --c3-mini (2 instances per subtask = 42 automated items)
vllm bench serve --omni \
    --backend openai-chat-omni \
    --endpoint /v1/chat/completions \
    --base-url http://127.0.0.1:8091 \
    --model Qwen/Qwen3-Omni-30B-A3B-Instruct \
    --dataset-name c3 \
    --dataset-path ./c3_data \
    --c3-mini \
    --c3-output-dir ./results/c3_mini_qwen3_omni \
    --max-concurrency 4 \
    --num-warmups 0 \
    --ready-check-timeout-sec 0

# 3b. Full automated C3 evaluation (1,045 automated instances: 744 EN + 301 ZH) with post-timing judging
vllm bench serve --omni \
    --backend openai-chat-omni \
    --endpoint /v1/chat/completions \
    --base-url http://127.0.0.1:8091 \
    --model Qwen/Qwen3-Omni-30B-A3B-Instruct \
    --dataset-name c3 \
    --dataset-path ./c3_data \
    --c3-scope automatic \
    --c3-output-dir ./results/c3_auto_qwen3_omni \
    --max-concurrency 4 \
    --num-warmups 0 \
    --ready-check-timeout-sec 0 \
    --c3-evaluate \
    --c3-judge-base-url http://127.0.0.1:30000/v1 \
    --c3-judge-model Qwen/Qwen3-235B-A22B-Instruct-2507 \
    --save-result
```

Online serving and LLM judging can also be decoupled so model and judge servers never need to hold GPU memory simultaneously (`vllm bench c3 --omni evaluate --output-dir ... --judge-base-url ... --judge-model ...` and `vllm bench c3 --omni summarize --output-dir ...`), and `--c3-scope full --c3-modalities text,audio` retains generated audio under `<c3-output-dir>/generated_audio/` for the `34` human-scored phonological speech-generation items (`--manual-annotations`).

## ⚡ Evaluate with SGLang-Omni

C3 is natively merged into **[SGLang-Omni](https://github.com/sgl-project/sglang-omni)** ([PR #4769](https://github.com/sgl-project/sglang-omni/pull/4769)) for end-to-end evaluation of live `/v1/chat/completions` Spoken Dialogue Model servers:

- **Benchmark Documentation**: [`benchmarks/README.md#c3-bilingual-complex-spoken-dialogue-benchmark`](https://github.com/sgl-project/sglang-omni/blob/main/benchmarks/README.md#c3-bilingual-complex-spoken-dialogue-benchmark)
- **Evaluation CLI & Modules**: [`benchmarks/eval/benchmark_omni_c3.py`](https://github.com/sgl-project/sglang-omni/blob/main/benchmarks/eval/benchmark_omni_c3.py) · [`benchmarks/tasks/c3.py`](https://github.com/sgl-project/sglang-omni/blob/main/benchmarks/tasks/c3.py) · [`benchmarks/metrics/c3.py`](https://github.com/sgl-project/sglang-omni/blob/main/benchmarks/metrics/c3.py) · [`benchmarks/dataset/c3.py`](https://github.com/sgl-project/sglang-omni/blob/main/benchmarks/dataset/c3.py)
- **Judge Config Template**: [`benchmarks/configs/c3_judges.example.json`](https://github.com/sgl-project/sglang-omni/blob/main/benchmarks/configs/c3_judges.example.json)

```bash
# 1. Start an SGLang-Omni server (e.g., Qwen3-Omni on port 8000)
python -m sglang_omni.cli serve \
    --model-path Qwen/Qwen3-Omni-30B-A3B-Instruct \
    --text-only --port 8000

# 2a. Smoke test on c3-mini (2 instances per subtask = 42 automated items)
python -m benchmarks.dataset.prepare --dataset c3-mini --local-dir benchmarks/cache/c3_mini
python -m benchmarks.eval.benchmark_omni_c3 \
    --dataset-root benchmarks/cache/c3_mini \
    --output-dir benchmarks/results/c3_mini_qwen3_omni \
    --mini \
    --model Qwen/Qwen3-Omni-30B-A3B-Instruct \
    --base-url http://127.0.0.1:8000 \
    --judge-config benchmarks/configs/c3_judges.example.json

# 2b. Full automated C3-Auto evaluation (1,045 automated instances: 744 EN + 301 ZH)
python -m benchmarks.dataset.prepare --dataset c3 --local-dir benchmarks/cache/c3
python -m benchmarks.eval.benchmark_omni_c3 \
    --dataset-root benchmarks/cache/c3 \
    --output-dir benchmarks/results/c3_auto_qwen3_omni \
    --scope auto \
    --model Qwen/Qwen3-Omni-30B-A3B-Instruct \
    --base-url http://127.0.0.1:8000 \
    --judge-config benchmarks/configs/c3_judges.example.json
```

Phases can also be decoupled via `--phase {generate,judge,score}` so model and LLM judge servers never need to hold GPU memory simultaneously, and `--scope full --modalities text,audio` exports WAVs for the `34` human-scored phonological generation items (`--manual-generation-annotations` during `--phase score`).

## 🚀 Standalone Evaluation Usage

<!-- > [!Important]
> 🔥 **Limited Time Offer!** We can help you run the evaluation script (Step 2 & 3 below) for your SDM's result on our benchmark, free of charge until Sept. 1, 2025. After that, you can run the evaluation independently. To participate, email chengqianma@yeah.net with the results of Step 1 and use the subject: `[C3Bench Evaluation] - [Model_Name]` -->

1. **Prepare Data**: 
   - Download the [C3 dataset](https://huggingface.co/datasets/ChengqianMa/C3) to `reference_path`
   - Organize your SDM responses in `answer_path` with the structure as the [ResponseStructure](ResponseStructure.md)

2. **Run Evaluation**:
   - Use `evaluate.py` for automatic evaluation (see [EvaluationUsage.md](EvaluationUsage.md))

3. **Calculate Accuracy**:
   - **Calculate**: Use `process_results.py` to generate final accuracy metrics automatically, see [CalculationUsage.md](CalculationUsage.md) for detailed workflow

4. **Submit Results**:
   - Send JSON files from step 3 to chengqianma@yeah.net for [Leaderboard](https://step-out.github.io/C3-web) inclusion with subject `[C3Bench Submission] - [Model_Name]`

## 📖 Citation

If you find [C3Bench](https://github.com/step-out/C3) useful for your research and applications, feel free to give us a star ⭐ or cite us using:

```bibtex
@inproceedings{ma2025c3,
   title={C3: A Bilingual Benchmark for Spoken Dialogue Models Exploring Challenges in Complex Conversations},
   author={Ma, Chengqian and Tao, Wei and Guo, Yiwen},
   booktitle={Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing},
   year={2025},
   publisher={Association for Computational Linguistics},
   doi={10.18653/v1/2025.emnlp-main.1160},
   pages={22789--22807},
   ISBN={979-8-89176-332-6},
}
```

## ⚖️ License

- **Code**: Released under the [MIT License](LICENSE).
- **Dataset**: [`ChengqianMa/C3`](https://huggingface.co/datasets/ChengqianMa/C3) is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
