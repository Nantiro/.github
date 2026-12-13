# Nantiro

**Fast, exact AI that runs on the devices people already own.**

We build 1.58-bit (ternary) language models and our own CPU engines for them. No GPU and no cloud: the model
runs on a normal laptop, and it gives bit-for-bit the same answers on every Mac and PC.

### Results

Measured on the CPU, greedy decoding, tokens per second while writing an answer.

| Model and device | Nantiro | Compared with |
|---|---:|---|
| Nantiro-150M, Apple M2 | **1,225 tok/s** | SmolLM2-135M on llama.cpp: 331 tok/s (**3.7×**) |
| Nantiro-150M, Intel Core i5-1335U laptop (Windows) | **820 tok/s** | SmolLM2-135M on llama.cpp: 226 tok/s (**3.6×**) |
| Nantiro-150M, energy per token, Apple M2 | **0.0144 J** | SmolLM2-135M on llama.cpp: 0.0543 J (**3.8× more**) |
| Microsoft BitNet b1.58 2B4T, Apple M2 | **82.2 tok/s** | Microsoft's bitnet.cpp: 30.4 tok/s (**2.7×**) |
| Same tokens as a float64 reference (BitNet 2B4T, 13 prompts × 128 tokens) | **1,664 / 1,664** | bitnet.cpp: 645 / 1,664 |

Our engines' speed and exactness can be re-checked on your own computer with one command (`bash mac/speed.sh`,
or `windows\speed.bat` for Nantiro-150M on Windows). Full details, dates and test machines are on the model cards.

### Try it

- **[Nantiro-150M-5.6B](https://huggingface.co/Nantiro/Nantiro-150M-5.6B)**: our own chat model, trained from
  scratch on 5.6B tokens. Mac (Apple silicon) and Windows (Intel) launchers.
  Code and releases: [Nantiro/nantiro-150m](https://github.com/Nantiro/nantiro-150m)
- **[BitNet b1.58 2B4T on the Nantiro engine](https://huggingface.co/namanvr/bitnet-b1.58-2B-4T-nantiro-engine)**:
  Microsoft's model, unchanged weights, on our engine. Mac (Apple M2 or newer).
  Tests, float64 reference and releases: [Nantiro/bitnet-b1.58-2b-engine](https://github.com/Nantiro/bitnet-b1.58-2b-engine)

| Device | Launcher |
|---|---|
| Mac with Apple silicon | Ready |
| Windows, Intel CPU | Ready (Nantiro-150M) |
| Linux, NVIDIA RTX and Blackwell GPUs | In progress |

Nantiro-150M and our engines and launchers are free for noncommercial use (BitNet 2B4T's weights stay under
Microsoft's MIT licence). For commercial use, contact us at [nantiro.com](https://nantiro.com).
