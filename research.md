# Research design
## Aim and tasks 
The current research is so-called "data-driven", as we already have the dataset from WoS 1990-2022 collected and provided to us. However, we should think about the research ideas, tasks and hypotheses.     
Some previous works can provide us some motivation:     
* Ferligoj, A., Kronegger, L., Mali, F., Snijders, T. A., & Doreian, P. (2015). Scientific collaboration dynamics in a national scientific system. Scientometrics, 104(3), 985-1012.
* Cugmas, M., Ferligoj, A., & Kronegger, L. (2016). The stability of co-authorship structures. Scientometrics, 106(1), 163-186.    

Both files are in the YandexDisc folder "Literature". Other literature related to the studies of collaboration can be found in the [file](https://raw.githubusercontent.com/Daria-Maltseva/WoS/main/Collaboration.csv) (also available in the same folder). 

We should formulate the **research object (and subject), aim, tasks, hypotheses, novelty and practical significane of the project**. 

## Working plan   
How we are going to work with these data? The possible steps are:        
> 1. To form a combined dataset - put all publications into one file     
> 2. To analyse the categories of the disciplines and subdisciolines to which the publications belong to (WC and SC fields)       
> 3A. To construct the networks and supplementary files for **all disciplines ** with the program WoS2Pajek        
> 4A. To clean the data for all disciplines through the analysis of networks and supplementary files      

Another approach proposed by Vladimir Batagelj:       
> 2B. To extract all the publications belonging to the category of Sociology (or Social Sciences) in WC and/or SC fields     
> 3B. To construct the networks and supplementary files for **sociology** with the program WoS2Pajek          
> 4B. To clean the data for sociology through the analysis of networks and supplementary files   
> 5. To test the analysis of the obtained networks, which will be further scaled to the whole data 

At the same time, Vlado is supposed to update the WoS2Pajek program, so that it will be able to consider the categories of publications (WC and SC fields) when constructing linked 2-mode networks (W works x WC category, W works x SC category), after which we should be able: 
> 3C. To construct the networks and supplementary files for **all disciplines ** and categories with the program WoS2Pajek       
> 4C. To use cleaned data (step 4A) - networks where the corrections are already done, or proposed (the partitions saying which vertices in networks should be merged), - for adding 2-mode networks of works and categories to them:   
> * to construct networks according to categories
> * to construct networks according to the time periods     
 
> 5C. To analyse the obtained networks based on the example of analysis of the networks for sociology. 
