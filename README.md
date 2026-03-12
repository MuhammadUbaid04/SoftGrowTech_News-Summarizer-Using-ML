News Article Summarizer with ML
A lightweight Python application that extracts, cleans, and summarizes news articles from any URL using Natural Language Processing (NLP). 
It also performs sentiment analysis to determine the emotional tone of the content.
Features
Article Extraction: Automatically downloads and parses articles from mainstream news websites using newspaper3k.
NLP Summarization: Generates a concise summary of the article body.
Sentiment Analysis: Evaluates the text to determine if the tone is Positive, Negative, or Neutral using TextBlob.
Metadata Retrieval: Extracts title, authors, and publication dates.
Tech StackPython 
3.xnewspaper3k: For web scraping and article parsing.
NLTK: For natural language processing tasks.
TextBlob: For sentiment polarity and subjectivity analysis.

Install the required libraries:Bashpip install newspaper3k nltk textblob
Usage
Run the script using the following command:Bashpython news_summarizer.py
How it works:Choose to use a Sample URL or paste your Own URL.The script will download and analyze the article.View the Title, Summary, and Overall Sentiment directly in your terminal.📊 Logic & FormulaThe sentiment analysis is based on Polarity, which is calculated as a float within the range $[-1.0, 1.0]$.The script classifies sentiment as follows:Positive: $\text{Polarity} > 0.1$Negative: $\text{Polarity} < -0.1$Neutral: $-0.1 \le \text{Polarity} \le 0.1$
