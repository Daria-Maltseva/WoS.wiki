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

## Data preprocessing 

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
We got 6824 authors. Network `WArns.net`






















































