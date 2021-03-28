# Introduction
This repository is a collection of code projects that I took up in my personal time, outside of my professional role as a data scientist in my organisation. Majority of this code is in the form of Jypyter Notebooks, although this is not representative of the code I write within my firm. This page gives a brief summary about each of the projects in this repository. The repository has been organised such that each project has a separate folder and I will refer to the folder names in the descriptions below.

## Company Financials and Ratios
### Folder: CompanyFinancialsandRatios
### Description:
I am presently studying the subject of Security Analysis from the book with the same title by Graham and Dodd. The analysis of a business to determine whether it is fit to serve as a safe and lucrative instrument for investing money in involves a detailed study of its financial health. The first step to this analysis is a list of key financial indicators called 'Financial Ratios'. These ratios are published in the public domain by various websites. With the intention of studying the financial ratios of a large number of companies listed in national indices, I undertook the project of collating a dataset of companies listed in the National Stock Exchange and their financial ratios. This involved parsing webpages for data and recording it in a data frame while still respecting the resources of the server on which the information is hosted. This was achieved with the code contained in the repository. The code was hosted on a server and it ran for a period of 15 days by the end of which the required data set was produced.
### Outcome:
The data set was used to arrive at a recommendation which has generated an annual return of 16%. Beating the benchmark by 5%.

## Kaggle Cord-19 Challenge
### Folder: KaggleCord-19Challenge
### Description:
With the onset of the global pandemic, a challenge to parse literature from the fields of Biotechnology, Medicine and Public health was announced on Kaggle. It was remarked that with the rapid developments in the three areas around the COVID-19 virus, researchers and policy makers were finding it difficult to keep abreast of all the new findings and summarising them. The ask was to develop Natural Language Processing based techniques to deal with the corpus of scientific literature and generate actionable insights. With this in mind, I put together a framework of literature review based on lemmatisation and agglomerative clustering to arrive at knowledge maps that enable researchers to identify promising articles visually. The notebooks contain the cluster maps and detail the methodology used.
### Outcome:
There are two notebooks that address different aspects of the pandemic:
1. What is known about transmission, incubation and environmental stability of the virus?
2. What is know about the risk factors and populations at risk?

## Kaggle Sales Prediction
### Folder: KaggleSalesPrediction
### Description: 
This code repository is in response to the Kaggle Challenge of predicting future sales for a chain of department stores. The sales data is available for three years, daily, across all the store outlets and for all products sold. This makes the task of predicting the sales given a product and a store particularly challenging. We developed our models in two parts:
1. We used an LSTM to handle the time series aspect of the data, using the LSTM to predict the sales in January (the target month) given the sales in October, November and December.
2. We then used an ensemble voting model which took as input the prediction from the LSTM and corrected it using other engineered features like category of the item, price of the item, average monthly sales of the shop etc.
The code was developed in Google Colab and we built a pipeline to submit our predictions from Colab. This project is a work in progress and w continue to enhance the model.

## Natural Language Processing for Prospecting and Lead Generation
### Folder: NLP
### Description:
I was part of a team of developers competing in a Hackathon where we had to put together an application that use NLP techniques to generate meaningful leads on individuals for the Asset Management Business. 
### Outcome:
I used Spacy to:
1. Perform Named Entity Recognition and Sentiment Analysis on news feed related to a person
2. Event extraction by clustering of vector embeddings of headlines to extract events related to the person.
3. As a final output a timeline of event was presented to the user given the name of the person.
A challenge to overcome was that a lot of the headlines were simply click baits and conveyed no information about the individual, 
4. I have developed a sample click-bait detector using a fully connected neural network that is trained on a data set that I collated myself. 
The detector can detect click baits with an F1 score of 83%.

## Time Series Analysis of Stock Prices
### Folder: TimeseriesAnalysisofStocks
### Description: 
The central idea was to make build a portfolio of a single call and a single put option profitable. Given the option pay off diagram of such a portfolio, it is critical that we estimate when the graph of the stock price will exit a certain price band determined by the strike prices of the call and the put. 
### Outcome:
The striking observation in this regard is that the average time it takes for the stock price to escape the band is equal to 3 to 4 days for most stocks, thus it is independent of the choice of the stock. However when we take into account the cost of the option or its mere availability, we see that the waiting time before the price escapes the band is too high. Thus this may not be a viable means of portfolio construction. However the scatter plots which indicate how much time the stock spent in a particular price bucket, is an interesting indicator of its intrinsic value. The scatter plots are included in the notebook.

## A database of snakes
### Folder: SnakeDatabase
### Description:
My Kid is into snakes and loves reading about different species. I was getting tired of hearing facts about snakes all day long, so I decided to show him how we could tabulate all the information he was giving me. It turned out to be a winning solution. He was excited about the table  and I could learn the art of constructing datasets. We were collecting the snake's:
1. length, 
2. diet, 
3. distribution, 
4. toxicity, 
5. type of venom
6. Venom Yield
7. Lethal Dose
8. Genus
9. Family
10. A picture.
### Outcome:
I wrote a small python script which would run all these searches in google and return a dictionary with the information. We then entered that into an excel spreadsheet which is a part of this repository.


