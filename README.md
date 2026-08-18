# Abstractive Text Summarization with BART

基于 BART 的抽象式文本摘要实现 —— 模型微调、生成与评估全流程 Notebook。

> Group project (CDS547) · Lingnan University

## 内容

- `bart_summarization.ipynb`：完整实验流程 —— 数据准备、BART 模型加载与微调、摘要生成、效果分析
- `docs/final-report.pdf`：项目报告
- `docs/presentation.pptx`：演示文稿

## 快速开始

```bash
pip install transformers datasets evaluate torch
jupyter notebook bart_summarization.ipynb
```

建议在 GPU 环境（Colab / 本地 CUDA）运行。

## 相关项目

- [Intelligent-Text-Summarization-System](https://github.com/zxzhaojunyao/Intelligent-Text-Summarization-System) —— 本研究的工程化落地：多模型、多输入格式的摘要系统

## License

For educational and portfolio purposes.
