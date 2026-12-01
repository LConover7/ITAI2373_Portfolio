
# NewsBot Intelligence System 2.0 | Team MAEL

**Course:** ITAI 2373 – Natural Language Processing  
 Final Project

## Team Members

- Matt Choo
- Armani
- Elham Timory
- Laura Conover

## Project Overview

NewsBot Intelligence System 2.0 is a Natural Language Processing (NLP) system that builds on our original NewsBot midterm project. Our goal was to combine the NLP techniques learned throughout the course into one working system that analyzes news articles, identifies important information, and helps users find relevant content more efficiently.

## System Features

- News classification using TF-IDF and Logistic Regression.
- Sentiment analysis using VADER.
- Named entity recognition using spaCy.
- LDA and NMF topic modeling.
- Extractive and transformer-based summarization.
- Semantic search and query expansion.
- Spanish and French translation.
- Conversational interface and follow-up questions.
- Article uploads, interactive visualizations, and report exports.

## Dataset and Evaluation Results

The project uses the [BBC News Classification Dataset](https://www.kaggle.com/competitions/learn-ai-bbc/data) from Kaggle.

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

These results were recorded in the executed Google Colab notebook and do not represent the accuracy of every individual NLP component.

## Technologies Used

Python, Google Colab, Jupyter Notebook, Pandas, NumPy, Scikit-learn, spaCy, VADER, Hugging Face Transformers, Sentence Transformers, Helsinki-NLP, Langdetect, Plotly, and GitHub.

## Installation and Setup

### Step 1: Download the Dataset

Download `BBC News Train.csv` from the Kaggle dataset linked above and place it in the `data/raw/` directory.

### Step 2: Install Dependencies

Run the following commands using Python 3.10 or higher:

`python -m pip install -r requirements.txt`

`python -m spacy download en_core_web_sm`

### Step 3: Run the System

From the `ITAI2373-NewsBot-Final` directory, run:

`python -m src.cli --dataset "data/raw/BBC News Train.csv" --question "positive tech news"`

### Step 4: Run Unit Tests

`python -m pytest -q`

## Running in Google Colab

1. Open the `notebooks` folder.
2. Locate `NewsBot_2_Team_MAEL_Submission_Ready_Final_Checked.ipynb`.
3. Open the notebook in Google Colab.
4. Run the installation and setup cells.
5. Upload the BBC dataset when prompted.
6. Run the remaining cells to view the results and visualizations.

## Individual Contributions – Laura Conover

My responsibilities for the NewsBot 2.0 final project included:

- Organizing the final PowerPoint presentation.
- Team reflective journal.
- Recording the system demonstration.
- Organizing my individual GitHub portfolio.

Through this project, I gained a better understanding of how different NLP techniques work together and how to communicate technical results effectively.

## System Limitations

NewsBot 2.0 is a student research prototype. The original BBC dataset does not contain publication dates, and a separate BBC RSS sample was used for time-based analysis. Additional testing is needed to evaluate translation, summarization, and semantic search performance.

## Project Documentation

Additional information is available in the following repository folders:

- [Source Code](src/)
- [Notebooks](notebooks/)
- [Technical Documentation](docs/)
- [Individual Contributions](docs/individual_contributions.md)
- [Deployment Instructions](docs/deployment_instructions.md)
- [Project Reports and Presentation](reports/)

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

## AI Assistance Disclosure

ChatGPT and Gemini were used to assist with, demonstration code suggestions, documentation, and helping organize technical documentation and executive summary report.

---




