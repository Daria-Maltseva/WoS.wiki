# Sociology data reduced -- preprocessing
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
## Reduced networks    
