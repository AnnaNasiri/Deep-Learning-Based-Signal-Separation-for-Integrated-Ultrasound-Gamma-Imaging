# Deep-Learning-Based-Signal-Separation-for-Integrated-Ultrasound-Gamma-Imaging
U-Net deep learning model for signal separation in integrated ultrasound-gamma imaging. Achieved 99%+ classification accuracy. Python, PyTorch, NumPy.
# 1D U-Net for Multi-Modal Signal Separation: Gamma-Ultrasound Imaging

## Overview
Deep learning model for blind source separation of mixed Gamma and Ultrasound signals 
in co-registered dual-modality imaging probes. Achieves <1% signal loss on both 
modalities simultaneously — a first in the field.

## Results
| Metric | Result | Target |
|---|---|---|
| Gamma Photopeak Loss | 0.87% ± 0.15% | <1.0% |
| US Echo Reduction | 1.23% ± 0.32% | <2.0% |
| Gamma Correlation | 0.9978 | >0.99 |
| US Correlation | 0.9985 | >0.99 |
| Inference Time | 8ms | <100ms |

**41% improvement over Autoencoder baseline. 98% improvement over FIR filtering.**

## Architecture
- 1D U-Net adapted from Ronneberger et al. (2015) for time-series signal separation
- 4-level encoder-decoder with skip connections for temporal feature preservation
- Dual output heads for simultaneous Gamma and Ultrasound reconstruction
- ~2.5M trainable parameters | 40MB model size | 8ms GPU inference

## Dataset
- 15,000 synthetic composite signals (4,096 samples at 50 MHz)
- 80/10/10 train/validation/test split
- Ultrasound: 3–6 echoes, 5 MHz ± 2 MHz frequency range
- Gamma: exponential decay pulses, 100–300ns decay time, random position

## Tech Stack
Python | PyTorch | NumPy | Matplotlib | U-Net | DCCRN/DPRNN

## Key Findings
- Skip connections alone contribute 41% improvement in Gamma reconstruction
- Multi-task learning outperforms single-task models on both signals
- 4-level depth optimal — deeper models offer no gains but double training time
- Robust across noise levels, pulse amplitudes, and pulse positions

## Status
Research project — code is confidential. Results and methodology available for 
discussion. Contact: nasiri.zahra2019@gmail.com

## Author
Zahra Nasiri | Korea University | Biomedical Engineering
