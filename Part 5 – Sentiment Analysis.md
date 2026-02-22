# Part 5 – Sentiment Analysis

## Definition

Sentiment analysis applies natural language processing (NLP) techniques to textual data such as news articles, earnings call transcripts, analyst reports, and social media content in order to classify investor sentiment as positive, negative, or neutral.

In financial markets, sentiment signals can influence short-term price volatility and trading behavior.

## Trustworthy Resources

Jurafsky, Daniel, and James H. Martin. 2023. *Speech and Language Processing*. 3rd ed.

Loughran, Tim, and Bill McDonald. 2024. “Financial Sentiment Dictionaries.” https://sraf.nd.edu/textual-analysis/resources/.

Stanford NLP Group. 2024. https://nlp.stanford.edu.

## Benefits

Sentiment analysis captures real-time investor mood and complements structured financial data. It is particularly valuable in event-driven contexts such as earnings announcements and macroeconomic shocks.

## Limitations

Textual data can be noisy, ambiguous, and context-dependent. Sarcasm, domain-specific terminology, and data sparsity present challenges. Accurate implementation often requires large labeled datasets and domain-specific dictionaries.

## Application to Term Project

In the financial knowledge graph, textual artifacts such as NewsArticle and EarningsCall nodes can be connected to Company nodes through MENTIONS relationships. SentimentScore attributes can be attached to these textual nodes. When combined with graph embeddings, sentiment signals can influence predictive link analysis, enabling integrated modeling of fundamentals, technical indicators, and investor psychology.