# Sentiment Analysis of Social Media Posts

A team project (Group 3, BCIS 5330 Business Intelligence Foundations) that classifies social media posts by sentiment and visualizes engagement patterns in Tableau.

## Problem

Brands want to know how people feel about their products and campaigns across social media. This project asks whether standard machine learning models can classify post sentiment, and how engagement differs across sentiment, time, and region.

## Data

- **Source:** Social Media Sentiments Analysis dataset on Kaggle: https://www.kaggle.com/datasets/kashishparmar02/social-media-sentiments-analysis-datas
- The file contains about 732 posts with 15 columns.
- The Tableau workbook embeds a copy of the dataset (`Data/Downloads/sentimentdataset.csv`), so the dashboard works without a separate download.

## Approach

1. **Split:** Divided the data into training and testing sets (80/20).
2. **Feature extraction:** Converted text to numeric features with TF-IDF, limited to 5,000 terms.
3. **Models:** Compared three classifiers:
   - Logistic Regression: 19% accuracy
   - Random Forest: 41% accuracy (the best of the three)
   - Support Vector Machine: 29% accuracy
4. **Visualization:** Built a Tableau dashboard showing sentiment, engagement (likes), and trends over time and by country.

## Key findings

- **Model performance:** Random Forest performed best, but overall accuracy was low. The report attributes this to class imbalance in the data. Logistic Regression and SVM struggled with the more complex sentiment patterns.
- **Engagement:** The dashboard shows which sentiment types drew the most likes and which posts had the highest engagement.
- **Next steps:** The report points to contextual models such as BERT or GPT as a way to improve results.

## Files

| Path | Contents |
|---|---|
| `tableau/Sentiment_Analysis.twbx` | Tableau dashboard with the embedded dataset |
| `report/Sentiment_Analysis_Final_Report.pdf` | Final project report |
| `presentation/Sentiment_Analysis_Final_Presentation.pptx` | Final presentation slides |
| `proposal/Sentiment_Analysis_Project_Proposal.docx` | Original project proposal |

## Team

Group 3: Subash Lingam, Navya Sanniboina, Jaswanthi Adla, Rakesh Babu Chatragadda, Dheeraj Sukhavasi.
