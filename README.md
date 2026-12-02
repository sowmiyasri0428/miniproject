# 🎬 Movie Review Sentiment Analysis using NLP

## 📌 Project Overview

Movie Review Sentiment Analysis is a Natural Language Processing (NLP) and Machine Learning project that analyzes movie reviews and classifies them into two sentiment categories:

- **Positive** – Reviews that express a favorable opinion about a movie.
- **Negative** – Reviews that express an unfavorable opinion about a movie.

The main objective of this project is to build a machine learning model that understands the text of a movie review and predicts whether the overall sentiment is positive or negative.

This project uses the **IMDB Movie Reviews Dataset**, text preprocessing techniques, TF-IDF vectorization, and Logistic Regression to perform sentiment classification.

## 🎯 Objectives

- Understand and explore a real-world movie review dataset.
- Clean and preprocess textual data.
- Apply NLP techniques such as tokenization, stopword removal, and stemming.
- Convert text data into numerical features using TF-IDF.
- Train a machine learning model using Logistic Regression.
- Evaluate model performance using accuracy, classification report, and confusion matrix.
- Predict the sentiment of new, user-provided movie reviews.

## 📂 Dataset Description

**Dataset:** IMDB Movie Reviews Dataset

The dataset contains 50,000 movie reviews with their corresponding sentiment labels.

It includes two main columns:

| Column      | Description                            |
| ----------- | -------------------------------------- |
| `review`    | Textual movie review written by a user |
| `sentiment` | Sentiment label: positive or negative  |

The dataset contains two sentiment categories:

- Positive
- Negative

## 🛠️ Technologies and Libraries Used

| Technology / Library     | Purpose                               |
| ------------------------ | ------------------------------------- |
| Python                   | Programming language                  |
| Google Colab             | Development environment               |
| Pandas                   | Data loading and manipulation         |
| NumPy                    | Numerical operations                  |
| Regular Expressions (re) | Text cleaning                         |
| BeautifulSoup            | Removing HTML tags                    |
| NLTK                     | Natural Language Processing           |
| Scikit-learn             | Machine Learning and model evaluation |
| Matplotlib               | Data visualization                    |
| Seaborn                  | Confusion matrix visualization        |

## ⚙️ Project Workflow

The project follows these major steps:

### 1. Dataset Loading and Exploration

- Imported the IMDB dataset using Pandas.
- Examined the first and last few records.
- Checked the number of rows and columns.
- Inspected data types and statistical information.
- Checked for missing values and duplicate records.

### 2. Text Cleaning

Raw movie reviews may contain unwanted HTML tags, URLs, and extra spaces.

The following cleaning operations were performed:

- Removed HTML tags using BeautifulSoup.
- Removed URLs using Regular Expressions.
- Removed unnecessary extra spaces.
- Removed duplicate records.

The cleaned dataset was saved as `IMDB_Cleaned_Dataset.csv`.

### 3. Text Preprocessing using NLP

The cleaned reviews were processed using the following techniques:

**Tokenization**

Tokenization divides a sentence into individual words or tokens.

Example:

Input: `The movie was very interesting`

Output: `['The', 'movie', 'was', 'very', 'interesting']`

**Stopword Removal**

Common English words that contribute less to the classification task were removed.

Words such as `the`, `is`, and `was` were removed. Important negation words such as `not`, `no`, and `nor` were preserved because they can change the meaning of a review.

**Stemming**

Porter Stemmer was used to reduce words to their root forms.

Example:

- Playing → play
- Liked → like
- Enjoying → enjoy

The processed text was stored in a new column named `processed_review`.

### 4. Feature Extraction using TF-IDF

Machine learning models cannot directly understand raw text. Therefore, the text data was converted into numerical features using **TF-IDF (Term Frequency–Inverse Document Frequency)**.

TF-IDF assigns importance scores to words based on their frequency in a review and their occurrence across the dataset.

Configuration used:

- Maximum features: 5,000
- Fit the vectorizer using training data.
- Transform the testing data using the same fitted vectorizer.

### 5. Train-Test Split

The dataset was divided into training and testing sets.

| Dataset       | Percentage |
| ------------- | ---------: |
| Training Data |        80% |
| Testing Data  |        20% |

The `train_test_split()` function was used with `random_state=42` and stratification to maintain the sentiment distribution in both sets.

### 6. Model Training

**Algorithm: Logistic Regression**

Logistic Regression was used to classify movie reviews into positive and negative categories.

Model configuration:

- Algorithm: Logistic Regression
- Maximum iterations: 1000
- Input features: TF-IDF vectors
- Target variable: Sentiment

The model was trained using the training dataset.

### 7. Model Evaluation

The trained model was evaluated using the testing dataset.

The following evaluation techniques were used:

- Accuracy Score
- Classification Report
- Confusion Matrix

**Model Accuracy: Approximately 88.93%**

This means the model correctly classified approximately 88.93% of the reviews in the test dataset.

### 8. Sentiment Prediction

A custom Python function named `predict_sentiment()` was developed to predict the sentiment of new movie reviews.

The function performs the following operations:

1. Accepts a movie review as input.
2. Removes HTML tags and URLs.
3. Converts text to lowercase and removes unwanted characters.
4. Performs tokenization.
5. Removes stopwords.
6. Applies stemming.
7. Converts the processed text using the trained TF-IDF vectorizer.
8. Predicts the sentiment using the trained Logistic Regression model.
9. Displays the result as Positive Review or Negative Review.

Example:

**Positive Review:**

Input:
`The movie was amazing. I loved the story and acting!`

Expected Output:
`Positive Review 😊`

**Negative Review:**

Input:
`The movie was boring and disappointing. I hated it.`

Expected Output:
`Negative Review 😞`

## 📊 Results

| Evaluation Metric          | Result              |
| -------------------------- | ------------------- |
| Dataset Size               | 50,000 reviews      |
| Training Data              | 80%                 |
| Testing Data               | 20%                 |
| Feature Extraction         | TF-IDF              |
| Machine Learning Algorithm | Logistic Regression |
| Maximum TF-IDF Features    | 5,000               |
| Model Accuracy             | 88.93%              |

## 📁 Project Structure

```text
Movie-Review-Sentiment-Analysis/
│
├── Movie_Review_Sentiment_Analysis.ipynb
│
├── IMDB Dataset.csv
│
├── IMDB_Cleaned_Dataset.csv
│
├── README.md
│
└── requirements.txt
```

*Note: The dataset and generated CSV files should be included in the repository only if you choose to upload them. The notebook uses Google Colab file paths.*

## ▶️ How to Run the Project

**Step 1:** Clone or download this repository.

```bash
git clone https://github.com/your-username/Movie-Review-Sentiment-Analysis.git
```

**Step 2:** Open Google Colab.

[https://colab.research.google.com/](https://colab.research.google.com/)

**Step 3:** Upload the project notebook and IMDB dataset to Google Colab.

**Step 4:** Make sure the dataset is available at the path expected by the notebook:

```text
/content/IMDB Dataset.csv
```

**Step 5:** Run the notebook cells in order, from dataset loading through model evaluation and sentiment prediction.

**Step 6:** Enter your own movie review in the `predict_sentiment()` function to test the model.

## 📦 Installation

The project uses the following Python libraries:

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn beautifulsoup4
```

If you are using Google Colab, most libraries are already available. NLTK resources such as `punkt` and `stopwords` are downloaded within the notebook.

## 🚀 Future Enhancements

Some possible improvements for this project are:

- Develop a simple web application using Streamlit.
- Create a user-friendly interface for entering movie reviews.
- Compare Logistic Regression with Naive Bayes and Support Vector Machine.
- Experiment with advanced NLP techniques and deep learning models.
- Improve prediction performance through hyperparameter tuning.
- Deploy the model as an online sentiment analysis application.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Working with a real-world text dataset.
- Data cleaning and preprocessing.
- Applying NLP techniques.
- Understanding TF-IDF feature extraction.
- Training a machine learning classification model.
- Evaluating model performance.
- Building a custom sentiment prediction function.

## 👩‍💻 Author

**Sowmiyasri S.**
