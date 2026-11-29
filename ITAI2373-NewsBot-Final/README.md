


# NewsBot Intelligence System 2.0 | Team MAEL

**Course:** ITAI 2373 – Natural Language Processing  
 Final Project  
 

## Team Members

- Matt Choo
- Armani
- Elham Timory
- Laura Conover

## Project Overview

NewsBot Intelligence System 2.0 is an advanced Natural Language Processing (NLP) system that builds on our original NewsBot midterm project.

Our goal was to combine the NLP techniques we learned throughout the course into one working system that can analyze news articles, identify important information, and help users find relevant content more efficiently.

NewsBot 2.0 includes text classification, LDA and NMF topic modeling, VADER sentiment analysis, spaCy named entity recognition, summarization, semantic search, Spanish and French translation, and a conversational interface.

A separate BBC RSS sample provides actual publication dates for analyzing changes in topics and sentiment over time.

This project is a **student research prototype**, not a production news service.

## System Features

### Module A: Advanced Content Analysis

- News article classification using TF-IDF and Logistic Regression.
- Classification confidence scores.
- Sentiment analysis using VADER.
- Named entity recognition using spaCy.
- LDA and NMF topic modeling.
- Entity co-occurrence analysis.
- Interactive topic visualizations.
- Time-based topic and sentiment analysis using BBC RSS data.

### Module B: Language Understanding and Generation

- Extractive and transformer-based summarization.
- Semantic search using sentence-transformer embeddings.
- TF-IDF search as a fallback.
- Query expansion to identify related search terms.
- Source-grounded summarization.

### Module C: Multilingual Intelligence

- Automatic language detection using langdetect.
- Spanish and French translation into English using Helsinki-NLP models.
- Cross-language news comparison.

### Module D: Conversational Interface and Outputs

- Natural language queries.
- Category and sentiment filtering.
- Article search and summarization.
- Follow-up questions and conversational references.
- Article upload and analysis.
- Interactive visualizations and report exports.

## Dataset

The project uses the BBC News Classification dataset available through Kaggle.

**Dataset:** [BBC News Classification](https://www.kaggle.com/competitions/learn-ai-bbc/data)

The prepared dataset contains 1,440 unique news articles across five categories:

- Business
- Entertainment
- Politics
- Sport
- Technology

The dataset was divided into:

- Training data: 1,152 articles (80%)
- Testing data: 288 articles (20%)

The original BBC dataset does not contain publication dates. A separate BBC RSS sample was used to demonstrate time-based analysis.

## Technologies Used

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- spaCy
- VADER
- Hugging Face Transformers
- Sentence Transformers
- Helsinki-NLP
- Langdetect
- Plotly
- Matplotlib
- GitHub

## Evaluation Results

The following results were recorded in the executed Google Colab notebook:

| Evaluation Metric | Result |
|---|---:|
| Total articles | 1,440 |
| Training articles | 1,152 |
| Testing articles | 288 |
| Classification accuracy | 96.18% |
| Macro F1 score | 96.06% |
| Correct predictions | 277 |
| Incorrect predictions | 11 |
| Automated functional checks | 22/22 passed |

These results demonstrate strong classification performance and successful functional testing. However, they do not establish the accuracy of every individual NLP component.

Spanish and French translation, semantic retrieval, summarization, and multi-part conversational queries were also demonstrated in the notebook.

## Installation and Setup

### Requirements

- Python 3.10 or higher
- Google Colab or Jupyter Notebook
- BBC News Classification dataset
- Required Python libraries

### Step 1: Download the Dataset

Download the `BBC News Train.csv` file from the official Kaggle competition.

https://www.kaggle.com/competitions/learn-ai-bbc/data

Place the dataset in:

`data/raw/`

The original dataset is not redistributed in this repository.

### Step 2: Install Dependencies

```bash
python -m pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

### Step 3: Run the System

From the `ITAI2373-NewsBot-Final` directory, run:

```bash
python -m src.cli --dataset "data/raw/BBC News Train.csv" --question "positive tech news"
```

To analyze a local article, use the `--article-file` option.

The `--embeddings` option enables sentence-transformer embeddings instead of the default TF-IDF search.

Transformer summarization models are downloaded when explicitly requested.

### Step 4: Run Unit Tests

```bash
python -m pytest -q
```

## Running the Google Colab Notebook

1. Open the `notebooks` folder.
2. Locate `07_System_Integration.ipynb`.
3. Open the notebook in Google Colab.
4. Run the installation and setup cells.
5. Upload the BBC dataset when prompted.
6. Run the remaining cells in order.
7. Review the analysis, visualizations, and evaluation results.

The system integration notebook contains the complete NewsBot project. The shorter notebooks demonstrate the individual NLP modules.

## Repository Structure

```text
ITAI2373-NewsBot-Final/
├── README.md
├── requirements.txt
├── config/
├── src/
│   ├── data_processing/
│   ├── analysis/
│   ├── language_models/
│   ├── multilingual/
│   ├── conversation/
│   ├── utils/
│   ├── cli.py
│   └── pipeline.py
├── notebooks/
├── tests/
├── data/
│   ├── raw/
│   ├── processed/
│   ├── models/
│   └── results/
├── docs/
└── reports/
```

## Source Code Overview

- `src/data_processing/`: BBC dataset validation and text preparation.
- `src/analysis/`: Classification, topic modeling, sentiment analysis, and named entity recognition.
- `src/language_models/`: Summarization, semantic retrieval, and text insights.
- `src/multilingual/`: Language detection, translation, and cross-language comparison.
- `src/conversation/`: Natural language query processing and response generation.
- `src/utils/`: Visualizations, RSS time trends, evaluation metrics, and report exports.
- `src/pipeline.py`: Integration of the trained NLP modules.
- `tests/`: Automated testing of system functionality.
- `docs/`: Technical documentation and user instructions.
- `reports/`: Project reports and presentation materials.

## Team Member Contributions

Each member of Team MAEL contributed to the final project through different areas of responsibility. Our team worked together to explain the system's functionality, demonstrate its capabilities, and evaluate its performance.

The following responsibilities reflect our presentation assignments and documented project contributions.

### Matt Choo – Project Overview, Architecture, and Data

- Project introduction and objectives
- Explanation of the system architecture and integration of the four NLP modules.
- BBC News dataset overview
- Data preparation and text preprocessing
- Training and testing data separation
- Explanation of the system's technical workflow
- Presentation slides 1–6

### Armani – Advanced Content Analysis

- Explanation of TF-IDF and Logistic Regression classification.
- VADER sentiment analysis.
- Named entity recognition using spaCy.
- LDA and NMF topic modeling.
- Interactive topic visualizations.
- Entity co-occurrence analysis.
- Time-based sentiment and topic analysis using BBC RSS data.
- Explanation of content analysis limitations.
- Presentation slides 7–10.

### Elham Timory – Language Understanding and Conversational AI

- Explanation of extractive and transformer-based summarization.
- Source-grounded summarization.
- Semantic retrieval and query expansion.
- Language detection and multilingual translation.
- Cross-language news comparison.
- Conversational interface and natural language queries.
- Follow-up questions and conversational functionality.
- Presentation slides 11–14.

### Laura Conover – Presentation, Documentation, and System Demonstration

- Creating and organizing the final PowerPoint presentation.
- Preparing speaker notes for all four team members.
- Preparing the team reflective journal.
- Developing the article-upload demonstration.
- Creating an interactive classification confidence visualization.
- Recording the system demonstration.
- Reviewing and explaining the system's evaluation results.
- Explaining business applications and potential future improvements.
- Organizing the individual GitHub portfolio for final submission.
- Presentation slides 15–18.

## Individual Contribution Summary – Laura Conover

My primary responsibilities for the NewsBot 2.0 final project were preparing the PowerPoint presentation, reflective journal, and system demonstration.

I also worked on an article-upload demonstration that allows users to upload new news articles and view the system's analysis. To make the results easier to understand, I prepared an interactive visualization that displays classification confidence scores for uploaded articles.

My presentation section focuses on demonstrating the system, explaining its evaluation results, discussing its business applications, and identifying areas for future improvement.

Through this project, I gained a better understanding of how different NLP techniques can work together in one system. I also learned the importance of evaluating AI results, communicating system limitations, and presenting technical information in a way that is easy for users to understand.

## Team Collaboration

Throughout this project, Team MAEL worked together to combine multiple NLP techniques into one integrated news intelligence system.

Each team member was responsible for presenting a different area of the system and explaining its features, results, and limitations.

Our collaboration helped us strengthen our understanding of natural language processing, system integration, technical communication, problem-solving, and responsible AI development.

## Business Applications

NewsBot 2.0 could help journalists, researchers, and business analysts process large amounts of news content more efficiently.

Potential applications include:

- Automated news classification.
- Media monitoring.
- Market and business research.
- Sentiment analysis.
- News summarization.
- Multilingual news analysis.
- Topic and trend discovery.

The conversational interface could make these tools more accessible to individuals who do not have programming experience.

By automating repetitive tasks such as sorting, searching, and summarizing articles, NewsBot could help users spend less time manually reviewing news content.

Additional testing would be needed to measure actual cost savings and productivity improvements.

## System Limitations

- The original BBC dataset does not contain publication dates.
- The separate RSS sample is too small to establish long-term trends.
- Named entity co-occurrence does not prove that two people or organizations are connected.
- High classification confidence does not always guarantee a correct prediction.
- Query expansion can change search rankings without improving relevance.
- AI-generated summaries may leave out important information or contain awkward language.
- Translation accuracy requires additional testing.
- Multilingual comparisons are based on short examples rather than complete cultural or media-bias analysis.
- Date-filtered conversational retrieval and long-term user personalization are not implemented.

## Challenges and Lessons Learned

### Integrating Multiple NLP Techniques

One of the main challenges was combining several different NLP techniques into one system. Each feature produces different types of results, making system integration an important part of the project.

### Dataset Limitations

The original BBC dataset did not contain publication dates. A separate BBC RSS sample was used to demonstrate time-based analysis without creating artificial dates.

### Evaluating AI-Generated Results

We learned that AI-generated summaries can leave out important information. We also learned that classification confidence does not always guarantee that a prediction is correct.

### Semantic Search and Multilingual Analysis

Query expansion changed the ranking of search results, but this does not automatically mean that the results were more relevant. Additional testing is needed to evaluate search and translation performance.

### Responsible AI Development

This project helped us understand the importance of human review, reliable data, accurate evaluation, and communicating the limitations of AI systems.

## Future Improvements

Future development could include:

- Using larger and more recent news datasets.
- Including publication dates for more accurate trend analysis.
- Improving translation and summarization accuracy.
- Improving semantic search results.
- Improving entity relationship detection.
- Developing a user-friendly web application.
- Expanding automated and human evaluation.
- Adding monitoring and safeguards for unreliable AI outputs.
- Improving conversational capabilities.

## Project Deliverables

The final project includes the following deliverables:

- Individual GitHub portfolio repository.
- NewsBot 2.0 Google Colab notebook.
- Python source code and supporting files.
- Technical documentation.
- Executive summary report.
- Team reflective journal.
- Final PowerPoint presentation with speaker notes.
- System demonstration and interactive visualizations.

## References and Resources

- [BBC News Classification Dataset](https://www.kaggle.com/competitions/learn-ai-bbc/data)
- [BBC News](https://www.bbc.com/news)
- [Scikit-learn](https://scikit-learn.org/)
- [spaCy](https://spacy.io/)
- [NLTK](https://www.nltk.org/)
- [Hugging Face](https://huggingface.co/)
- [Sentence Transformers](https://www.sbert.net/)
- [Helsinki-NLP](https://huggingface.co/Helsinki-NLP)
- [Plotly](https://plotly.com/python/)
- [Google Colab](https://colab.research.google.com/)

Additional source links and pretrained model references are included in the project notebook and technical documentation.

## AI Assistance Disclosure

ChatGPT was used to assist with presentation preparation, demonstration code suggestions, documentation, and drafting the reflective journal.

The project also uses open-source Python libraries and pretrained language models. Team members are responsible for reviewing their work, verifying results, and accurately documenting their individual contributions.

No private credentials or original BBC news dataset files are included in this repository.

## Conclusion

NewsBot Intelligence System 2.0 demonstrates how multiple NLP techniques can be combined into one practical AI system.

Through this project, we applied the concepts we learned throughout the course to a real-world news analysis application. We strengthened our technical skills, teamwork, problem-solving abilities, and understanding of responsible AI development.

Although the system has limitations, it provides a strong foundation for future improvements and demonstrates the potential of natural language processing in news analysis and business intelligence.

---

**Team MAEL | ITAI 2373 | Houston Community College | 2026**

