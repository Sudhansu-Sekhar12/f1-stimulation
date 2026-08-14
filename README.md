# f1-stimulation
F1 Tyre Degradation Simulator
# 🏎️ F1 Tyre Degradation Simulator

[![Live Demo](https://img.shields.io/badge/Live_Demo-Hugging_Face-FF6B6B?style=for-the-badge)](https://huggingface.co/spaces/YOUR_USERNAME/f1-tyre-simulator)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python)](https://www.python.org/)
[![Gradio](https://img.shields.io/badge/Gradio-6.24.0-FF6B6B?style=for-the-badge)](https://gradio.app/)

A physics-based F1 tyre degradation simulator that predicts lap times and optimizes race strategy.

## 🎯 Features

- **Lap Time Prediction** - Predict lap times for C1-C5 compounds
- **Stint Analysis** - Visualize tyre degradation over a stint
- **Race Strategy** - Optimize compound selection and pit stops
- **Compound Comparison** - Compare performance across compounds
- **Interactive Visualizations** - Real-time plots and updates

## 📊 Model

Physics-based model with:
- Temperature sensitivity (±0.04s/°C)
- Tyre wear degradation (0.04s/lap)
- Fuel effect (0.02s/kg)
- Compound characteristics (C1-hard, C5-soft)

## 🚀 Live Demo

Try it live: [Hugging Face Space](https://huggingface.co/spaces/YOUR_USERNAME/f1-tyre-simulator)

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/f1-tyre-simulator.git
cd f1-tyre-simulator

# Install dependencies
pip install -r requirements.txt

# Run locally
python app.py
