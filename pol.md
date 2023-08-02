# Political science data preprocessing
## For Pajek
I used the same approach as for sociology, and got the following results:      

WoS2Pajek parameters
```
WoS  dir:  C:\wos2pajek15
ML   dir:  c:\Python27\Lib\site-packages\MontyLingua-2.1\Python
Proj dir:  C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Political science
WoS file:  C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Political science/CompleteData_Political Science.txt
MaxNum  :  10000000
step    :  100
ISI name:  0
clean   :  True
keywords:  [True, True, True, False]
titles  :  True
index   :  0
```
Files: 
```
*** FILES:
year of publication partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Political science\Year.clu
described / cited only partition: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Political science\DC.clu
number of pages vector: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Political science\NP.vec
citation network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Political science\Cite.net
works X journals network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Political science\WJ.net
works X keywords network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Political science\WK.net
works X authors  network: C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/Projects/WoS Russian Science/WoS Russia/Subsets/Preprocessing for Pajek/Political science\WA.net
finished: Wed Aug  2 23:01:58 2023
time used:  0:01:32.074000
***
```
Number of bibliographic units: 
```
number of works      =  76343
number of authors    =  38915
number of journals   =  6057
number of keywords   =  6353
number of records    =  3854
number of duplicates =  21
clean WoS data  : clean.WoS
works + titles  : titles.csv
```
The number of authors in hits:
```
Info: Rows=76343, Cols=38915
Make constant partition with the 2nd number (38915) (value = 1)
Open DC.clu - 1st partition
Constant partition - 2nd partition
Fuse partitions
Extract subnetwork according to partition 1-*
2-mode partition
Network - 2-mode networks - Partition into 2 modes
Binarise partition (1)
Input degree partition
Max of 2 partitions
Operations - Network + Partition - Extract 1-*
Save as WAr
```
Info on WAr:
```
==============================================================================
Info on 2-Mode Network 7. Extracting N6 according to C22 [1-*] (7508)
==============================================================================
2-Mode Network.
Number of vertices (n): 7508
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  6508              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 95              0
----------------------------------------------------------
2-Mode Network: Rows=3833, Cols=3675
Density [2-Mode] = 0.00046201
Average Degree = 1.73361747
```
The number of authors is **3675**.

Top-20 authors: 
```
2. Input Degree of N7 (7508)
==============================================================================
Dimension: 7508
The lowest value:                         0.0000
The highest value:                       56.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      3909                     56.0000   GOLOSOV_G
         2      4162                     38.0000   GEL'MAN_V
         3      4720                     35.0000   CHUGROV_S
         4      4215                     27.0000   LUKIN_A
         5      4540                     26.0000   MALINOVA_O
         6      4394                     26.0000   LAPKIN_V
         7      4806                     21.0000   KOROTAYE_A
         8      4518                     21.0000   GAMAN-GO_O
         9      4465                     21.0000   SEMENENK_I
        10      4057                     20.0000   BUSYGINA_I
        11      3897                     20.0000   MELVILLE_A
        12      4684                     20.0000   LIBMAN_A
        13      4389                     20.0000   PANTIN_V
        14      4016                     19.0000   SHESTOPA_E
        15      4506                     19.0000   ROZOV_N
        16      3935                     18.0000   VOSKRESS_A
        17      3847                     17.0000   KRYSHTAN_O
        18      4802                     16.0000   REUTER_O
        19      4953                     15.0000   OKUNEV_I
        20      3881                     14.0000   TRENIN_D
--------------------------------------------------------
Sum (all values):                      6508.0000
```