<img src="assets/header.svg" alt="Alperen Berke Çetinkaya, computer engineer: embedded, AI agents, vision" width="100%">

I am a computer engineer who recently graduated. I build small tools for firmware, coding agents and computer vision, and I work on search in Turkish legal texts.

## Research

**[TurkLegalRAG](https://doi.org/10.1109/UBMK71847.2026.11745244)** (IEEE UBMK 2026, first author): a dataset and a search pipeline that find the right article of Turkish law for a question asked in plain Turkish. The right article is in the first ten results for 95.3% of 446 test questions.

[![downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhuggingface.co%2Fapi%2Fdatasets%2FCtnkyaABC%2Fturkish-law-corpus&query=%24.downloads&label=downloads%20last%20month&logo=huggingface&color=ff9d00)](https://huggingface.co/datasets/CtnkyaABC/turkish-law-corpus) The data is open on Hugging Face: [**turkish-law-corpus**](https://huggingface.co/datasets/CtnkyaABC/turkish-law-corpus), 106 statutes in 16,001 passages, 5,011 question and answer pairs and the test set.

**[Transformative Technologies in Neurosurgery](https://doi.org/10.1109/IISEC69317.2026.11418476)** (IEEE IISEC 2026, second author): a systematic review of 18 studies on deep learning for brain MRI segmentation and on extended reality in the operating room.

## Tools

<a href="https://axelabc00.github.io/demli/"><img src="assets/demli.jpg" alt="Demli: four glasses of Turkish tea on a copper tray, each labelled with a Claude Code session; one glass for every session" width="100%"></a>

[**Demli**](https://github.com/AxelABC00/demli) shows your open Claude Code sessions as glasses of tea on your Mac's desktop. A spoon taps the glass when Claude is waiting for you, and steam means the prompt cache is still warm. [Try the tray in your browser](https://axelabc00.github.io/demli/) (Swift, three.js).

<a href="https://github.com/AxelABC00/flashcut"><img src="assets/flashcut.svg" alt="flashcut: a flash chip loses power in the middle of a write; naive: FAIL 60 of 67, logstore: PASS 28,612 checked" width="100%"></a>

[**flashcut**](https://github.com/AxelABC00/flashcut) cuts the power at every flash write of your storage code, on your PC, and shows which cut loses data (C99).

<a href="https://github.com/AxelABC00/fwdelta"><img src="assets/fwdelta.svg" alt="fwdelta: two firmware builds as memory maps; the new one is 432 bytes larger and vTaskDelete added 352 of them" width="100%"></a>

[**fwdelta**](https://github.com/AxelABC00/fwdelta) tells you, your CI or your coding agent what made the firmware grow (Python, MCP).

<a href="https://github.com/AxelABC00/gozcu"><img src="assets/gozcu.svg" alt="gozcu: session cards on a cork board move between Working and Waiting for you" width="100%"></a>

[**gozcu**](https://github.com/AxelABC00/gozcu) is a live board of your Claude Code sessions: who is working, who is waiting for you, and what they asked (Node.js).

## Open data

<a href="https://axelabc00.github.io/borc-haritasi/?dil=en"><img src="assets/borc-haritasi.jpg" alt="A map of Türkiye's 81 provinces, coloured by the share of personal loans in legal follow-up in September 2026" width="100%"></a>

[**borc-haritasi**](https://github.com/AxelABC00/borc-haritasi) maps card debt, loans, savings and gold accounts per person in Türkiye's 81 provinces since 2009, in today's money. [Open the map](https://axelabc00.github.io/borc-haritasi/?dil=en) (Python, JavaScript).

## Vision and AI safety

<a href="https://axelabc00.github.io/Avak/"><img src="assets/avak.jpg" alt="Avak: a 3D replay of a drone flight over a roundabout, with a frame around every vehicle the detector found" width="100%"></a>

[**Avak**](https://github.com/AxelABC00/Avak) watches a drone's object detector and says when the drone should stop and wait. [Open the 3D replay](https://axelabc00.github.io/Avak/) (Python, YOLO11, three.js).

| | What it does | Built with |
|---|---|---|
| [**irst-lab**](https://github.com/AxelABC00/irst-lab) · [live demo](https://axelabc00.github.io/irst-lab/) | Compares classical infrared small-target detectors with a tiny CNN, in the browser | JavaScript, PyTorch, ONNX |
| [**TRADES on CIFAR-10**](https://github.com/AxelABC00/Adversarial-Robustness-in-Deep-Learning-A-TRADES-Defense-Implementation-on-CIFAR-10) | Compares a standard and an adversarially trained ResNet18 under attack | PyTorch, Gradio |
| [**target-tracking-suite**](https://github.com/AxelABC00/target-tracking-suite) | Keeps a selected object locked in live video | OpenCV, YOLOv8 |

## Games

Mobile games made with Godot. The first two pages have a small playable piece of the game.

| [Durdanın Tarlaları](https://axelabc00.github.io/) | [Out of Pixels](https://axelabc00.github.io/out-of-pixels/) |
|:---:|:---:|
| <a href="https://axelabc00.github.io/"><img src="assets/durdan.jpg" alt="Durdanın Tarlaları: a farm run by robots" width="400"></a> | <a href="https://axelabc00.github.io/out-of-pixels/"><img src="assets/out-of-pixels.jpg" alt="Out of Pixels: an arrow puzzle with a secret" width="400"></a> |
| Run a farm with stubborn robots | An arrow puzzle that starts out calm |

Also: [TAŞKULE](https://axelabc00.github.io/taskule-site/), stacking stones that panic.
