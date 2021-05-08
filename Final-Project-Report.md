
## Project Description:
## 1. Project Title and Team Members: 
## Project title: 
## Analysis of COVID-19 Impact on the Job Sectors 
## Team Members:
## 1) Chaturvedi Devna
## 2) Muppalla Gireesh Kumar
## 3) Yarava Yugandhar
## 4) Gundumogula Mani Sai
## Introduction:
The coronavirus outbreak accelerated during March 2020 and continued to spread globally. Certain cities and the communities turned out to be more vulnerable, which critically impacted the workforce. The pandemic has crumpled specific industries. A countries economy has its roots in different sectors. Primarily the cities and various metropolitan areas specialize as they are the hub for multiple industries, for example, Finance in New York, Information Technology in Seattle, and so on. 
The industries heavily impacted by COVID-19 encompass leisure and hospitality. There were heavy closures in the initial 8 – 10 months, and many workers in various sectors faced the highest unemployment rate. As the economies are still reviving from the pandemic's ripples, there are still many concerns amongst employers, contractors, students, part-time employees about their future in the current market scenario and their place in it. 

## Background
Since the pandemic began in March 2020, apart from being a Health crisis, COVID-19 has turned out to be a financial one. Closing of businesses, job losses, reduction in working hours, lowering the pay scales, layoffs are unfolding into a recession situation. About 25 – 26 million Americans have already filed for unemployment insurance by June 2020.  The job losses seem to concentrate on the areas that are directly getting impacted by COVID-19 restrictions: the social media platforms, namely Facebook, LinkedIn, and Twitter. Twitter is one of the most reliable platforms providing real-time information on critical topics and ensuring that people are aware of the recent market trends catering to various sectors.
Unemployment is one of the most critical issues in the present scenario. Tracking the wave of unemployment through social media and analyzing the results can help the workforce make them aware and help them make informed decisions. The project aims at addressing the unemployment problem through the project we are implementing by data analysis and visualization.

## Related Work
Shikah J. Alsunaidi and Abdullah M. Almuhaideb (2021) analyzed that controlling the epidemics like COVID- 19 requires understanding the characteristics and behavior. This analysis process can be done aptly by identifying, collecting, and exploring the related big data. Although, big data plays a significant role in broadening the horizon required to build knowledge which is quintessential for decision making and taking preventive measures. The vast amount of data from various sources related to covid-19 possess challenges, so there is a need to thoroughly review the roles of big data tools in controlling the spread of covid-19 and devise a framework based on the current application for streamlining covid research. The research analyzed the contributions made by several scientists and analysts in the domain of extensive data analysis to develop several applications, thereby managing and controlling the covid-19 pandemic.[1]
Wenjie Chen (2020) reported how the pandemic had desiccated the labor market gravely; real-time data helps track the job losses globally. This article indeed has provided the data to give insights into the behaviors of employers. Since indeed provides a piece of in-depth information on real-time data has broad coverage in online job postings. The results explicitly display the demand of jobs for women has been taking a severe toll followed by low-skilled workers who are being a victim falling further behind to get employment opportunities. The workplaces are shutting down, the trend of job postings on web portals online seems to be plunging to more than half compared to the previous requirements. An alarming sign for the country’s economy. The importance of high-frequency data collected from various sources, to name a few restaurants, reservations, vaccination data, mobile phone data, retail activity, is being closely scrutinized. The data analysis has helped determine the imbalanced effect of the crisis on various industry sectors and respective genders, especially women.[2]
GREG ROSALSKY(2020) displays how the organization is harnessing big data, devising a method to combat and finding solutions to the rising of inequality and the decline of mobility in the USA. Opportunity Insights is a research organization where economists analyze an array of digital data from a massive number of people, including various sectors and classes of people like customers, workers, businesses, taxpayers, and government agencies. The data is published on the website. Since the organization can collect an immense amount of data that can be filtered out from the available portals, the organization could narrow down those who the pandemic has most impacted. Small businesses, low-income workers, in-person service providers within the metropolitan areas are among the devastated population. Although the employment rates stabilize for high-wage workers, the job scenario for low-wage workers still hangs in the balance. [3]

Kelvin Tetz, Randall Sakamoto (2021) answered how alternative measures could be designed to frame recovery speed. Various agencies and firms worldwide are trying to fill the gap by utilizing big data techniques and erudite modeling, giving insights into real-time data of market segments. These are strong indicators providing a robust and sturdy trajectory of the economy retrieval rates and exploring the hands for the market performance. It analyzes the challenges with traditional data and how big data provides an upper edge in exploration and data analysis. The unemployment rate of a nation is a strong indication of the overall economic performance—the leveraging of the dataset to understand consumers' sentiment. The datasets gathered can offer a brief view of the activity of consumers. The activity in restaurants, online shopping trends encompass various areas impacted and the path of recovery from the pandemic.[4]

## Goals and Objectives

### Motivation
The COVID-19 situation has impacted the workforce causing many professionals to lose their jobs globally in many sectors, namely, IT, Hardware, Banking, Finance, Telecom. The concept of big data and its services have been implemented in various sectors to analyze this impact. 
We streamlined the process of analyzing social media data using the existing techniques, visualize the data in a feasible way.

### Significance
As the workforce is globally getting impacted by COVID-19, the government should track the people getting unemployed. The project analysis helps to answer the following questions 
1) How is the economy of the country getting impacted? 
2) To design policies on how to tackle the situation.
Big data supports the analysis of abundant amounts of data with great efficiency. Using the data extracted from Twitter, we can perform the analysis to deduce the job losses in various sectors, look at the sectors most affected by the pandemic. Also, this analysis can help the workforce to make their decision in an informed manner.
## Objectives
### •To analyze the number of people worldwide who suffered from job losses, people searching for jobs in the current market situation about various sectors.
### •To analyze the data based on job sectors, job losses, gender, age group, etc.
### •We will be using a combination of tools using Hadoop Ecosystem, RDBMS, SNScrape, Twitter API, and python to collect the data, store, analyze and visualize the data.
### •Using Spark Sql/dataframe to perform queries on the data ec-xtracted from twitter
### •To analyze the data and filter data using Solr/Lucene by performing queries

## Features
### •Analysis of real-time tweets from Twitter using SNScrape and Twitter API.
### •Pre-processing the text data using NLP libraries.
### •Extracting data from Twitter and loading it to SQL
### •Performing ETL using Sqoop to import and export data between RDBMS and HDFS.
### •Querying using HQL

## Project Model
### Architecture Diagram with explanation
![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/1.JPG?raw=true)

### The architecture diagram as represented describes the stepwise execution of the project model
### 1) Tweet Collection
### The tweet collection is the most important step for data analysis and visualization. The data is extracted from twitter using the twitter API. We started the tweet collection process by creating an account in Twitter developer API. This process is essential, after creating the account we received API tokens and credentials to extract the tweets. Tweets are the most essential elements of twitter. The tweets have a well-defined structure and format on the basis of which they are stored having various attributes attached to each respective tweet. For example a simple tweet :
### Text: This is a BDP project 
### The JSON for this particular tweet/text will be a mix of root-level attributes:
![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/2.JPG?raw=true)

### In our project model we have extracted tweets pertaining to covid-19, unemployment, jobloss using the twitter API. Ater extracting the tweets using Tweepy and twitter APIs using python the tweets were stored in SQL database, a staging database for uploading the queries into Hive and HDFS. The queries in the CSV file format are then uploaded into HDFS. 
The data collected from the tweets are processed in two ways:
### Part 1) Performing Spark Sql processing
### Part 2) Uploading the data to hive and performing Hive queries

## •Part 1) Spark data frame/ Spark Sql

### a) Spark data frame/ Spark Sql
Spark SQL is used to perform various queries on the dataset. Since spark provided a multitude of applications allowing us to scale and execute queries on thousand of nodes, it can help us generate various sets of table, dataframes based on the information required to be extracted from a dataset.
### b) Sentiment Analysis
Sentiment Analysis is performed on the extracted data to analyze how people have expressed their attitudes on twitter providing deep insights on the job loss scenario in the market. Analyzing the losses in different sectors, amongst different classes in countries like India, USE respectively. 
### c) Use matplot lib to envision the results
The visualization of results is performed using python library matplotlib. This tools helps in graphically representing the plots and visualize the results to give a proper understanding. We have plotted the results depicting the job losses in various sectors like IT, pharma and in various countries.

## •Part 2: Uploading the data to hive and performing Hive queries

### a) Uploading the csv data to hive using SQL as a staging database and performing Hive queries
The data extracted from twitter on job losses and unemployment is uploaded to hive/hdfs. The HDFS file system can handle a large amount of data and makes the analysis of data faster. Using hive, we performed various queries by Hive query languages to extract relevant information from the data. 
### Workflow Diagram with explanation

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/3.jpg?raw=true)
 
### 1.Analysis of real-time twitter tweets from Twitter using SNScrape and twitter API.
### 2.Pre-processing the text data using NLP libraries.
### 3.Extracting data from Twitter and loading it to SQL
### 4.Performing ETL using Sqoop to import and export data between RDBMS and HDFS.
### 5.Querying using HQL 

## Dataset
### •Detailed Description of the Dataset
### The data we are collecting focuses on job losses and unemployment. The social media platform we have selected for data extraction is Twitter. We are collecting Twitter data using Twitter batch API using Twitter developer account credentials. All tweets are in CSV format. The collected data has an array of information about a tweet like Datetime, Tweet Id, Text, Username, Language, conversation Id, retweet Count, quoted Tweet, like Count, retweeted Tweet. The hashtags used to scrape the data are Covid-19, CovidatWork, unemployment, coronavirus, pandemic, career, working poor, poverty.

## Detail Design of Features with Diagram

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/4.JPG?raw=true)

## Features
### •Analysis of real-time tweets from Twitter using SNScrape and Twitter API.
### •Pre-processing the text data using NLP libraries.
### •Extracting data from Twitter and loading it to SQL
### •Performing ETL using Sqoop to import and export data between RDBMS and HDFS.
### •Querying using HQL
### •Loading the data to spark and performing spark queries
### •Visualizing the results using matplotlib
### •Perform queries using Solr/Lucene

## Analysis of Data

### Data pre-processing using Spark and Hadoop

## •Analysis of Data
### For the data extraction from Twitter, an account is created in Twitter Developers API. Then API tokens and credentials received are used to download tweets using tweepy and Twitter streaming API in python and stored tweets into CSV file. 7.8 million records of Twitter extracted from January to December 2020 using SNScrape. We are performing real-time data extraction using Twitter API.
Implementation
### Step 1: Extracting Text using SNScrape and Twitter API from Twitter
### The first step includes extracting text data from Twitter using SNScrape and Twitter API: Hashtags used: Covid-19, CovidatWork, unemployment, coronavirus, pandemic, career, working poor, poverty. Saving the data to a shared drive. In our project model we have extracted tweets pertaining to covid-19, unemployment, job losses using the twitter API. After extracting the tweets using Tweepy and twitter APIs using python the tweets were stored in SQL database, a staging database for uploading the queries into Hive and HDFS. The queries in the CSV file format are then uploaded into HDFS. 

### a) Importing tweepy and json to extract text data from twitter

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/5.jpg?raw=true)

### b) Using tweepy provide the hashtags for which the data is to be extracted. 

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/6.png?raw=true)
 
### c) Give the path for the text file to save the extracted tweets 

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/7.png?raw=true)

### d) Scrape the data from twitter using snscrape 

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/8.png?raw=true)
 
### Result: 700,000 tweets are collected from twitter encompassing tweets on unemployment and covid-19 scenario. 
### After extracting the tweets two different sets of analysis are performed
### •Part a) Spark data frame/ Spark Sql
### •Part b) Loading the data to Hive

## Part A) Spark data frame/ Spark Sql
### Step 1) SPARK/SQL queries
### The tweets are imported in a csv file and using Spark Sql queries analysis is performed

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/9.png?raw=true)
 
###  a) The number of tweets fetched on unemployment due to COVID-19 using sparl.sql query to create a dataframe.

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/10.png?raw=true)
 

 
### b) Spark Sql query to determine the loss of jobs in IT sector using tweets data

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/12.png?raw=true)

### c) Spark Sql query to determine the impact of unemployment in construction sector using tweets data

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/13.png?raw=true)
 
### d) Spark Sql query to determine the impact of unemployment in marketing sector using tweets data

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/14.png?raw=true)
 
### e) Spark Sql query to determine the impact of unemployment in Pharmaceutical sector using tweets data

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/15.png?raw=true)
 
### f) Spark Sql query to determine the impact of unemployment in Banking sector using tweets data  

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/16.png?raw=true)

### g) Query to determine the location of top 10 tweets

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/17.jpg?raw=true)

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/17.jpg?raw=true)


## Step 2: Perform Sentiment Analysis
### a) Sentiment Analysis Graph

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/19.jpg?raw=true)
 
### b) Word Cloud on whole data

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/20.jpg?raw=true)
 
### c) Word Cloud on positive data

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/21.jpg?raw=true)
 
### d) Word Cloud on negative sentiments
 
![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/22.jpg?raw=true)

## Part B) Loading the data to Hive
### Step 1: Imported the data to SQL server
### The data extracted from twitter is loaded into SQL server directly. The SQL database acts as a staging database between Twitter API and Hadoop hive. ### After completing the incremental loads to transfer the data to Hive using sqoop , the data s truncated from SQL database. 
 
![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/23.png?raw=true)

### Step 2: Export the data from SQL to HADOOP - HIVE using Sqoop

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/24.png?raw=true)

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/25.png?raw=true)

### Step 3: Viewed the data using by retrieving top 5 records in Hive

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/26.png?raw=true)
 
### Step 4: Visualizing the data using Hue
 
![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/27.png?raw=true)


## Results Evaluation:
### Diagrams and Charts depicting the results of Data analysis and exploration

## Result 1:  We have used matplot lib to display the results obtained by performing Data analysis 
## The pie chart below show the job losses distribution sector wise 

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Results/1.png?raw=true) 

## Result 2: The pie chart displays the percentage of Job loss distribution in various countries

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Results/2.png?raw=true)

## Result 3: The bar graph below shows the distribution of job losses in USA sector wise 

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Results/3.png?raw=true)

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Results/4.png?raw=true)

  
## Result 4: Job losses in India sector wise

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Results/5.png?raw=true)

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Results/6.png?raw=true)

## Result 5: Total number of tweets corresponding to unemployment due to COVID-19

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Implementation/11.png?raw=true)


## Result 6: The count of the tweets is performed using Spark actions and transformations. The query provides the number of job losses in each of the provided sectors as enlisted below. 

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Results/spark%20sql.JPG?raw=true)
 
## Result 7: Total number of tweets corresponding to unemployment due to COVID-19 in China

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Results/7.jpeg?raw=true)

![Alt text](https://github.com/ManiSaiGundumogula/UMKC-BDP-Increment-2/blob/main/Final%20Report%20Screenshots/Results/china.jpg?raw=true)
 
## Project Management
### Implementation Status Report 
### Work Completed
### Description
### Phase 1 and Phase 2 of the project focused on Designing the project, investigating the datasets, flow of the project, and tools required for implementation.
### Phase 3 of the project composes of Data Analysis and Visualization of data through sentiment Analysis and performing data analysis. Loading data into Solr and perform queries.
## Responsibility (Task, Person)
Phase 1- Design and Analysis
Design of the project – Yugandhar Yarava
Investigating the datasets – Mani Sai Gundumogula
Designing the flow of the project – Devna Chaturvedi
Decide the tools to be used for implementation - Gireesh Kumar Muppalla 
Phase 2 – Extract, Transform and Loading of Data
Extracting Text using SNScrape and Twitter API from Twitter – Mani Sai Gundumogula 
Pre-processing of Text Data in Python – Gireesh Kumar
Imported the data to SQL server – Yugandhar Yarava
Export the data from SQL to HADOOP - HIVE using Sqoop – Devna Chaturvedi
Phase 3 – Visualization and Analysis
Loading Data into Spark and use pyspark for data analysis – Devna Chaturvedi
Spark queries for data analysis and statistics using SPARK SQL – Gireesh Kumar Muppalla
Sentiment Analysis using Matplotlib and Seaborn - Yugandhar Yarava
Loading Data into Solr and implement queries on Solr Mani Sai Gundumogula

## Contributions
### Gireesh Kumar Muppalla – 25%
### Mani Sai Gundumogula – 25%
### Devna Chaturvedi – 25%
### Yugandhar Yarava – 25%

## Conclusion:
### For the project execution we started by collecting data from twitter using Twitter API. After that we used the big data tools to analyze the data and find patterns between job loss, unemployment due to covid-19. The results obtained from the analysis display a strong pattern and impact of covid – 19 related job losses in various sector in countries like India, USA and China. The big data tools used for data analysis Spark, Hadoop – Hive queries and sentiment analysis using matplot library for visualization. 


## Assignment 1 – Story Telling 
### Who?
### The workforce who are an inevitable part of the society, having an impact on the economy of the country and the organizations can benefit from the analysis and making them aware that how the COVID-19 has  required millions to work from home affected work productivity, creativity, and innovation. Young people are concerned about the future and their place within it, millions of students who are looking out for jobs in various sectors of the industry need help.
## What?
### The covid-19 pandemic started affecting the global economy and the workforce hardly in March 2019, and continues to affect the global workforce and different sectors of the telecom as well as health sectors As per International Labor organization the updated estimates and analysis suggest that there have been 8.8% of global working hours losses in 2020 as compared to the fourth quarter of 2019 which is equivalent to 255 million full-time jobs.
## When?
### The pandemic covid-19 hit hard in March, affecting millions of people encapsulating a major workforce of the society. The workforce involved full-time employees, contractors, healthcare workers. The effects of pandemic had both pros and cons depending on the type of workforce getting impacted.
## Where?
### It doesn’t matter whichever is the sector the entire world and all the sectors have been severely impacted; the degree of impact may differ. As per an ILO report.
### There are certain sectors in the world although who have been hit worst as per the reports from International labor organization. The top 4 sectors are food and accommodation. Retail and wholesale, business services and administration and manufacturing.
## Why?
### Several concerns are building up related to the staffing for full-time employees, as well as new graduates who are exploring the job industry, looking for full-time, part-time or contracting jobs. A slowdown in recruiting can have decremental affects  on the future pipeline of skilled workforce.
## How?
### Several concerns are building up related to the staffing for full-time employees, as well as new graduates who are exploring the job industry, looking for full-time, part-time or contracting jobs. A slowdown in recruiting can have decremental affects  on the future pipeline of skilled workforce

## Assignment 2 – Story Telling 

## Who?
### The data is related to the story's main characters, the people who are facing the brunt of unemployment in various sectors. The data extracted comes from the tweets of people who have disclosed their issues and concerns on unemployment. The use of hashtags like unemployment in combination with COVID-19, covidatwork, poverty, working poor shows how people are getting subjected to the loss of employment hours and layoffs.
## What?
### The event happening at workplaces like unemployment, the closing of businesses, loss in total working hours, less compensation for work are rampant due to the pandemic. This data analysis can help prospective people looking for jobs in the current market scenario and focus on specific employment opportunities making them more aware of the real-time situation.
## When?
### The event started in March 2020 and has been spreading rapidly. People react to the unemployment scenario on social media platforms, especially on Twitter, where the hashtags covid-19 in conjugation with unemployment hashtags help filter the data focused on unemployed people. The data is collected in real-time from twitter. 7.8 million tweets are collected till now. The data collected from Twitter using SNScrape is from January 2020 to December 2020.
## Where?
### Globally, from all over the world the data is extracted using Twitter. As a significant proportion of the society is composed of the workforce, the data is relevant to various age groups and multiple sectors. Thus, we are working on this dataset considering all the factors. The data is collected from Twitter to explore the global scenario and filter the top 10 countries who are getting impacted.
## Why?
### Most people initially believed that the unemployment wave would halt, and the situation will normalize, but this doesn’t seem to happen in the present scenario. Industries and the workforce are striving hard to restore normality. The concern of unemployment surrounding the people is our motivation behind doing the tweet data collection and perform the data analysis. 
## Calibration 1
### The problem project and explained in project increment 1 describes the global scenario on unemployment and our story's characters getting impacted by it. Assignment 2 emphasizes how the data collected relates to the problem and the characters mentioned in assignment 1. The conditions of unemployment, job losses, closing of businesses, loss in compensations the needs of the story in assignment 1 align with the assignment 2 data extracted from Twitter.


## Assignment 3 – Story Telling 
## Who?
### It has multiple uses, and below, we explain the use case to show how helpful the data analysis of job loss using big data tools can be to the users. The project uses bigdata tools  like Hadoop/Hive, Spark SQL queries to extract relevant information and Natural language processing technology to understand the sentence structure. The model processes the information extracts the tweet information from twitter and progressively analyses the results to analyze job losses in various sectors. It also shows the sectors getting impacted the most.
## What?
### The group of data scientists have applied Big data tools namely Spark, Hadoop and Hive. Spark SQL queries are used to perform sentiment analysis. Hive queries are performed by uploading the data into HDFS and writing queries in Hive Query language. 














## When?
### The data collected from the tweets is in the time period of January 2020 to December 2020. It took one month for the data scientist to extract the data in real-time from twitter and using SNScrape to extract the data for one year. This helped in drawing a trend of job losses in various sectors and its impact in countries like India and USA.
## Where?
### The data encompasses the job losses and unemployment scenario in India and USA respectively.

## Assignment 4 – Story Telling 

## Who?
### The main characters are the people, the essential part of the economy, the workforce impacting the economy of the country. 
## What?
### The project model helps in discerning the impact of unemployment in different business sectors. It also shows the attitude and sentiment of people towards the job scenario in the COVID-19 situation.
## Why?
### Our aim is to make people aware of the job scenario currently, and big data tools extensively help in analyzing the massive amount of data which is at our disposal. The people who are looking for employment depending on the basis of sectors and fresh graduates can explore opportunities in different sectors. The information provided using this analysis will help them in taking informed career decisions.

## Assignment 5
## Who?
### The people all around the globe are gravely impacted by the pandemic. The tweets extracted from twitter formed our dataset. Amongst the tweets collected the data from India, US and China were over-sampled and rest other tweets were under sampled. 
## What?
### The data extracted is generic data and it has no information which could endanger or harm any person. The identity of the people is not revealed in the data. The data is a sample representation of the massive population impacted by COVID-19 and represents different age-groups of people from various countries.
## When?
### There will be no cultural or social impact on the population since the dataset doesn’t populate any personal or confidential information of the person. The fairness of the data needs to be evaluated from time to time.
## Where?
### The group of scientists have collected the data from a social media platform named Twitter. This data is available globally and people all over the globe have access to this data, so the data have no issues or concerns related to privacy or security. The data we have collected using an API developed by Twitter itself, which guarantees the complete authenticity of the data. 
## Why? 
### In the development of project model and its execution the data used is completely generic and available globally, so there aren’t any issues pertaining to data privacy or security of information, also the data doesn’t contain any medical id or personal information revealing the identity of the person. 

References:
[1] https://www.mdpi.com/1424-8220/21/7/2282/pdf
[2] https://www.imf.org/external/pubs/ft/fandd/2020/12/value-of-real-time-data-in-covid-crisis-chen.htm
[3] https://www.npr.org/sections/money/2020/10/27/927842540/the-dark-side-of-the-recovery-revealed-in-big-data
[4] https://www.mossadams.com/articles/2021/04/new-data-sets-in-the-covid-19-economy?feed=48a85739-6730-4e48-a13a-4b76202ff26b
[5] https://www.hdfstutorial.com/sqoop-architecture/
[6] http://hadoop.apache.org/
[7] https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html
[8] https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html
[9] http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html
[10] https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html
[11] https://hadoop.apache.org/docs/r1.2.1/commands_manual.pdf
[12] https://linoxide.com/images/hadoop-hdfs-commands-cheatsheet-900x1500.png
[13] https://www.thegeekstuff.com/2015/02/hadoop-command-reference/#comments
[14]https://www.ilo.org/wcmsp5/groups/public/@dgreports/@dcomm/documents/briefingnote/wcms_767028.pdf
[15]https://www.ilo.org/wcmsp5/groups/public/@dgreports/@dcomm/documents/briefingnote/wcms_767028.pdf
[16] https://www.pwc.com/us/en.html
[17] https://www.washingtonpost.com/news/wonk/wp/2014/04/07/twitter-is-surprisingly-accurate-at-predicting-unemployment/

