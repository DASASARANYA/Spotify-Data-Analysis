# Spotify-Data-Analysis

📌 Project Overview

This project performs an exploratory data analysis (EDA) on Spotify music data to uncover insights about song attributes, artists, genres, and music trends over time. Using Python, the analysis explores how audio features such as danceability, energy, tempo, and acousticness influence song popularity and listener preferences.

The project uses two datasets (Tracks and Artists) and follows a structured, step-by-step approach suitable for beginner to intermediate level data analytics projects.

🎯 Project Objective

Analyze Spotify track and artist data to understand music characteristics

Identify relationships between audio features and song popularity

Study genre and artist trends over time

Extract actionable insights for playlist creation and music industry decisions


🛠 Tools & Technologies

Python

Google Colab

Libraries Used:

Pandas

NumPy

Matplotlib

Seaborn

🔄 Project Workflow
1. Data Loading

Uploaded datasets into Google Colab

Loaded data using Pandas

2. Data Cleaning & Preparation

Standardized column names

Handled missing values

Removed duplicate records

Merged tracks and artists datasets using artist IDs

3. Feature Engineering

Extracted release year from release date

Converted song duration from milliseconds to minutes

Created categorical features:

Popular song flag

Mood category (Sad / Neutral / Happy)

Tempo category (Slow / Medium / Fast)

4. Exploratory Data Analysis (EDA)

Descriptive statistics

Distribution analysis of popularity and audio features

Correlation analysis between song attributes

Outlier detection using boxplots

5. Data Visualization

Histograms (popularity, duration, valence)

Scatter plots (energy vs danceability, followers vs popularity)

Boxplots (loudness, explicit content)

Bar charts (top genres, top artists)

Line charts (popularity trends over years)

Heatmap for feature correlation

📊 Key Insights

Songs with higher energy and danceability tend to be more popular

Happy and neutral mood songs perform better than sad songs

Medium-tempo songs dominate Spotify’s catalog

Artists with more followers generally have more popular tracks

Explicit songs show slightly higher popularity

Popularity trends vary significantly across years and genres

📈 Business Recommendations

Curate playlists with high-energy and danceable tracks for better engagement

Focus on medium-tempo and positive-mood songs for mainstream audiences

Promote emerging artists with rising follower counts

Use genre trend analysis to identify growing music styles


👤 Author

Dasa Saranya
Aspiring Data Analyst | Python | Data Visualization
