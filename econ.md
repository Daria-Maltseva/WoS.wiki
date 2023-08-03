# Business and economics data preprocessing
## For Pajek
We used the same approach as for Sociology.     
WoS2Pajek parameters: 
```
WoS  dir:  C:\wos2pajek15
ML   dir:  c:\Python27\Lib\site-packages\MontyLingua-2.1\Python
Proj dir:  C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Business and Economics
WoS file:  C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Business and Economics/CompleteData_Business & Economics.txt
MaxNum  :  1000000
step    :  1000
ISI name:  0
clean   :  True
keywords:  [True, True, True, False]
titles  :  True
index   :  0
```
Files: 
```
*** FILES:
year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Business and Economics\Year.clu
described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Business and Economics\DC.clu
number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Business and Economics\NP.vec
citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Business and Economics\Cite.net
works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Business and Economics\WJ.net
works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Business and Economics\WK.net
works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Business and Economics\WA.net
finished: Thu Aug  3 10:54:55 2023
time used:  0:09:10.292000
```
Bibliographic units: 
```
>>> End of processing of WoS file
number of works      =  366764
number of authors    =  164923
number of journals   =  31150
number of keywords   =  15051
number of records    =  22839
number of duplicates =  125
clean WoS data  : clean.WoS
works + titles  : titles.csv
```

The number of authors in **hits**:
```
Info: Rows=366764, Cols=164923
Make constant partition with the 2nd number (164923) (value = 1)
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
==============================================================================
Info on 2-Mode Network 10. Extracting N9 according to C31 [1-*] (48930)
==============================================================================
2-Mode Network.
Number of vertices (n): 48930
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 57035              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                930              0
----------------------------------------------------------

2-Mode Network: Rows=22714, Cols=26216
Density [2-Mode] = 0.00009578
Average Degree = 2.33128960
```
The number of authors is **26216**.

Top-20 authors are:
```
Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     25606                    123.0000   KULIKOV_A
         2     25613                    103.0000   YAGUDINA_R
         3     31536                     71.0000   VERTAKOV_Y
         4     24658                     70.0000   POPOV_E
         5     24814                     69.0000   VOLCHIK_V
         6     24794                     67.0000   MAMEDOV_O
         7     33786                     67.0000   FERRARIS_A
         8     26366                     65.0000   AVXENTYE_M
         9     31549                     64.0000   PLOTNIKO_V
        10     26584                     62.0000   ILYIN_V
        11     24770                     62.0000   VLASOV_M
        12     29595                     59.0000   MEISSNER_D
        13     25495                     59.0000   SHASTITK_A
        14     25607                     56.0000   KRYSANOV_I
        15     31025                     54.0000   IVANOV_E
        16     28309                     53.0000   OMELYANO_V
        17     26368                     52.0000   KOLBIN_A
        18     27814                     51.0000   BALATSKY_E
        19     23285                     51.0000   YAKOVLEV_A
        20     25475                     46.0000   SHIROKOV_G
--------------------------------------------------------
Sum (all values):                     57035.0000
```