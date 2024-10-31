
# EDA Findings on Human and AI-Generated Texts

## Objective:
The primary aim of this analysis was to investigate the differences between human-written and AI-generated text in terms of class distribution, word count, and punctuation count across multiple datasets.

### 1. Class Distribution

Each dataset contains a distribution of texts labeled as either “Human” or “AI-generated”. Below are the observed proportions for each dataset:

	•	AI Human Dataset: 62.76% Human, 37.23% AI-generated.
	•	AugData LLM DetectAI Train Dataset: 64.02% Human, 35.97% AI-generated.
	•	Huggingface Dataset: Balanced with 50% Human and 50% AI-generated.
	•	Human vs LLM Corpus: 55.92% Human, 44.08% AI-generated.
	•	Train V2 DRcat Dataset: 61.00% Human, 38.99% AI-generated.

These distributions indicate a relatively balanced representation in some datasets (e.g., Huggingface) and a slight human bias in others.

### 2. Word Count Distribution

Word count analysis revealed noticeable patterns across datasets:

	•	General Trend: Human-generated texts tend to have a broader and higher range of word counts, indicating potentially more descriptive or elaborate responses compared to AI-generated texts.
	•	AI Characteristics: AI-generated texts generally have lower word counts, suggesting a tendency toward conciseness.
	•	Notable Differences: In datasets like the Human vs LLM Corpus, AI texts had very high variability, showing sporadic occurrences of very lengthy texts. This may indicate AI’s verbosity in specific contexts.

### 3. Punctuation Count Distribution

Examining punctuation counts yielded additional insights:

	•	Human vs AI: Human-generated texts typically exhibit higher punctuation counts, which may suggest more natural language use, including complex sentence structures.
	•	AI Characteristics: AI-generated texts generally displayed a narrower punctuation range, often clustering around lower counts.
	•	Notable Observations: The Huggingface Dataset showed a clear distinction, with human text having a broader distribution of punctuation counts compared to AI-generated text.


### 4. Links

* df_ai_human: https://www.kaggle.com/datasets/shanegerami/ai-vs-human-text/data
* df_augdata_llm_detectai_train :https://www.kaggle.com/datasets/jdragonxherrera/augmented-data-for-llm-detect-ai-generated-text
* df_huggingface : https://huggingface.co/datasets/dmitva/human_ai_generated_text?row=0
* df_human_vs_llm": df_human_vs_llm : https://www.kaggle.com/datasets/starblasters8/human-vs-llm-text-corpus/data
* df_train_v2_drcat :https://www.kaggle.com/datasets/thedrcat/daigt-v2-train-dataset




