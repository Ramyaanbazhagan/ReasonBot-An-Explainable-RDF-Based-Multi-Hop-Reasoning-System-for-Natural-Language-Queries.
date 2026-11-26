
# 📚 Decoding Emotions in Literature: NLP and Deep Learning Approaches

An NLP and Deep Learning-based framework for identifying, classifying, and visualizing complex emotions in literary texts using DistilBERT, contextual embeddings, and sliding window segmentation.

## 📌 Project Overview

Literary texts such as poems, novels, and stories express complex emotions through metaphors, symbolism, figurative language, and contextual expressions.

Traditional sentiment analysis methods often struggle to identify these complex emotional patterns.

This project focuses on detecting multiple emotions in literary texts using transformer-based NLP techniques and analyzing how emotional intensity changes throughout the text.

## 🎯 Objectives

- Develop an NLP framework for emotion detection in literary texts.
- Apply DistilBERT for contextual text understanding.
- Identify multiple emotions within literary passages.
- Analyze emotional transitions using sliding window segmentation.
- Visualize emotional intensity and temporal emotion patterns.
- Compare lexicon-based and transformer-based emotion detection.

## ✨ Key Features

- **Text Preprocessing:** Tokenization and stopword removal.
- **Figurative Language Processing:** Handling metaphors and contextual expressions.
- **Contextual Embeddings:** DistilBERT-based text representations.
- **Multi-Label Emotion Classification:** Identify multiple emotions with probability scores.
- **Sliding Window Segmentation:** Analyze emotional changes across text segments.
- **Emotion Visualization:** Heatmaps and line graphs.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| NLP | Natural Language Processing |
| Deep Learning | Transformer Models |
| Pre-trained Model | DistilBERT |
| Model Library | Hugging Face Transformers |
| Dataset | GoEmotions |
| Text Processing | BERT Tokenizer |
| Visualization | Matplotlib, Seaborn |
| Environment | Google Colab, Jupyter Notebook |

## 🧠 Model Architecture

The framework uses DistilBERT contextual embeddings to understand literary text and identify emotional patterns.

**Pre-trained Model:**

`joeddav/distilbert-base-uncased-go-emotions-student`

## ⚙️ Methodology

1. **Input:** Literary text such as poems or passages.
2. **Preprocessing:** Clean and prepare the input text.
3. **Tokenization:** Convert text into tokens using the BERT tokenizer.
4. **Feature Extraction:** Generate contextual representations using DistilBERT.
5. **Emotion Classification:** Predict multiple emotions with probability scores.
6. **Sliding Window Segmentation:** Divide text into overlapping segments to track emotional transitions.
7. **Visualization:** Generate heatmaps and line graphs to represent emotional intensity and changes.

## 🔄 Project Workflow

The complete workflow consists of:

- Literary Text Input
- Text Preprocessing
- BERT Tokenization
- Stopword Removal
- Figurative Language Handling
- Feature Extraction
- Contextual Embeddings
- Sentiment and Relationship Capture
- Emotion Classification
- Multi-Label Emotion Prediction
- Sliding Window Segmentation
- Emotion Visualization

## 📊 Experimental Results

A sample literary poem was processed using lexicon-based and transformer-based approaches.

**Example Emotion Predictions:**

| Emotion | Score |
|---|---:|
| Remorse | 0.19 |
| Amusement | 0.17 |
| Excitement | 0.17 |
| Joy | 0.16 |
| Love | 0.11 |
| Grief | 0.10 |
| Pride | 0.08 |
| Caring | 0.08 |
| Relief | 0.07 |

**Observations:**

- The lexicon-based approach identifies general sentiment.
- The transformer-based approach identifies multiple overlapping emotions.
- Contextual emotion analysis provides a richer understanding of literary texts.

## 📈 Visualizations

The project uses the following visualizations:

- **Emotion Heatmaps:** Represent emotional intensity across text segments.
- **Line Graphs:** Track emotional transitions throughout the literary text.

### Model Architecture

![Model Architecture](architecture.png)

### Project Workflow

![Project Workflow](workflow.png)

### Experimental Results

![Results 1](results-1.png)

![Results 2](results-2.png)

## 🚀 Applications

- Literary and poetry analysis
- Digital humanities
- AI-driven storytelling
- Emotion-aware text analysis
- Computational linguistics
- NLP research

## 🔮 Future Enhancements

- Fine-tuning transformer models on larger literary datasets.
- Improving sarcasm, irony, and metaphor detection.
- Integrating multimodal analysis with audiobook data.
- Developing interactive emotion visualization dashboards.
- Enhancing emotion classification performance.

## 💻 How to Run

### Google Colab

1. Clone or download this repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Install the required libraries.
4. Execute the notebook cells sequentially.
5. Provide literary text for emotion analysis.
6. View the predicted emotions and visualizations.

### Jupyter Notebook

```bash
git clone https://github.com/Ramyaanbazhagan/Decoding-Emotions-in-Literature---NLP-and-Deep-Learning-Approaches.git

cd Decoding-Emotions-in-Literature---NLP-and-Deep-Learning-Approaches
```

Open the notebook in Jupyter and execute the cells.

## 📂 Repository Structure

```text
Decoding-Emotions-in-Literature/
│
├── Decoding Emotions in Literature - NLP and Deep Learning Approaches.ipynb
├── architecture.png
├── workflow.png
├── results-1.png
├── results-2.png
└── README.md
```

## 📚 References

1. Koufakou et al. (2023) – Automatically Classifying Emotions Based on Text.
2. Safari and Chalechale (2023) – Emotion and Personality Analysis and Detection Using Natural Language Processing.
3. Machová et al. (2023) – Detection of Emotion by Text Analysis Using Machine Learning.
4. GoEmotions Dataset – Google Research.


- GitHub: https://github.com/Ramyaanbazhagan
- LinkedIn: https://www.linkedin.com/in/ramya-anbu/

---

⭐ If you find this project interesting, feel free to explore the repository!
