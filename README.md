<img src="./nyc-ledge-clean.gif" alt="Working on a laptop on a ledge above Manhattan at night" width="100%" />

# Hi, I'm Vijay.

### I'm an ML engineer in New York.

### Some of my code ships in **Microsoft's** ONNX Runtime and **Apple's** MLX.

[Email](mailto:vijayskofficial@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vijay-kapse/)

<br>

## Three things I fixed

### Microsoft
Big numbers were turning into infinity on some ARM chips. Now they come out right. [See the fix](https://github.com/microsoft/onnxruntime/pull/33040)

### Apple
A math function gave wrong answers on whole numbers and never showed an error. Now it's correct. [See the fix](https://github.com/ml-explore/mlx/pull/4625)

### Meta
Preparing a model took 30 seconds every time. After the first run, my change cuts it to half a second. In review. [See the change](https://github.com/pytorch/executorch/pull/23323)

<br>

## Tools I built

### 2,200+ total downloads on PyPI and npm

**[forgot](https://github.com/vijay-kapse/forgot)** warns you before you commit if you left out a file that usually changes with the others.

**[quantcost](https://github.com/vijay-kapse/quantcost)** shows what you lose and gain when you shrink an AI model, measured on your own computer.

**[ClickCron](https://github.com/vijay-kapse/ClickCron)** records something you do in a browser once, then repeats it on a schedule.

<br>

## Research

### Predicting heart disease risk with machine learning
First author. The Royal College of Radiologists Open, 2025. [Read it](https://doi.org/10.1016/j.rcro.2025.100264)

### COMPASS: AI that helps students choose a college major
Co-author. Accepted at the HICSS 2027 conference. I'm presenting it in Hawaii this January.

### How germs survive in hospitals
Co-author. Preprint on medRxiv, 2025. [Read it](https://doi.org/10.1101/2025.10.28.25339026)

<br>

## Background

**Manipal Hospitals:** first hire on a $33 million, government-funded heart disease AI project. I built a team of 8 and we took it to production.

**Subex:** I owned the data behind a product that handles more than 180 million records a day.

**Education:** MS from Binghamton on a full-tuition merit scholarship, and computer science and data science at IIT Madras.

**Patent:** one provisional patent in AI for biotechnology.

**I work with:** Python, C++, TypeScript, PyTorch, ONNX Runtime, MLX and CoreML.

<br>

<details>
<summary><b>Technical details of each fix</b></summary>

<br>

#### ONNX Runtime · Microsoft
**1,024** wrong fp16 outputs in the ARM SVE kernels, fixed by emulating all 16 vector lengths. [#33040](https://github.com/microsoft/onnxruntime/pull/33040)<br>
**32,447** kernel tests CI compiled but never ran. They now gate every PR. [#33052](https://github.com/microsoft/onnxruntime/issues/33052)

#### MLX · Apple
**96/96** integer cases where `logcumsumexp` silently returned a cumulative max. [#4625](https://github.com/ml-explore/mlx/pull/4625)<br>
**1 bit** of state fixed `vmap(irfft)` on odd lengths, a limitation an earlier PR left open. [#4637](https://github.com/ml-explore/mlx/pull/4637)

#### ExecuTorch · Meta
**55x** faster CoreML quantizer. The Meta reviewer built on it to re-enable skipped int8 tests. [#23323](https://github.com/pytorch/executorch/pull/23323)

#### Open
**1.5–2x** faster int8 decode: ONNX Runtime re-dequantized tied lm_head weights on every token. Found with quantcost, fixed upstream, under review. [onnxruntime #33800](https://github.com/microsoft/onnxruntime/pull/33800)

</details>

<br>

### Want to talk? [Email me.](mailto:vijayskofficial@gmail.com)
