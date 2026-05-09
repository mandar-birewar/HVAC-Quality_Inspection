# 🏭 HVAC Quality Inspection System
## Severity-Aware Explainable Industrial Defect Detection

[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/downloads/)
[![PyTorch 2.0+](https://img.shields.io/badge/PyTorch-2.0%2B-red)](https://pytorch.org/)
[![FastAPI](https://img.shields.io/badge/Framework-FastAPI-green)](https://fastapi.tiangolo.com/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

---

## 📋 Overview

A **production-grade HVAC component inspection system** that combines:

- **PatchCore Anomaly Detection**: Unsupervised learning for defect localization
- **Severity Classification**: 4-class severity prediction (Normal, Minor, Moderate, Critical)
- **Explainability**: Heatmap-based localization + natural language explanations
- **Real-time Inference**: GPU-optimized for industrial conveyor speeds (30+ FPS)
- **Scalable Architecture**: Docker/Kubernetes ready with monitoring

### Key Features

✅ **Anomaly Detection** - PatchCore with K-center coreset reduction  
✅ **Severity Classification** - Multi-class severity prediction  
✅ **Explainability** - Gradient-based and attention-based explanations  
✅ **Real-time API** - FastAPI with async support  
✅ **Interactive UI** - Streamlit dashboard  
✅ **GPU Optimization** - Mixed precision + memory efficient  
✅ **Monitoring** - Prometheus metrics + Grafana dashboards  
✅ **Industrial Testing** - Conveyor simulator  
✅ **Production Ready** - Error handling, logging, health checks  

---

## 🚀 Quick Start

### 1. Install Dependencies

```bash
# Clone repository
git clone https://github.com/yourorg/hvac-inspection.git
cd hvac-inspection

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt