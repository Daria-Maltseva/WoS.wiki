# Sociology data reduced - preprocessing
For the comparison with the data from eLibrary RISC, I needed the "mirror" database from WoS CC. We reduced the subset by removing all works which don't have the type "article" from the `clean.WoS` file obtained at the previous step (by Daria Osokina using Python code). From previously obtained 7880 works, we got 6 274 records.       
Data are available here: `ANR-Lab General\Projects\WoS Russian Science\WoS Russia\Subsets\Preprocessing for Pajek\Sociology - Reduced`. 

## For Pajek 
We used the program WoS2Pajek. I opened Compiled Python File (black) instead of Python file (no console) (white). The trace of the data processing was shown in console file. The file was with "WOS" extension.     
WoS2Pajek parameters     
```
WoS  dir:  C:\wos2pajek15
ML   dir:  c:\Python27\Lib\site-packages\MontyLingua-2.1\Python
Proj dir:  C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets
WoS file:  C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/clean filtered.WoS
MaxNum  :  10000000
step    :  1000
ISI name:  0
clean   :  True
keywords:  [True, True, True, False]
titles  :  True
index   :  True
```
Files:
```
year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets\Year.clu
described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets\DC.clu
number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets\NP.vec
citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets\Cite.net
works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets\WJ.net
works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets\WK.net
works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets\WA.net
finished: Sun Aug 27 08:30:49 2023
time used:  0:00:47.517000
```
The number of bibliographic units:
```
number of works      =  95932
number of authors    =  47004
number of journals   =  7474
number of keywords   =  7698
number of records    =  6274
number of duplicates =  0
clean WoS data  : clean.WoS
works + titles  : titles.csv
works index file: vtxIndex.txt  
```  
## Reduced networks by DC    
### WA 
```
Info: 2-Mode Network: Rows=95932, Cols=47004
Make constant partition with the 2nd number (47004) (value = 1)
Open DC.clu - 1st partition
Constant partition - 2nd partition
Fuse partitions
Extract subnetwork according to partition [1-*]
2-mode partition
Network - 2-mode networks - Partition into 2 modes
Binarise partition (1)
Input degree partition
Max of 2 partitions
Operations - Network + Partition
Save as WAr
```
Info: 
```
Info on 2-Mode Network 3. WAr (11405)
==============================================================================
2-Mode Network.
Number of vertices (n): 11405
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  9361              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                105              0
----------------------------------------------------------

2-Mode Network: Rows=6274, Cols=5131
Density [2-Mode] = 0.00029079
Average Degree = 1.64156072
```
### WJ 
```
2-Mode Network: Rows=95932, Cols=7474
...
Save as WJr
```
Info on network 
```
Info on 2-Mode Network 7. WJr (6404)
==============================================================================
2-Mode Network.
Number of vertices (n): 6404
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  6371              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 27              0
----------------------------------------------------------

2-Mode Network: Rows=6274, Cols=130
Density [2-Mode] = 0.00781124
Average Degree = 1.98969394
```
### WK
```
2-Mode Network: Rows=95932, Cols=7698
don't need to extract keywords, as they exist only for hits 
...
Save as WKr
```
Info on network: 
```
Info on 2-Mode Network 9. WKr (13972)
==============================================================================
2-Mode Network.
Number of vertices (n): 13972
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 62922              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=6274, Cols=7698
Density [2-Mode] = 0.00130281
Average Degree = 9.00687088
```

## Reduced networks by Year 
To compare our data with eLibrary, we will have to make subnetworks for 2010-2021.   
Year.clu - File might contains mistakes and can't be read. I might clean it and created YearC.clu.     

We look at the years for hits (DC.clu = 1).     
```
Choose both partitions
Extract SubPartition (2nd from 1st) 
```
Now let's take only 2010 - 2021:
```
2-Mode Network: Rows=7880, Cols=6824 
`YearC_hits.clu` = 7880 
Create constant partition (6824)(1) 
Fuse partitions (2023 as partition of A) 
Binarize partition [2010-2021, 2023)
We got the network WArns_2010-2021.net
Also saved the file Year_hits_2010-2021.clu of 4705 nodes.
```

## Shrink Authors   