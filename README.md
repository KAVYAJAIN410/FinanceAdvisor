# Financial Agent

## Overview

Financial Agent is an intelligent financial analysis system that provides automated investment insights by analyzing multiple public data sources. It combines financial statements, earnings call transcripts, and recent news articles to generate structured, AI-powered analysis. The system dynamically routes user queries to the appropriate analysis workflow using LangGraph.

## Key Features

* **Multi-Source Data Analysis**
  Aggregates and analyzes financial statements, earnings call transcripts, and recent news from publicly available sources.

* **Automatic Query Routing**
  Determines the required analysis type (financial, news, transcript, or full analysis) based on user input.

* **Earnings Call Transcript Processing**
  Extracts and analyzes insights from PDF-based earnings call transcripts.

* **News Aggregation and Sentiment Analysis**
  Fetches and analyzes recent news articles using the Tavily API to assess market sentiment and potential impact.

* **AI-Powered Insights**
  Utilizes Google Gemini and Groq large language models to generate structured financial insights and summaries.

* **Workflow Orchestration with LangGraph**
  Implements modular, graph-based workflows to handle complex, multi-step financial analysis pipelines.

## Architecture

The system follows a graph-based orchestration model:

* User queries are classified and routed
* Relevant data sources are fetched and processed
* Specialized analysis nodes perform financial, news, or transcript analysis
* Results are aggregated into a final, coherent response

LangGraph enables flexible execution paths depending on the analysis type requested.

## Analysis Types

* **Financial Analysis**
  Evaluation of financial ratios, key metrics, and overall company performance.

* **News Analysis**
  Sentiment analysis of recent news and assessment of potential market impact.

* **Transcript Analysis**
  Extraction of management insights, forward guidance, and risk signals from earnings calls.

* **Full Analysis**
  Comprehensive analysis combining financial data, news sentiment, and transcript insights.

## Tech Stack

* Python
* LangGraph
* Google Gemini API
* Groq API
* Tavily API
* PDF Processing Libraries
* Web Scraping Tools

## Use Cases

* Rapid company due diligence
* Investment research support
* Earnings call insight extraction
* Market sentiment tracking

## Disclaimer

This project is intended for informational and educational purposes only. It does not constitute financial advice. Always consult a qualified financial professional before making investment decisions.

## License

This project is open-source and available under the MIT License.

