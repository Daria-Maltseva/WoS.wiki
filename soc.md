# Sociology data preprocessing 
`Data are available here: ANR-Lab General\Projects\WoS Russian Science\WoS Russia\Subsets\Preprocessing for Pajek\Sociology`
## For Pajek 
We used the program WoS2Pajek. The description of how to use it is available [here](https://docs.google.com/document/d/1ELk9X03MGDjoqClULSO2FyCwxhY8guE7rF4zHWskE0Y/edit?usp=sharing). However, this time it didn't work well, and I had to check again all the settings, and didn't find the problem. The problem was solved when I opened Compiled Python File (black) instead of Python file (no console) (white). The trace of the data processing was shown in console file. I used the files with "WOS" extension (manually changed and saved file's name using "").   

WoS2Pajek parameters 
```
WoS  dir:  C:\wos2pajek15
ML   dir:  c:\Python27\Lib\site-packages\MontyLingua-2.1\Python
Proj dir:  C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Sociology
WoS file:  C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Sociology/CompleteData_Sociology.wos
MaxNum  :  10000000
step    :  200
ISI name:  0
clean   :  True
keywords:  [True, True, True, False]
titles  :  True
index   :  0
```

Files: 
```
*** FILES:
year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Sociology\Year.clu
described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Sociology\DC.clu
number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Sociology\NP.vec
citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Sociology\Cite.net
works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Sociology\WJ.net
works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Sociology\WK.net
works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Sociology\WA.net
finished: Wed Aug  2 22:22:26 2023
time used:  0:02:34.224000
***
```

The number of bibliographic units: 
```
>>> End of processing of WoS file
number of works      =  108614
number of authors    =  53351
number of journals   =  8964
number of keywords   =  8827
number of records    =  7915
number of duplicates =  35
clean WoS data  : clean.WoS
works + titles  : titles.csv
```

The number of authors in hits:  
```
Info: Rows=108614, Cols=53351
Make constant partition with the 2nd number (53351) (value = 1)
Open DC.clu - 1st partition
Constant partition - 2nd partition
Fuse partitions
Extract subnetwork according to partition
2-mode partition
Network - 2-mode networks - Partition into 2 modes
Binarise partition (1)
Input degree partition
Max of 2 partitions
Operations - Network + Partition
Save as WAr
```
Info on WAr: 
```
Info on 2-Mode Network 4. Extracting N2 according to C13 [1-*] (14708)
==============================================================================
2-Mode Network.
Number of vertices (n): 14708
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 12508              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                167              0
----------------------------------------------------------

2-Mode Network: Rows=7880, Cols=6828
Density [2-Mode] = 0.00023247
Average Degree = 1.70084308
```
The number of authors is **6828**.      

Top-20 authors are: 
```
1. Input Degree of N4 (14708)
==============================================================================
Dimension: 14708
The lowest value:                         0.0000
The highest value:                       70.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     10707                     70.0000   TROTSUK_I
         2      7957                     51.0000   TOSHCHEN_Z
         3      8862                     42.0000   KRAVCHEN_S
         4      7894                     40.0000   LAPIN_N
         5      8176                     37.0000   ZBOROVSK_G
         6      8478                     35.0000   RADAEV_V
         7      9815                     34.0000   PUZANOVA_Z
         8      8152                     32.0000   IVANOV_V
         9      8559                     32.0000   GORSHKOV_M
        10      9065                     31.0000   ROMANOVS_N
        11      9189                     27.0000   NARBUT_N
        12      8486                     27.0000   GOLENKOV_Z
        13     10451                     25.0000   SOKOLOV_M
        14      9288                     25.0000   BARSUKOV_S
        15      9240                     25.0000   TIKHONOV_N
        16      8489                     25.0000   YANITSKY_O
        17      8312                     25.0000   LEVASHOV_V
        18      8149                     23.0000   FILIPPOV_A
        19      7895                     23.0000   SOROKIN_P
        20      8182                     21.0000   DMITRIEV_A
--------------------------------------------------------
Sum (all values):                     12508.0000
```

## Shrinking network WA

First, we should remove multiple lines. To check their nature, we removed multiple lines using SUM, and got the [subset of WA net](https://github.com/Daria-Maltseva/WoS/blob/main/WA_multiple%20lines.net) of 283 nodes (152 W and 131 A) with 157 lines. This is a kind of mistake, and we should remove multiple lines just to SINGLE LINES (saved as `WArn.net`). 
   
As some same authors can be split into several labels, at first we look at the [distribution of authors with the largest number of works](https://github.com/Daria-Maltseva/WoS/blob/main/Top%20authors%20by%20degree.xlsx) and visually inspect if we see anything. We looked at the top-200 authors (with at least 7 publications) and found the following cases:     
`7896	-- YANITSKI_O`    
`8489	-- YANITSKY_O`     
`and `     
`10376	-- PODVOISK_D`     
`10855	-- PODVOYSK_D`     
These cases should be shrunk into 2 nodes (YANITSKY_O and PODVOYSK_D). 
We also notices strange names: 
`VALEREVI_R` (which should be for "Radaev" Valerevich, Radaev Vadim) -- 10262       
`SERGEEVN_D` (connected to Radaev above) -- 10263     
In the `clean.WoS` file we found that the last name goes for Sergeevna, DM -- Sergeevna, Dobryakova Mariya. This name should be Dobryako_M in the current file of Pajek. We are right --  DOBRYAKO_M (10283). 
The change should be:     
`10262  - RADAEV_V (8478)`
`10263 - DOBRYAKO_M (10283). `
Some other strage names can also pop up in the results, and we will have to change them.     
We make the changes using `shrink network` option.  
```
Transpose network (as we transpose, we have to find the numbers of nodes again). 
2-Mode Network: Rows=6828 (A), Cols=7880 (W)
Create empty cluster
Find the nodes numbers: 
`16	-- YANITSKI_O`    
`609	-- YANITSKY_O`     
Open - Add vertices 
Cluster - Make partition [dimension - number of authors -- 6828]
Partition --  Binarize partition [1-*]: 

 Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      6826   99.9707      6826   99.9707         1
         1         2    0.0293      6828  100.0000        16
 ----------------------------------------------------------------
       Sum      6828  100.0000

Create Constant partition (7880) 
Choose partition from Cluster - as 1st
Choose Constant - as 2nd
Fuse partitions
Binarize partition (1)
Shrinking
... 
repeat with all authors    
`2495	-- PODVOISK_D`     
`2974	-- PODVOYSK_D` 
-- 
`599  -- RADAEV_V`
`2382 -- VALEREVI_R`
--
`2402 - DOBRYAKO_M`
`2382 - SERGEEVN_D`
... 
Transpose network
Save network: 
 
Info on 2-Mode Network 15. Transpose of N14 [2-Mode] (14704)
==============================================================================
2-Mode Network.
Number of vertices (n): 14704
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 12341              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=7880, Cols=6824
Density [2-Mode] = 0.00022950
Average Degree = 1.67859086
```
We got 6824 authors. Network `WArns.net`. This network is to be used for further analysis.       
I will check and change the names of the authors manually (as Pajek can choose not the canonical one).   
```
  7881 "#SERGEEVN_D"   -->> DOBRYAKO_M                         
  7882 "#RADAEV_V"                             
  7883 "#PODVOISK_D"                          
  7884 "#YANITSKI_O"      
```

## Subnetwork WA for 2010-2021 
To compare our data with eLibrary, we will have to make a subnetwork of `WArns.net` for 2010-2021. We will use partition `Year.clu`. 
2-Mode Network: Rows=7880, Cols=6824  
`Year.clu` - File contains mistakes and can't be read. I cleaned it and created `YearC.clu`.     
For 108614 of all works, we have 0 value for 1876 nodes. There are other "strange" dates, like 1005, 1196, etc.     
We look at the years for hits (`DC.clu` = 1).     
```
Choose both partitions
Extract SubPartition (2nd from 1st) 
```
Saved as `YearC_hits.clu` (we can look at the distributin in our general analysis). 
```
42. Extracting from C39 vertices determined by C40 [1] (7880)
==============================================================================
Dimension: 7880
The lowest value:     0
The highest value: 2022

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        25    0.3173        25    0.3173      7385
      1992        65    0.8249        90    1.1421       168
      1993       158    2.0051       248    3.1472       150
      1994       147    1.8655       395    5.0127         1
      1995       182    2.3096       577    7.3223         3
      1996       174    2.2081       751    9.5305       687
      1997       195    2.4746       946   12.0051       553
      1998       193    2.4492      1139   14.4543       917
      1999       215    2.7284      1354   17.1827      1130
      2000       193    2.4492      1547   19.6320      1115
      2001       183    2.3223      1730   21.9543      1518
      2002       162    2.0558      1892   24.0102      1724
      2003       185    2.3477      2077   26.3579      1706
      2004       163    2.0685      2240   28.4264      1895
      2005       142    1.8020      2382   30.2284      2256
      2006       180    2.2843      2562   32.5127      2216
      2007       182    2.3096      2744   34.8223      2405
      2008       167    2.1193      2911   36.9416      2720
      2009       217    2.7538      3128   39.6954      2867
      2010       237    3.0076      3365   42.7030      3106
      2011       241    3.0584      3606   45.7614      3104
      2012       270    3.4264      3876   49.1878      3582
      2013       277    3.5152      4153   52.7030      3587
      2014       338    4.2893      4491   56.9924      4129
      2015       366    4.6447      4857   61.6371      4467
      2016       437    5.5457      5294   67.1827      4833
      2017       407    5.1650      5701   72.3477      5270
      2018       433    5.4949      6134   77.8426      5677
      2019       779    9.8858      6913   87.7284      5818
      2020       460    5.8376      7373   93.5660      6111
      2021       460    5.8376      7833   99.4036      6836
      2022        47    0.5964      7880  100.0000      7325
 ----------------------------------------------------------------
       Sum      7880  100.0000
````
Now let's take only 2010 - 2021: 
```
2-Mode Network: Rows=7880, Cols=6824 
`YearC_hits.clu` = 7880 
Create constant partition (6824)(1) 
Fuse partitions (2023 as partition of A) 
---
  Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        25    0.1700        25    0.1700 SHAMIEV_K(0):0095327X211062932
      1992        65    0.4421        90    0.6121 SHEVYAKO_A(1992):3
      1993       158    1.0745       248    1.6866 KON_I(1993)16:395
      1994       147    0.9997       395    2.6863 ILYINSKY_I(1994)4:513
...
      2021       460    3.1284      7833   53.2712 BASOV_N(2021)9:376
      2022        47    0.3196      7880   53.5909 KOZITSIN_I(2022)46:120
      2023      6824   46.4091     14704  100.0000 #SERGEEVN_D
 ----------------------------------------------------------------
       Sum     14704  100.0000
---
Binarize partition [2010-2021, 2023)
--- 
50. Binarized C46 [2010-2021,2023] (14704)
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3175   21.5928      3175   21.5928 ILYINSKY_I(1994)4:513
         1     11529   78.4072     14704  100.0000 YANITSKY_O(2011):3
 ----------------------------------------------------------------
       Sum     14704  100.0000
---
Operations -- Network + Partition 
```
We got the network `WArns_2010-2021.net`
```
Info on 2-Mode Network 17. WArns_2010-2021 (11529)
==============================================================================
2-Mode Network.
Number of vertices (n): 11529
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  7966              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=4705, Cols=6824
Density [2-Mode] = 0.00024811
Average Degree = 1.38190650
```
! We also needed to reduce the number of authors is here. I'm not doing it here, as I have another dataset consisted of articles, with which I work. 
Also saved the file `Year_hits_2010-2021.clu` of 4705 nodes. 
```
53. Year_hits_2010-2021 (4705)
==============================================================================
Dimension: 4705
The lowest value:  2010
The highest value: 2021

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
      2010       237    5.0372       237    5.0372         3
      2011       241    5.1222       478   10.1594         1
      2012       270    5.7386       748   15.8980       479
      2013       277    5.8874      1025   21.7853       484
      2014       338    7.1838      1363   28.9692      1026
      2015       366    7.7790      1729   36.7481      1364
      2016       437    9.2880      2166   46.0361      1730
      2017       407    8.6504      2573   54.6865      2167
      2018       433    9.2030      3006   63.8895      2574
      2019       779   16.5569      3785   80.4463      2715
      2020       460    9.7768      4245   90.2232      3008
      2021       460    9.7768      4705  100.0000      3733
 ----------------------------------------------------------------
       Sum      4705  100.0000
```