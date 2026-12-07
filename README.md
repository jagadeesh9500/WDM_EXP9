### EX9 Preprocessing on Twitter Data using Rapidminer
### DATE: 07/12/2026
### AIM: To implement preprocessing technique on Twitter Data using Rapidminer
### Description: 
<div align = "justify">
RapidMiner provides data mining and machine learning procedures including: data loading and transformation (ETL), data preprocessing and visualization, 
predictive analytics and statistical modeling, evaluation, and deployment. RapidMiner is written in the Java programming language. 
RapidMiner provides a GUI to design and execute analytical workflows. Those workflows are called “Processes” in RapidMiner and they consist of multiple “Operators”. 
Each operator performs a single task within the process, and the output of each operator forms the input of the next one. Alternatively, the engine can be called from 
other programs or used as an API. Individual functions can be called from the command line. 
RapidMiner provides learning schemes, models and algorithms and can be extended using R and Python scripts.

### Procedure:
1) ***Import Twitter data:*** Import the Twitter data into RapidMiner. You can do this by selecting the appropriate
data source operator, such as "Read Excel" or "Read CSV," and specifying the location of your Twitter data
file.
2) ***Preprocess data:*** Preprocess the imported data to clean and prepare it for text processing. Use the following
operators for preprocessing:
    <p>a. Tokenize: Split the text into individual words or tokens.
    <p>b. Transform Cases: Convert the text to lowercase or uppercase to ensure consistency.
    <p>c. Remove Stopwords: Remove common words that do not provide much meaningful information.
    <p>d. Remove Special Characters: Eliminate special characters, such as punctuation marks or symbols.
    <p>e. Remove Numbers: Exclude numeric values from the text.
3) ***Stemming:*** Apply stemming to reduce words to their root forms. You can use operators like "Stem (Porter)"
for this purpose.


### Output:

<img width="830" height="653" alt="Screenshot 2026-12-07 162534" src="https://github.com/user-attachments/assets/acf16acd-4cfe-4e0d-87cd-be98c30d622e" />

<img width="1147" height="757" alt="Screenshot 2026-12-07 162525" src="https://github.com/user-attachments/assets/399fc897-1fae-4914-9928-f2042b6435d4" />

<img width="1357" height="852" alt="Screenshot 2026-12-07 162513" src="https://github.com/user-attachments/assets/c3991954-7807-421e-94da-12d5dc0d369d" />


### Result:
Thus, the preprocessing technique on Twitter Data using Rapidminer was implemented successfully.
