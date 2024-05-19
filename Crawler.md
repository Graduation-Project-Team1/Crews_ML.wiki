### Crawler
- **dc-pipe.py & news-pipe.py**
  - **기능**: DCInside 및 Naver News에서 데이터를 크롤링. 데이터에 대한 감정 분석을 수행하고 결과를 MongoDB에 저장합니다.
  - **Features**: Crawls data from DCInside and Naver News. Performs sentiment analysis on the data and stores the results in MongoDB.
  - **AI 모델 / AI Models**:
    - **감정 분석 / Sentiment Analysis**: Transformer 기반의 모델을 사용하여 텍스트의 감정을 분류합니다.
    - **Sentiment Analysis**: Uses a transformer-based model to classify the emotions of the text.
    - **키워드 추출 / Keyword Extraction**: KR-WordRank 알고리즘을 사용하여 텍스트에서 주요 키워드를 추출합니다.
    - **Keyword Extraction**: Uses the KR-WordRank algorithm to extract key keywords from the text.
  - **기술 / Technologies**: Python, BeautifulSoup, MongoDB, transformers, KR-WordRank
