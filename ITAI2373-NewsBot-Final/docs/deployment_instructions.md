
# Deployment Instructions

## NewsBot Intelligence System 2.0 – Team MAEL

## System Requirements

- Python 3.10 or higher
- Google Colab or Jupyter Notebook
- Internet connection
- BBC News Classification dataset
- Required Python libraries listed in requirements.txt

## Option 1: Running in Google Colab

Google Colab is the recommended environment for running NewsBot 2.0.

1. Open Google Colab at https://colab.research.google.com/.
2. Upload the 07_System_Integration.ipynb notebook from the notebooks folder.
3. Run the installation and setup cells.
4. Download the BBC News Classification dataset from Kaggle.
5. Upload the dataset when prompted.
6. Run the remaining notebook cells in order.
7. Review the classification results, sentiment analysis, topic modeling, summarization, and interactive visualizations.

## Dataset

Download the BBC News Train.csv file from:

https://www.kaggle.com/competitions/learn-ai-bbc/data

The original dataset must be downloaded separately.

## Option 2: Running Locally

Download the project repository and open the ITAI2373-NewsBot-Final directory.

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

Place the BBC dataset in the data/raw directory.

Run the system:

```bash
python -m src.cli --dataset "data/raw/BBC News Train.csv" --question "positive tech news"
```

## System Testing

Run the automated unit tests using:

```bash
python -m pytest -q
```

## Troubleshooting

- Make sure all required libraries are installed.
- Verify that the dataset filename and location are correct.
- Run notebook cells in the correct order.
- Check the internet connection when downloading pretrained models.
- Restart the Colab runtime if dependency errors occur.

## Security and Privacy

- Do not upload private API keys or credentials to GitHub.
- Avoid uploading confidential or sensitive documents.
- Review AI-generated results before using them for important decisions.

## Deployment Status

NewsBot 2.0 is a functional student research prototype designed for Google Colab and local Python environments. It is not currently deployed as a public production web application.
