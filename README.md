# Document Layout Transformer 📄🤖

An advanced framework for **Document Intelligence** that leverages Vision Transformers (ViT) and LayoutLMv3 to perform high-fidelity layout analysis and structured data extraction from complex, non-standard documents.

## 🌟 Overview
Traditional OCR often fails to capture the spatial and visual relationships in complex forms. This project implements a **Vision-first** approach to "read" documents, detecting tables, headers, and key-value pairs with coordinate-aware embeddings.

## 🚀 Key Features
- **Hierarchical Layout Analysis:** Detects nested structures in forms and invoices.
- **Multimodal Embeddings:** Combines visual features (ResNet/ViT) with textual context.
- **Table-to-JSON:** High-precision extraction of tabular data into machine-readable formats.
- **Inference Pipeline:** Optimized for real-time document processing.

## 🛠️ Tech Stack
- **Models:** LayoutLMv3, DiT (Document Image Transformer), Detectron2.
- **Libraries:** Transformers, PyTorch, OpenCV, PyMuPDF.

## 📦 Quick Start
```bash
pip install -r requirements.txt
python inference.py --image invoice.jpg --output data.json
```