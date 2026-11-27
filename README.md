
# Deepfake Integrity Analyzer
https://frame-truth-lens.lovable.app
> AI-powered video authenticity analysis with Frame-Level Confidence Consistency Analysis (FCCA).

## Project Overview

Deepfake Integrity Analyzer is an AI-powered web application designed to identify potentially manipulated videos using deep learning and computer vision.

The system analyzes selected video frames using a pretrained deepfake detection model and generates an overall authenticity prediction.

Its proposed innovation, Frame-Level Confidence Consistency Analysis (FCCA), examines how prediction confidence changes across video frames. This helps users identify inconsistent predictions and understand when an overall result may be unreliable.

## Key Features

- AI-based deepfake video detection
- Real or Fake prediction with confidence scores
- Frame-Level Confidence Consistency Analysis (FCCA)
- Frame-wise confidence visualization
- Reliability warnings for inconsistent predictions
- Interactive video upload and analysis dashboard

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend processing |
| PyTorch | Deep learning inference |
| OpenCV | Video processing and frame extraction |
| NumPy | Numerical computations |
| Streamlit | Interactive web dashboard |
| Plotly | Confidence graphs and visual reports |

## System Workflow

1. Upload a video through the application.
2. Extract and preprocess selected video frames.
3. Analyze frames using a pretrained deepfake detection model.
4. Generate frame-level predictions and confidence scores.
5. Apply FCCA to identify confidence variations.
6. Display the overall prediction, confidence graph, and reliability warnings.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/deepfake-integrity-analyzer.git
cd deepfake-integrity-analyzer
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

Note: Update the repository URL and application entry point to match your project. Configure the pretrained model weights before running inference.

## Project Objective

To improve the transparency and reliability of AI-based deepfake detection by combining video classification with frame-level confidence consistency analysis.

## Sector

Applied AI & Agentic Intelligence

## Disclaimer

This project is intended for educational and research purposes. Predictions are probabilistic and should not be treated as definitive proof of video authenticity.

## Future Enhancements

- Improved detection across diverse video datasets
- Advanced temporal consistency analysis
- Downloadable analysis reports
- Enhanced model explainability

---

Built for a safer and more trustworthy digital world.
