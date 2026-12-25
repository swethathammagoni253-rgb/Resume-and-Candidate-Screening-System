
# Resume and Candidate Screening System

## Machine Learning and Natural Language Processing | Future Interns – Task 3 (2026)

**Developed by:** Thammagoni Swetha Goud  
**Course:** Bachelor of Computer Applications (BCA)  
**University:** KL University  
**Project Domain:** Machine Learning, Natural Language Processing, and Data Analytics  
**Target Job Role:** Data Analyst

---

## 1. Project Overview

The Resume and Candidate Screening System is a machine learning-based project designed to automate the initial process of resume screening. The system analyzes resume content, extracts relevant technical skills, compares candidate resumes with a given job description, calculates matching scores, and ranks candidates according to their relevance.

Traditional recruitment processes often require recruiters to manually review hundreds or thousands of resumes. This can be time-consuming and may lead to inconsistent evaluations. This project uses Natural Language Processing (NLP) and text similarity techniques to make the initial screening process faster, more organized, and easier to understand.

The system evaluates resumes based on textual similarity and required technical skills. It also identifies matched skills, missing skills, candidate matching scores, and candidate evaluation categories.

The project is developed using Python and machine learning libraries in Jupyter Notebook.

## 2. Project Objectives

The main objectives of this project are:

- Load and analyze resume datasets.
- Clean and preprocess resume text.
- Extract technical skills from resumes.
- Analyze job description requirements.
- Convert text into numerical features using TF-IDF.
- Calculate resume and job description similarity using cosine similarity.
- Calculate weighted skill matching scores.
- Generate combined candidate matching scores.
- Rank candidates based on their matching scores.
- Identify matched and missing skills.
- Generate candidate screening explanations.
- Visualize candidate matching results.
- Export processed results and project performance summaries.

## 3. Dataset Information

This project uses the Resume Dataset available on Kaggle.

**Dataset source:**  
https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset

The dataset contains approximately 2,484 resume records belonging to different professional categories.

The dataset includes the following columns:

- **ID:** Unique resume identification number.
- **Resume_str:** Textual content extracted from resumes.
- **Resume_html:** HTML-formatted resume content.
- **Category:** Professional category associated with the resume.

The `Resume_str` column is primarily used for text preprocessing, skill extraction, and candidate matching.

The dataset is analyzed to understand resume categories, text lengths, and technical skill distribution.

**Important:** The original dataset contains resume information. It should not be uploaded to a public GitHub repository. Users should download the dataset separately from Kaggle and use it locally.

## 4. Technologies and Libraries Used

**Python:** Main programming language used for project development.

**Pandas:** Used for dataset loading, data cleaning, manipulation, and exporting results.

**NumPy:** Used for numerical operations and calculations.

**NLTK:** Used for natural language processing, tokenization, stopword removal, and lemmatization.

**Regular Expressions (Regex):** Used for removing URLs, HTML tags, punctuation, and unnecessary characters.

**Scikit-learn:** Used for TF-IDF vectorization and cosine similarity calculations.

**Matplotlib:** Used for creating data visualizations.

**Seaborn:** Used for statistical visualization and graphical analysis.

**Jupyter Notebook:** Used as the development environment for implementing and executing the project.

## 5. Project Methodology

### Step 1: Dataset Loading

The Resume.csv dataset is loaded into a Pandas DataFrame. The system displays the dataset structure, column names, sample records, and missing values.

### Step 2: Exploratory Data Analysis

Exploratory Data Analysis is performed to understand the dataset. The project checks dataset dimensions, duplicate records, professional categories, and resume text lengths. Graphs are generated to understand the distribution of resumes across different categories.

### Step 3: Text Preprocessing

Resume text is cleaned using several NLP preprocessing techniques. The system converts text into lowercase, removes URLs, HTML tags, punctuation, special characters, and extra spaces. Stopwords are removed, and lemmatization is applied to convert words into their base forms.

### Step 4: Job Description Analysis

A sample job description is created for the Data Analyst position. The job description includes the required technical skills and is used as the reference for candidate screening.

### Step 5: Skill Extraction

A predefined technical skill dictionary is used to identify skills in individual resumes. The system searches for relevant keywords and extracts the skills found in each resume.

### Step 6: TF-IDF Vectorization

TF-IDF stands for Term Frequency-Inverse Document Frequency. It converts resume text and job description text into numerical vectors.

The project uses `TfidfVectorizer` with a maximum of 5,000 features and an n-gram range of (1, 2). This allows the system to consider individual words and two-word combinations.

### Step 7: Cosine Similarity

Cosine similarity is used to calculate the textual similarity between each resume and the Data Analyst job description.

The similarity scores are multiplied by 100 to obtain a percentage-like scale. Higher scores indicate greater textual similarity.

### Step 8: Weighted Skill Matching

The system assigns different weights to required technical skills according to their importance.

Python and SQL receive higher weights, while other required skills are assigned their respective weights.

The weighted skill matching score is calculated by dividing the total weight of matched skills by the total weight of required skills and multiplying the result by 100.

### Step 9: Combined Candidate Matching Score

The system combines textual similarity and weighted skill matching to generate the final candidate matching score.

**Formula:**

Candidate Matching Score = (0.40 × Similarity Score) + (0.60 × Weighted Skill Match Score)

The formula assigns 40% importance to textual similarity and 60% importance to weighted skill matching.

### Step 10: Candidate Ranking

Candidates are sorted in descending order based on their combined matching scores. The system assigns ranking positions to candidates and identifies the top-ranked resumes.

### Step 11: Missing Skills Identification

The system compares each candidate's extracted skills with the required skills in the job description. It identifies matched skills and skills that were not detected in the resume.

### Step 12: Candidate Evaluation

Candidates are classified into three categories according to their matching scores.

- Strong Match: Score greater than or equal to 75.
- Moderate Match: Score greater than or equal to 50 and below 75.
- Low Match: Score below 50.

These thresholds are illustrative project settings and require validation before practical recruitment use.

### Step 13: Explainable Candidate Screening

The system generates explanations for candidate scores. These explanations include candidate identification, matching score, similarity score, skill matching score, candidate status, matched skills, and missing skills.

### Step 14: Data Visualization

The project generates visualizations to understand candidate matching scores, candidate evaluation categories, skill distributions, and relationships between textual similarity and skill matching.

### Step 15: Performance Summary and Report Generation

The system calculates project-level summary information, including the total number of resumes processed, average matching score, highest matching score, lowest matching score, average skill coverage, and candidate evaluation counts.

The results are exported into CSV and report files for further analysis.

## 6. Technical Skills Used for Data Analyst Screening

The sample Data Analyst job description includes the following required skills:

- Python
- SQL
- Excel
- Power BI
- Tableau
- Statistics
- Machine Learning
- Data Visualization

The system uses a predefined skill dictionary to identify these skills in resume text.

## 7. Skill Weight Configuration

The project uses the following skill weights:

- Python: 1.5
- SQL: 1.5
- Excel: 1.0
- Power BI: 1.2
- Tableau: 1.0
- Statistics: 1.0
- Machine Learning: 1.0
- Data Visualization: 1.0

These weights are manually assigned project parameters and are not learned from recruitment data.

## 8. Project Results

The executed Jupyter Notebook produced the following project-level results for the selected Data Analyst job description.

**Total Resumes Processed:** 2,484

**Average Candidate Matching Score:** 4.98

**Highest Candidate Matching Score:** 59.56

**Lowest Candidate Matching Score:** 0.00

**Average Skill Coverage:** 7.10%

**Strong Match Candidates:** 0

**Moderate Match Candidates:** 4

**Low Match Candidates:** 2,480

The results indicate that four resumes were classified as Moderate Match, while the remaining resumes were classified as Low Match. No resumes reached the Strong Match threshold.

The highest combined matching score was approximately 59.56.

These results reflect the selected job description, predefined skill dictionary, scoring formula, and evaluation thresholds. They should not be interpreted as validated recruitment outcomes or actual measures of candidate quality.

## 9. Generated Visualizations

The project generates graphs to understand resume characteristics and candidate screening results.

The visualizations include:

- Resume Distribution by Job Category.
- Distribution of Resume Length.
- Top 10 Resume Categories.
- Top 15 Skills Found in Resumes.
- Top 10 Resume Similarity Scores.
- Resume Similarity Score Distribution.
- Top 10 Candidates by Matching Score.
- Candidate Matching Score Distribution.
- Candidate Evaluation Distribution.
- Similarity Score versus Weighted Skill Match Score.

These visualizations help explain the distribution of resumes, extracted skills, and candidate matching results.

## 10. Project Outputs

The project generates several output files for analysis and reporting.

The outputs include:

- Cleaned Resume Dataset.
- Resume Skill Extraction Results.
- Skill Frequency Analysis.
- Required Job Skills.
- TF-IDF Feature Information.
- Resume Similarity Scores.
- Candidate Matching Scores.
- Ranked Candidate Results.
- Top 10 Candidate Results.
- Candidate Skill Analysis.
- Final Candidate Evaluation.
- Explainable Candidate Screening Report.
- Project Performance Metrics.
- Candidate Status Counts.
- Top Resume Skills.
- Project Performance Report in TXT format.
- Project Report in PDF format.

Generated output files are stored in the `outputs` folder, while graphs are stored in the `graphs` folder.

Only non-sensitive, aggregated results should be published publicly.

## 11. Project Folder Structure

The recommended repository structure is:

Resume-Candidate-Screening-System/

    Resume & Candidate Screening System.ipynb

    README.md

    requirements.txt

    dataset/
        README.md

    graphs/
        resume_category_distribution.png
        resume_length_distribution.png
        top_10_categories.png
        top_15_resume_skills.png
        similarity_score_distribution.png
        candidate_evaluation_summary.png

    outputs/
        README.md

The original Resume.csv dataset and identifiable candidate-level results should remain outside the public repository.

## 12. Installation and Setup

First, clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Resume-Candidate-Screening-System.git
```

Move into the project directory:

```bash
cd Resume-Candidate-Screening-System
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook:

`Resume & Candidate Screening System.ipynb`

Download the Resume Dataset from Kaggle separately.

Place the downloaded `Resume.csv` file in your local dataset folder or select it using the file selection window provided in the notebook.

Run the notebook cells sequentially from beginning to end.

The notebook uses NLTK resources for preprocessing. If required, download the necessary NLTK resources when prompted by the notebook.

## 13. Requirements

The following Python libraries are required:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
nltk
jupyter
```

## 14. Limitations

The skill extraction process depends on a predefined dictionary and may not identify every skill variation or synonym.

TF-IDF and cosine similarity measure textual similarity rather than actual candidate ability.

The weighted scoring formula uses manually assigned weights and has not been validated against real recruitment outcomes.

Resume formatting and wording can affect skill extraction and similarity results.

The project dataset does not provide validated hiring suitability labels for the selected Data Analyst job description. Therefore, accuracy, precision, recall, F1-score, and ROC-AUC are not reported as model performance metrics.

The system should be used as a decision-support tool, and human review is necessary before any recruitment decision.

## 15. Ethical Considerations

Candidate information must be handled responsibly and confidentially.

The system should not use sensitive personal attributes such as gender, religion, caste, or other protected characteristics to rank candidates.

Automated matching scores should not be treated as definitive judgments about candidate abilities or suitability.

Recruiters should independently review resumes and verify candidate qualifications before making hiring decisions.

## 16. Future Enhancements

Future improvements may include integrating advanced NLP models such as BERT and transformer-based language models for better semantic understanding.

A PDF resume parser can be added to extract resume text directly from uploaded PDF files.

A web-based interface can be developed using Streamlit or Flask to allow users to upload resumes and job descriptions.

Additional features may include synonym recognition, experience extraction, education analysis, semantic skill matching, and interactive candidate dashboards.

The scoring method can also be calibrated using a properly labeled dataset and evaluated with appropriate performance metrics.

## 17. Conclusion

The Resume and Candidate Screening System demonstrates the application of machine learning and natural language processing techniques in preliminary recruitment screening.

The project combines text preprocessing, dictionary-based skill extraction, TF-IDF vectorization, cosine similarity, weighted skill matching, candidate ranking, and explainable screening.

It provides a structured approach to comparing resumes with job requirements and identifying relevant skills and missing skills.

Through this project, practical knowledge of Python programming, data analysis, natural language processing, feature extraction, text similarity, machine learning libraries, and data visualization is demonstrated.

The system is intended to support human recruiters rather than replace human decision-making.

## 18. Author

**Thammagoni Swetha Goud**  
BCA Student | KL University  
Machine Learning Project – Future Interns Task 3 (2026)

---

## 19. References

Resume Dataset – Kaggle:  
https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset

Python Documentation:  
https://www.python.org/

Pandas Documentation:  
https://pandas.pydata.org/

NumPy Documentation:  
https://numpy.org/

Scikit-learn Documentation:  
https://scikit-learn.org/

NLTK Documentation:  
https://www.nltk.org/

Matplotlib Documentation:  
https://matplotlib.org/

Seaborn Documentation:  
https://seaborn.pydata.org/
