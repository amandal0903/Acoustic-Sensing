# Acoustic Sensing

**Reading facial expressions with sound instead of a camera.**

A phone plays a near-ultrasound chirp, records what bounces back off your face, and uses the reflection to work out your expression. No camera, no extra hardware.

## 📄 The paper

This B.Tech project at IIT Kharagpur was early work on the idea we later published at **CHI 2023** (CORE A\*):

> **[ExpresSense: Exploring a Standalone Smartphone to Sense Engagement of Users from Facial Expressions Using Acoustic Sensing](https://arxiv.org/abs/2301.06762)**<br/>
> Pragma Kar, Shyamvanshikumar Singh, Avijit Mandal, Samiran Chattopadhyay, Sandip Chakraborty

ExpresSense was tested in lab and large-scale studies, reaching about 75% accuracy across basic expressions.

## How it works

```mermaid
---
config:
  look: handDrawn
---
flowchart LR
  A[Phone speaker] -->|inaudible chirp| B[Face]
  B -->|reflection| C[Microphone]
  C --> D[Signal analysis]
  D --> E[Expression]
```

## What's here

| Path | What it is |
| :-- | :-- |
| `FacialExpressionDetector/` | Android app that generates chirps and records the reflections |
| `ios-app/` | iOS prototype |
| `src/` | Notebooks and TensorFlow Lite model for the camera-based baseline |
| `Reports/` | Project report and slides |

## Cite

```bibtex
@inproceedings{kar2023expressense,
  title     = {ExpresSense: Exploring a Standalone Smartphone to Sense Engagement of Users from Facial Expressions Using Acoustic Sensing},
  author    = {Kar, Pragma and Singh, Shyamvanshikumar and Mandal, Avijit and Chattopadhyay, Samiran and Chakraborty, Sandip},
  booktitle = {Proceedings of the 2023 CHI Conference on Human Factors in Computing Systems},
  year      = {2023}
}
```
