AI systems can cause a variety of fairness-related harms, including harms involving people’s individual experiences with AI systems or the ways that AI systems represent the groups to which they belong. Prioritizing fairness in AI systems is a sociotechnical challenge.
Responsible AI Guidelines suggest the best way to build fairness, interpretability, privacy, and security into these systems.
<br/>

![](https://github.com/microsoft/AcceleratedML/blob/534985007b932e38985d9c44e5de951a3cfe1768/Resources/ResponsibleAI_Pipeline.png)
![](https://github.com/microsoft/AcceleratedML/blob/534985007b932e38985d9c44e5de951a3cfe1768/Resources/ResponsibleAI_Explained.png)

<br/>
1. **Error Analysis:**
<br/>
Error analysis is a fairly very important steps in the whole ML lifecycle, this helps in identifying the behaviour of model and also correct it as needed at different level.
<br/>
Error could be because of many reason, let's start with input,
<br/>
**Input/Data:** Accelerated framework, helps to identify if there is any error associated with data by checking 
	i) Missing data
	ii)Ensuring appropriate train and test split
	iii) Augmenting data
<br/>
**Feature Selection: **
<br/>Another level of error may occur because of inappropriate feature selection or data leak
<br/>
	i) Accelerated ML aims to determine data leak by applying different framework which are common in practice (Yet to be implemented)
	ii)It also aims to determine outliers so because of outliers the model should not get impacted (Yet to be implemented)
	iii) Accelerated ML also aims to determine model drift which is basically change in the data distribution of train and test on production, which may result into wrong prediction (yet to be implemented)
<br/>	
**Others:**
<br/>Other area where the model could go wrong would be performance metric, basically which performance metric is good for what scenario, e.g. if we have imbalance data then simple accuracy as performance metric might not be good as this might favor the dominant class if our model is simply predicting dominant class as class label.
<br/>
Also Accelerated ML, aims to compare baseline model with new model to determine if the new model is better than base model or not. (yet to be implemented)