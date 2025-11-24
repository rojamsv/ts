1. Programmatically Generated Data

5 correlated features

Strong trend + seasonal cycles + random noise

Cross-feature relationships

2000+ time steps

2. Real Dataset Option

Statsmodels datasets

Energy consumption

Financial market indices

Purpose: Mimic real-world non-stationary time series behavior.

 Methodology
1. Data Preparation

Scaling using MinMaxScaler or StandardScaler

Sliding window sequence generation

Train-validation-test split

Custom positional encoding for continuous time indexing

2. Model Architecture

The system uses a Transformer Encoder–Decoder Model, including:

Input Embedding Layer

Sinusoidal Positional Encoding

Multi-Head Self-Attention

Feed-forward network

Add & Normalize residual blocks

Autoregressive decoder for predicting future time steps

Time-series-specialized variants like Informer or Autoformer may also be applied.

 Training Strategy

Optimizer: AdamW

Loss: MSE

Regularization: Dropout + Gradient Clipping

Scheduler: Warm-up + Cosine Annealing

Hyperparameter Sweep:

Sequence length: 48 / 72 / 96

Attention heads: 4 / 8 / 16

Depth: 2–4 layers

Training lasted 50–150 epochs depending on convergence behavior.

 Baseline Models for Comparison

Two strong baselines were included:

1. LSTM Seq2Seq Model

Stacked LSTM encoder-decoder

Tuned with dropout + learning rate schedule

2. SARIMA

Statistical seasonal forecasting baseline

Metrics Used

RMSE

MAE

WAPE

MASE

 Results & Findings

Transformer models outperformed LSTM and SARIMA, especially for long-range forecasting.

Attention allowed better learning of global temporal patterns.

Training stability improved with gradient clipping and learning rate warm-up.

Longer input sequences slightly improved accuracy but increased computation.

Visualization confirmed accurate trend + seasonality reconstruction.

 Conclusion

Attention-based Transformers provide a powerful and efficient approach to multivariate time series forecasting.
Compared to LSTMs and classical models, Transformers:

Capture long-range dependencies

Scale efficiently with input length

Provide better accuracy for complex datasets

Future extensions may include:

Informer / Autoformer / FEDformer

ProbSparse Attention

Multimodal Time-Series Transformers

Explainability using attention heatmaps
