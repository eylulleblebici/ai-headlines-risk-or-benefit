# AI across different news areas: benefit or risk?

## Question
Do news headlines present AI as a benefit or a risk, and does this
differ across areas of health, education, work and security?

## Data Collection
I collected 116 English headlines by hand from Google News, checking different timelines. Each headline was labelled as “benefit” or “risk” based on just the headline. Neutral or mixed headlines and repeated news stories were left out. 

## Method
I used two tools from scikit-learn: TF-IDF, which turns each headline’s words into numbers, and logistic regression, which learns which words tend to go with each label. The model learned from 76 examples and then was tested on the remaining 40 headlines. Both groups were randomly chosen and stratified. 

## Results

### Headlines

I ran some simple code to count benefit and risk for each of the four areas. 

116 headlines

| Area | Benefit | Risk |
|---|---|---|
| Education | 9 | 20 |
| Health | 12 | 17 |
| Security | 4 | 25 |
| Work | 7 | 22 |

Risk headlines outnumbered benefit headlines in all 4 areas. The gap is largest in news related to security, and lowest in news related to health. 

### Model Performance:

* Accuracy was measured as 70%, which falls below the baseline of 72.5% (the score percentage of always guessing “risk” without reading the headlines), meaning the model did not perform well in telling benefit and risk apart from each other. 
* Words that pushed towards “benefit” included “helps”, “use”, “powered”, “education”, “schools”, while words that pushed towards risk included “concerns”, “fears”, “security”, “medical”, “workers”. Some words such as “medical” and “education” indicate topics that are more associated with benefit or risk. 
    * Example of a mistake: “AI Translation Is Opening Doors for Students, Families and Schools” was predicted as “risk”. This mistake may have been caused by the model predicting risk based on one of the words, such as “students”

## Reflection on using computational methods
I built the model to test whether benefit and risk framing in news could be sorted automatically if I had a larger corpus. Although this model couldn’t perform better than the baseline, testing it showed automated methods need to be checked before trusting their output. The model could perform better if there were more examples of “benefit”, collected using the same criteria as before. 

## Limitations
The following are the limitations of this work:
- The sample was small, consisting of 116 headlines
- The sample was imbalanced, having more cases of risk than benefit overall. To partly alleviate, I added (class_weight="balanced") to the code since the labels are skewed, to give extra weight to benefit examples. 
- I did all the labelling, which could increase bias of personal judgment in the process.
- The data relies solely on English-language headlines and mainly US news. 
- Although I kept the search terms neutral  (AI Work, AI Students; Teachers; Schools, AI Cybersecurity; Security, AI Health; Doctors), source choices and search terms still affect the results. 

## How to run
Open ClassifyHeadlines.ipynb, upload headlines.csv and run the cells in order.
