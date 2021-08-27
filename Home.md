Copyright (c) Microsoft Corporation
<br/>Licensed under the MIT License

# Introduction
Traditional machine learning model development is resource-intensive, requiring significant domain/statistical knowledge and time to produce and compare dozens of models. 
With automated machine learning, the time it takes to get production-ready ML models with great ease and efficiency highly accelerates. However, the Automated Machine Learning does not yet provide much in terms of data preparation and feature engineering. 
The AcceleratedML framework tries to solve this problem at scale as well as simplifies the overall process for the user. It leverages the Azure Automated ML coupled with components like Data Profiler, Data Sampler, Data Cleanser, Anomaly Detector which ensures quality data as a critical pre-step for building the ML model. This is powered with Telemetry, DevOps and Power BI integration, thus providing the users with a one-stop shop solution to productionize any ML model. The framework aims at ‘Democratizing’ AI all the while maintaining the vision of ‘Responsible’ AI.

> - [WiKi](https://github.com/microsoft/AcceleratedML/blob/534985007b932e38985d9c44e5de951a3cfe1768/Resources/AcceleratedML.pptx)

# Getting Started
## Prerequisites 
   1. Azure Databricks 
   2. Auto Tune Model Notebooks **(Master, Trigger notebooks)**
   3. Azure ML Services workspace 
   4. Python cluster in Databricks with configurations as mentioned in Installations link above (PyPi library azureml-sdk[automl],azureml-opendatasets, azureml-widgets in cluster) 
   5. For sample to be used in notebook- [Real Estate Data](http://archive.ics.uci.edu/ml/datasets/Real+estate+valuation+data+set![image](https://user-images.githubusercontent.com/52777362/128715027-7d636c8c-7e9e-4e9d-a4a3-12284079f76e.png) 
)

## Using the Notebooks
1. AMLMasterNotebook: Contains all the base functions used Data Acquisition, EDA, Sampling, Cleansing, Anomaly Detection, Azure AutoML Trigger, AutoML Trigger bypassing authentication to Azure ML(used for pipelining the notebook). 
2. AMLMasterNotebook- Trigger: Function calls in order to perform a pipeline of tasks. 

## Framework Components
1.	[Exploratory Data Analysis](https://github.com/microsoft/AcceleratedML/wiki/Exploratory-Data-Analysis-(EDA))
2.	[Data Sampling](https://github.com/microsoft/AcceleratedML/wiki/Data-Sampling) 
    1. Random Sampling
    2. Stratified Sampling
    3. Systematic Sampling
    4. Cluster Sampling (with SMOTE)
3.	[Data Cleansing](https://github.com/microsoft/AcceleratedML/wiki/Data-Cleanser)
4.	[Anomaly Detection](https://github.com/microsoft/AcceleratedML/wiki/Anomaly-Detection)
5.	[Feature Selection](https://github.com/microsoft/AcceleratedML/wiki/Feature-Selection)
6.	[Azure Auto ML Trigger](https://github.com/microsoft/AcceleratedML/wiki/Azure-Auto-ML-Trigger)
    (*Azure Component encapsulated with all cofigs and parameters)
7.	[Responsible AI Guidelines](https://github.com/microsoft/AcceleratedML/wiki/Responsible-AI-Guidelines) 
    1. Error Analysis
    2. Model Interpretation and Exploration
    3. Fairlearn to detect Fairness of the data and model 
    4. Identify & Remove Biasness in data
    5. SmartNoise to maintain PII data secrecy
8.	[Telemetry & DevOps Integration for Pipelining](https://github.com/microsoft/AcceleratedML/wiki/Telemetry-&-DevOps-Integration-for-Pipelining)
9.      [Sample Runs](https://github.com/microsoft/AcceleratedML/wiki/Sample-Runs)

![](https://github.com/microsoft/AcceleratedML/blob/534985007b932e38985d9c44e5de951a3cfe1768/Resources/Pipeline.png)