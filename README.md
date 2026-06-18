# Netflix/TMDB Movie Recommendation System 🎬

## 📌 Project Overview
Built a content-based movie recommendation system that analyzes data from over 4,800 movies to suggest films based on user preferences. The system combines textual metadata (genres, keywords, cast, crew, and overviews) to create comprehensive "tags" for each movie, computing similarity vectors to deliver highly accurate top-5 recommendations.

## 🛠️ Tech Stack & Libraries
- *Language:* Python
- *Environment:* Jupyter Notebook
- *Core Libraries:* Pandas, NumPy, Scikit-Learn
- *Natural Language Processing:* NLTK (Natural Language Toolkit)

## 🚀 Key Features & Methodology
- *Data Merging & Cleaning:* Consolidated the TMDB Movies and Credits datasets, filtering down to key descriptive features and handling structural string-formatted lists.
- *Text Preprocessing & Stemming:* Utilized NLTK's PorterStemmer to normalize textual data and eliminate word redundancies.
- *Vectorization:* Applied CountVectorizer to transform combined text tags into a 5,000-dimensional space, filtering out English stop words.
- *Similarity Model:* Calculated *Cosine Similarity* across the high-dimensional vectors to map distances between films and retrieve instantly relevant recommendations.

## 📊 How to Run the Project
1. Clone this repository.
2. Download the TMDB 5000 Movies and Credits dataset from Kaggle.
3. Install the required libraries: pip install pandas numpy scikit-learn nltk
4. Run the Movie Recommendation Jupyter Notebook cells sequentially.
