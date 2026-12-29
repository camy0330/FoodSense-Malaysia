# FoodSense-Malaysia
Sentiment analysis of Malaysian restaurant reviews using NLP (JIE43303)

# FoodSense Malaysia
Sentiment analysis of Malaysian restaurant reviews (Positive / Neutral / Negative).
Course: JIE43303 Natural Language Processing

## Team
| Member | Role |
|---|---|
| Mariah binti Halim | Problem, data and exploration |
| Muhamad Alif Zuhairi bin Abdul Rahim | Preprocessing and baseline |
| Arissa Aida Kamilia binti Aris | Advanced NLP modelling |
| Nur Anis Natasha binti Mohd Fauzan | Evaluation and integration |

## Data
Malaysia Restaurant Review Datasets by Choon Khon Ng (2022), from Google reviews and TripAdvisor:
https://www.kaggle.com/datasets/choonkhonng/malaysia-restaurant-review-datasets

We use `GoogleReview_data_cleaned.csv`. The notebook downloads it from Kaggle, so it is not stored in this repository.

## How to run
1. Open `FoodSense_Malaysia.ipynb` and click **Open In Colab**.
2. For Section 3, select **Runtime > Change runtime type > T4 GPU**.
3. Run only the section you need. Section 3 runs on its own.
4. To rerun Section 1 or 2, run the "Start Here" cell first.

Google Drive is not needed. Avoid **Run all**, because it overwrites the manual labels in Section 1.
