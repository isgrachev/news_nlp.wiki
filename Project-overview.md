Dataset https://huggingface.co/datasets/SetFit/bbc-news contains 2,225 news articles labeled with one of 5 categories: business, entertainment, politics, sport or tech. 

Labelling a new article based on its contents is a classification task, this repo aims to compare approaches to solve this task

---

# Data overview

The train dataset is separated into training and validation subsets in a 80/20 proportion, with training subset containing 980 articles, validation dataset containing 245 articles. The biggest training article contains 25,483 symbols, the smallest - 501 symbol

## Target

The target is a categorical variable. Train data is balanced:

![image](https://github.com/user-attachments/assets/89de1358-18c5-4624-b421-9bbc4e853dd5)
