[[Full data|fulldata]]        
[[Subsets|subsets]]

# Data 
The data from WoS were collected by [Dalibor Fiala](https://scholar.google.com/citations?user=qFA7Fw4AAAAJ&hl=en).      
The data are aploaded to our YandexDisc folder: 
```
... ANR-Lab General\PROJECTS\WoS Russian Science\WoS Russia\RawData\WoS data Russia
```
It contains a set of the folders for each year, where the files with full WoS descriptions of the publications (up to 500 in each file) are stored. 
WoS data fields description is provided [here](https://images.webofknowledge.com/images/help/WOS/hs_wos_fieldtags.html).

## Combined dataset 
To form a combined dataset, the following code in R can be used: 
```
getwd()
files <- dir()
files
if (is.element(el = "CompleteWoSDataBase.txt", set = files) == TRUE) file.remove("CompleteWoSDataBase.txt")
for (i in 1:length(files)){
  tmp <- readLines(files[i])
  cat(tmp, file = "CompleteRISDataBase.txt", sep = "\n", append = TRUE)
}
```

## Networks construction 
The information on how to install and work with **WoS2Pajek** is availabe [here](https://docs.google.com/document/d/1ELk9X03MGDjoqClULSO2FyCwxhY8guE7rF4zHWskE0Y/edit?usp=sharing).