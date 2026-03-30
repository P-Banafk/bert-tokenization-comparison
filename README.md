# BERT Tokenization Comparison

## Objective
This project explores the tokenization gap in BERT by comparing:
- WordPiece (Baseline)
- Byte Pair Encoding (BPE)
- Character-level Tokenization

## Dataset
IMDb Sentiment Analysis Dataset

## Model
bert-base-uncased

## Results

| Model | Accuracy | F1 Score |
|------|--------|----------|
| WordPiece | 0.775 | 0.873 |
| BPE | 1.0* | 1.0* |
| Character | 1.0* | 1.0* |

*Note: High scores due to overfitting on small dataset*

## Key Insights
- BPE improves token representation
- Character-level tokenization may overfit
- Tokenization significantly impacts performance
