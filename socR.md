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
`Year.clu` - File contains mistakes and can't be read. I cleaned it and created `YearC.clu`.     

We look at the years for hits (DC.clu = 1).     
```
Choose both partitions
Year as 2nd 
DC as 1st 
Extract SubPartition (2nd from 1st) 
```
Info on hits by years: 
```
25. Extracting from C23 vertices determined by C24 [1] (6274)
==============================================================================
Dimension: 6274
The lowest value:     0
The highest value: 2022

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        23    0.3666        23    0.3666      6221
      1992        33    0.5260        56    0.8926       186
      1993       127    2.0242       183    2.9168       138
      1994       135    2.1517       318    5.0685         1
      1995       153    2.4386       471    7.5072         3
      1996       148    2.3589       619    9.8661       564
      1997       157    2.5024       776   12.3685       444
      1998       145    2.3111       921   14.6796       746
      1999       181    2.8849      1102   17.5646       906
      2000       180    2.8690      1282   20.4335       891
      2001       169    2.6937      1451   23.1272      1249
      2002       148    2.3589      1599   25.4861      1434
      2003       165    2.6299      1764   28.1160      1422
      2004       154    2.4546      1918   30.5706      1734
      2005       122    1.9445      2040   32.5151      1967
      2006       167    2.6618      2207   35.1769      1889
      2007       157    2.5024      2364   37.6793      2054
      2008       125    1.9923      2489   39.6717      2320
      2009       184    2.9327      2673   42.6044      2429
      2010       205    3.2675      2878   45.8719      2618
      2011       220    3.5065      3098   49.3784      2616
      2012       222    3.5384      3320   52.9168      3043
      2013       237    3.7775      3557   56.6943      3045
      2014       255    4.0644      3812   60.7587      3502
      2015       304    4.8454      4116   65.6041      3756
      2016       326    5.1960      4442   70.8001      4061
      2017       337    5.3714      4779   76.1715      4387
      2018       359    5.7220      5138   81.8935      4724
      2019       370    5.8974      5508   87.7909      4851
      2020       359    5.7220      5867   93.5129      5082
      2021       365    5.8177      6232   99.3306      5404
      2022        42    0.6694      6274  100.0000      5793
 ----------------------------------------------------------------
       Sum      6274  100.0000
```

### WAr for 2010 - 2021 

Now let's take only 2010 - 2021 for WA network:     
```
2-Mode Network: Rows=6274, Cols=5131
`YearC_hits.clu` = 6274
Create constant partition (5131)(1) 
Fuse partitions (2023 as partition of Authors) 
Binarize partition [2010-2021, 2023)
Extract subnetwork 
Network - 2-mode networks - Partition into 2 modes
Binarise partition (1) - as 1st 
Input degree partition - as 2nd 
Max of 2 partitions
Operations - Network + Partition - Extract [1-*] 
```
Save as `WAry.net`   
```
Info on 2-Mode Network 13. WAry (6800)
==============================================================================
2-Mode Network.
Number of vertices (n): 6800
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  5741              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 67              0
----------------------------------------------------------
2-Mode Network: Rows=3559, Cols=3241
Density [2-Mode] = 0.00049771
Average Degree = 1.68852941
```

### WJr for 2010 - 2021 
Let's do the same for the journals, as for the authors. 
```
2-Mode Network: Rows=6274, Cols=130
`YearC_hits.clu` = 6274
Create constant partition (130)(1) 
Fuse partitions (2023 as partition of Journals) 
Binarize partition [2010-2021, 2023)
Extract subnetwork 
Network - 2-mode networks - Partition into 2 modes
Binarise partition (1) - as 1st 
Input degree partition - as 2nd 
Max of 2 partitions
Operations - Network + Partition - Extract [1-*] 
```
Save as `WJry.net`   
```
Info on 2-Mode Network 15. WJry (3668)
==============================================================================
2-Mode Network.
Number of vertices (n): 3668
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  3620              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 26              0
----------------------------------------------------------
2-Mode Network: Rows=3559, Cols=109
Density [2-Mode] = 0.00933156
Average Degree = 1.97382770
```

### WKr for 2010-2021 
```
2-Mode Network: Rows=6274, Cols=7698
`YearC_hits.clu` = 6274
Create constant partition (7698)(1) 
Fuse partitions (2023 as partition of Keywords) 
Binarize partition [2010-2021, 2023)
Extract subnetwork 
Network - 2-mode networks - Partition into 2 modes
Binarise partition (1) - as 1st 
Input degree partition - as 2nd 
Max of 2 partitions
Operations - Network + Partition - Extract [1-*] 
```
Save as `WJry.net`   
```
Info on 2-Mode Network 17. WKry (10309)
==============================================================================
2-Mode Network.
Number of vertices (n): 10309
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 47308              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=3559, Cols=6750
Density [2-Mode] = 0.00196926
Average Degree = 9.17799981
```

### Years clustering for 2010 - 2021 
Also saved the file Year_hits_2010-2021.clu of 3559 nodes.

## Shrink Authors in WAry

We have to remove merge some names of the authors, which we identified before as problematic: 
* `YANITSKI_O` and `YANITSKY_O` 
* `PODVOISK_D` and `PODVOYSK_D` 
* `RADAEV_V` and `VALEREVI_R` (didn't find) 
* `DOBRYAKO_M` and `SERGEEVN_D`(didn't find) 
* `TROTSUK_I` and `TOTSUK_I`
* `TOSHCHEN_Z` and `TOSCHENK_Z`(didn't find) 

The process is the following:    
```
Network WAry.net: 
Transpose network
2-Mode Network: Rows=3241, Cols=3559
Create empty cluster (3241) 
Find the numbers of nodes for the needed pairs of authors: 
`YANITSKI_O` - 5 
`YANITSKY_O` - 114
Open cluster - Add vertices 
Cluster - Make partition [dimension - number of authors -- 3241]
Partition --  Binarize partition [1-*]: 
Create Constant partition (3559) 
Choose partition from Cluster Binarized - as 1st
Choose Constant - as 2nd
Fuse partitions
Binarize partition (1)
Shrinking
...
Repeat for: 
`PODVOISK_D` - 578
`PODVOYSK_D` - 719 
... Cluster - Make partition [dimension - number of authors -- 3240]

`TROTSUK_I` - 670 
`TOTSUK_I`- 1694
... Cluster - Make partition [dimension - number of authors -- 3240]
...

Transpose network
```
Save network: WArys.net. Info on it: 
```
==============================================================================
Info on 2-Mode Network 22. WArys (6797)
==============================================================================
2-Mode Network.
Number of vertices (n): 6797
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           5737              0
Number of lines with value#1              2              0
----------------------------------------------------------
Total number of lines                  5739              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 65              0
----------------------------------------------------------
2-Mode Network: Rows=3559, Cols=3238
Density [2-Mode] = 0.00049800
Average Degree = 1.68868619
```

In these network, there are **multiple lines**. We should check and remove them.      
We made it for `WJry.net` --> `WJry+.net` and `WArys.net` --> `WJrys+.net` (for `WKry.net` everything was OK).    