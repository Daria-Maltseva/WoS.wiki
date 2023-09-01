# WA network analysis 
We created [files for data analysis](https://github.com/Daria-Maltseva/WoS/wiki/soc): 
* `WArns.net`
Lets make some analysis of this network! 

## WA distributions 
Indegree -- number of works of authors: 
```
2. Input Degree of N18 (14704)
==============================================================================
Dimension: 14704
The lowest value:                         0.0000
The highest value:                       68.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     10704                     68.0000   TROTSUK_I
         2      7960                     49.0000   TOSHCHEN_Z
         3      8863                     38.0000   KRAVCHEN_S
         4      7882                     36.0000   #RADAEV_V
         5      8179                     35.0000   ZBOROVSK_G
         6      7884                     35.0000   #YANITSKI_O
         7      7898                     33.0000   LAPIN_N
         8      9816                     33.0000   PUZANOVA_Z
         9      8155                     32.0000   IVANOV_V
        10      9066                     29.0000   ROMANOVS_N
        11      8560                     29.0000   GORSHKOV_M
        12      8488                     27.0000   GOLENKOV_Z
        13      9289                     25.0000   BARSUKOV_S
        14      9241                     25.0000   TIKHONOV_N
        15      9190                     25.0000   NARBUT_N
        16      8315                     25.0000   LEVASHOV_V
        17      8152                     22.0000   FILIPPOV_A
        18     10448                     22.0000   SOKOLOV_M
        19      8185                     21.0000   DMITRIEV_A
        20      8093                     21.0000   STEPANOV_E
--------------------------------------------------------
```
We save this vector to make a distribution of works and authors as `WA_indegree.vec`. 

## Collaboration 
### Co - 1st network of co-authorship 
Non-normalized network, produced by multiplication: 
```
WA - 2-mode network - Transpose 
WA 
Multiply networks 
```
We get the network of 6824 nodes.      
Look at the loops -- Remove loops     
Arcs to Edges - Bidirected only - Min    
Obtained network: 
```
27. Co (6824)
==============================================================================
Number of vertices (n): 6824
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           7107
Number of lines with value#1              0            503
----------------------------------------------------------
Total number of lines                     0           7610
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00032684
Density2 [no loops allowed] = 0.00032689
Average Degree = 2.23036342
```
Line values: 
```
27. Co (6824)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:             14.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]         7107     93.3903         7107   93.3903
 (                1.0000 ...                2.0000]          386      5.0723         7493   98.4625
 (                2.0000 ...                3.0000]           68      0.8936         7561   99.3561
 (                3.0000 ...                4.0000]           24      0.3154         7585   99.6715
 (                4.0000 ...                5.0000]           10      0.1314         7595   99.8029
 (                5.0000 ...                6.0000]            6      0.0788         7601   99.8817
 (                6.0000 ...                7.0000]            4      0.0526         7605   99.9343
 (                7.0000 ...                8.0000]            1      0.0131         7606   99.9474
 (                8.0000 ...                9.0000]            0      0.0000         7606   99.9474
 (                9.0000 ...               10.0000]            1      0.0131         7607   99.9606
 (               10.0000 ...               11.0000]            1      0.0131         7608   99.9737
 (               11.0000 ...               12.0000]            0      0.0000         7608   99.9737
 (               12.0000 ...               13.0000]            1      0.0131         7609   99.9869
 (               13.0000 ...               14.0000]            1      0.0131         7610  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     7610    100.0000
```
Maximum is 14 publications with each other. 

How many authors are collaborative? (= have co-authors?)    
```
54. All Degree Partition of N27 (6824)
==============================================================================
Dimension: 6824
The lowest value:   0
The highest value: 68

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      2021   29.6161      2021   29.6161 #YANITSKI_O
         1      1618   23.7104      3639   53.3265 ILYINSKY_I
         2      1075   15.7532      4714   69.0797 #DOBRYAKO_M
         3       752   11.0199      5466   80.0996 RYBAKOVS_L
         4       658    9.6424      6124   89.7421 YERSHOVA_N
         5       155    2.2714      6279   92.0135 #PODVOISK_D
         6       149    2.1835      6428   94.1970 #RADAEV_V
         7        87    1.2749      6515   95.4719 SOROKIN_P
         8        63    0.9232      6578   96.3951 KOZINA_I
         9        39    0.5715      6617   96.9666 REZNIK_Y
        10        16    0.2345      6633   97.2011 BESTUZHE_I
        11        25    0.3664      6658   97.5674 MEDUSHEV_A
        12        33    0.4836      6691   98.0510 BORISOV_V
        13        25    0.3664      6716   98.4174 SLEPENKO_I
        14        22    0.3224      6738   98.7397 GORSHKOV_M
        15        21    0.3077      6759   99.0475 KOVALENK_Y
        16         7    0.1026      6766   99.1501 ROMANENK_L
        17         3    0.0440      6769   99.1940 SILLASTE_G
        18         3    0.0440      6772   99.2380 BORONOEV_A
        19         3    0.0440      6775   99.2819 KALASHNI_N
        20        19    0.2784      6794   99.5604 VOITEKHO_M
        21         1    0.0147      6795   99.5750 MANSUROV_V
        22         2    0.0293      6797   99.6043 YANOVSKI_R
        23         2    0.0293      6799   99.6336 VLADIMIR_S
        24         1    0.0147      6800   99.6483 KAZIMIRC_V
        25         4    0.0586      6804   99.7069 LEBEDEV_S
        26         1    0.0147      6805   99.7216 VOZMITEL_A
        27         2    0.0293      6807   99.7509 ROMANOVS_N
        29         2    0.0293      6809   99.7802 YADOV_V
        30         1    0.0147      6810   99.7948 ZDRAVOMY_A
        31         1    0.0147      6811   99.8095 NEMIROVS_V
        32         2    0.0293      6813   99.8388 SHALENKO_V
        33         1    0.0147      6814   99.8535 LAPIN_N
        34         1    0.0147      6815   99.8681 EGOROV_V
        37         1    0.0147      6816   99.8828 SHCHERBI_V
        38         1    0.0147      6817   99.8974 POKROVSK_N
        39         1    0.0147      6818   99.9121 DMITRIEV_A
        40         1    0.0147      6819   99.9267 ANDREEV_E
        42         1    0.0147      6820   99.9414 KUDRYAVT_V
        44         1    0.0147      6821   99.9560 STEPANOV_E
        62         1    0.0147      6822   99.9707 IVANOV_V
        63         1    0.0147      6823   99.9853 RUKAVISH_V
        68         1    0.0147      6824  100.0000 TOSHCHEN_Z
 ----------------------------------------------------------------
       Sum      6824  100.0000
```
30% of papers are single-authored. 24%, 16% and 11% have 1, 2, and 3 collaborators. Let's save this partition and visualize this distribution. Toshchenko has 68 co-authors. 

**Components** 
Weak components [2]: 1008 components
```
  Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      2021   29.6161      2021   29.6161 #YANITSKI_O
         1       985   14.4343      3006   44.0504 #PODVOISK_D
         2       111    1.6266      3117   45.6770 YAKOVENK_V
         3        30    0.4396      3147   46.1166 #DOBRYAKO_M
         4        28    0.4103      3175   46.5270 SOROKIN_P
         5        27    0.3957      3202   46.9226 MERENKOV_A
         6        27    0.3957      3229   47.3183 EL'MEEV_V
         7        23    0.3370      3252   47.6553 BELOV_V
         8        23    0.3370      3275   47.9924 INGLEHAR_R
         9        22    0.3224      3297   48.3148 ROMANOV_P
        10        19    0.2784      3316   48.5932 PONEDELK_A
        11        19    0.2784      3335   48.8716 VORONIN_G
        12        18    0.2638      3353   49.1354 SAMSSONO_V
        13        17    0.2491      3370   49.3845 SKOROBOG_V
        14        17    0.2491      3387   49.6336 VINOGRAD_A
        15        15    0.2198      3402   49.8535 PETROVIC_N
        16        15    0.2198      3417   50.0733 MELNIK_V
        17        15    0.2198      3432   50.2931 OSIPOV_A
```
Save and show the distribution -- file 

**Line cut **
at the level of 3: 
```
57. All Degree Partition of N28 (6824)
==============================================================================
Dimension: 6824
The lowest value:  0
The highest value: 7

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      6645   97.3769      6645   97.3769 #PODVOISK_D
         1       138    2.0223      6783   99.3992 #DOBRYAKO_M
         2        34    0.4982      6817   99.8974 LAPIN_N
         3         4    0.0586      6821   99.9560 POKROVSK_N
         4         1    0.0147      6822   99.9707 IVANOV_V
         5         1    0.0147      6823   99.9853 KOROTAYE_A
         7         1    0.0147      6824  100.0000 TOSHCHEN_Z
 ----------------------------------------------------------------
       Sum      6824  100.0000
```
= 179 nodes, the majority are pairs: 
```
60. Canonized [Decreasing frequencies] C59 (179)
==============================================================================
Dimension: 179
The lowest value:   1
The highest value: 71

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        14    7.8212        14    7.8212 LAPIN_N
         2         7    3.9106        21   11.7318 MEDVEDEV_I
         3         5    2.7933        26   14.5251 NARBUT_N
         4         4    2.2346        30   16.7598 SHKARATA_O
         5         3    1.6760        33   18.4358 KOZYREVA_P
         6         3    1.6760        36   20.1117 GOLENKOV_Z
         7         3    1.6760        39   21.7877 BESSOKIR_G
         8         3    1.6760        42   23.4637 YUDINA_T
         9         3    1.6760        45   25.1397 PAVLOV_S
        10         3    1.6760        48   26.8156 ZUBANOVA_L
        11         3    1.6760        51   28.4916 SHAFRANO_G
        12         3    1.6760        54   30.1676 ZBOROVSK_G
        13         3    1.6760        57   31.8436 GASPARIS_A
        14         3    1.6760        60   33.5196 VESELKOV_N
        15         3    1.6760        63   35.1955 REZAEV_A
        16         3    1.6760        66   36.8715 SOROKIN_P
        17         3    1.6760        69   38.5475 INGLEHAR_R
        18         3    1.6760        72   40.2235 DERIUGIN_P
        19         3    1.6760        75   41.8994 FILIN_N
        20         2    1.1173        77   43.0168 OSIPOV_A
        21         2    1.1173        79   44.1341 SEMENOV_V
        22         2    1.1173        81   45.2514 RYVKINA_R
        23         2    1.1173        83   46.3687 VOLOVSKA_N
        24         2    1.1173        85   47.4860 MENSHIKO_G
        25         2    1.1173        87   48.6034 ROMANOV_P
        26         2    1.1173        89   49.7207 CHUPROV_V
        27         2    1.1173        91   50.8380 IVANOVA_N
        28         2    1.1173        93   51.9553 BOGOMOLO_T
        29         2    1.1173        95   53.0726 VORONTSO_A
        30         2    1.1173        97   54.1899 SHAPKO_V
        31         2    1.1173        99   55.3073 NIKOVSKA_L
        32         2    1.1173       101   56.4246 BOGDANOV_S
        33         2    1.1173       103   57.5419 ZAITSEV_D
        34         2    1.1173       105   58.6592 MENSHIKO_M
        35         2    1.1173       107   59.7765 BUZGALIN_A
        36         2    1.1173       109   60.8939 RYAZANTS_I
        37         2    1.1173       111   62.0112 SHARKOV_F
        38         2    1.1173       113   63.1285 DEZHINA_I
        39         2    1.1173       115   64.2458 BEZRUKOV_O
        40         2    1.1173       117   65.3631 MANSUROV_V
        41         2    1.1173       119   66.4804 DZUTSEV_K
        42         2    1.1173       121   67.5978 SEDOVA_N
        43         2    1.1173       123   68.7151 REUTOVA_M
        44         2    1.1173       125   69.8324 SOKOLOVA_N
        45         2    1.1173       127   70.9497 GRITSENK_G
        46         2    1.1173       129   72.0670 TSVYK_V
        47         2    1.1173       131   73.1844 DAVYDENK_V
        48         2    1.1173       133   74.3017 SURKOVA_I
        49         2    1.1173       135   75.4190 BORONINA_L
        50         2    1.1173       137   76.5363 BALABANO_S
        51         2    1.1173       139   77.6536 MESSNER_S
        52         2    1.1173       141   78.7709 RYBAKOVS_O
        53         2    1.1173       143   79.8883 VINOGRAD_V
        54         2    1.1173       145   81.0056 DOLGOVA_E
        55         2    1.1173       147   82.1229 ANDREEV_E
        56         2    1.1173       149   83.2402 USHKIN_S
        57         2    1.1173       151   84.3575 PANKOVA_S
        58         2    1.1173       153   85.4749 EROFEEVA_E
        59         2    1.1173       155   86.5922 NAZAROVA_I
        60         2    1.1173       157   87.7095 POKIDA_A
        61         2    1.1173       159   88.8268 SCHULZ_V
        62         2    1.1173       161   89.9441 BYSTROV_V
        63         2    1.1173       163   91.0615 ANIKINA_M
        64         2    1.1173       165   92.1788 VERSHINI_I
        65         2    1.1173       167   93.2961 STOLBOV_V
        66         2    1.1173       169   94.4134 SHEVCHUK_A
        67         2    1.1173       171   95.5307 PATRAKOV_E
        68         2    1.1173       173   96.6480 IVLEVA_M
        69         2    1.1173       175   97.7654 TAVBULAT_Z
        70         2    1.1173       177   98.8827 POPPI_F
        71         2    1.1173       179  100.0000 #DOBRYAKO_M
 ----------------------------------------------------------------
       Sum       179  100.0000
```
Saved the groups of at least 3 authors having at least 3 works written together: `Co_cut_3pub_3au.net`. The brief picture is: 
<img width="913" alt="image" src="https://github.com/Daria-Maltseva/WoS/assets/40298662/c8f8065f-c209-4e3d-9e21-5e7ff246218c">

### Cn -- 2nd network of collaboration 
In this network, we can measure the level of collaborativenness for top-authors according to the number of works. 

[Pajek's macros for analysis of bibliographic networks](https://github.com/bavla/biblio/wiki/macros)

`WArns.net:`     
The network is normalized -- use macro norm2.mcr, the number of nodes in mode 1 (7880)
-- Transposed Network WArns as 1st netw 
-- Normalized Network N as 2nd netw (by norm2.mcr) 
-- Networks - Multiply Networks -> 
-- Remove loops, 
`Cn.net`

**Total contribution** (in sense of fractional approach): 
move the diagonal of Cn to a vector (get loops)
```
9. Loops from N33 (6824)
==============================================================================
Dimension: 6824
The lowest value:                         0.0476
The highest value:                       49.0833

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      2824                     49.0833   TROTSUK_I
         2        80                     36.9682   TOSHCHEN_Z
         3       983                     35.5000   KRAVCHEN_S
         4         4                     35.0000   #YANITSKI_O
         5         2                     31.5833   #RADAEV_V
         6        18                     26.2789   LAPIN_N
         7      1186                     25.2798   ROMANOVS_N
         8       299                     24.1667   ZBOROVSK_G
         9       680                     23.4762   GORSHKOV_M
        10      1409                     22.3333   BARSUKOV_S
--------------------------------------------------------
Sum (all values):                      7880.0000
```

**Self-sufficiency** = total contribution / indegree (author`s N of works). 
```
select the WA_clean 
-- Network/Create Vector/Centrality/Degree/Input
-- Network/2-Mode Network/Partition into 2 Modes
select the 2-Mode partition
-- Operations /Vector+Partition/Extract SubVector [2]
-- File/Vector/Change Label [author's total N of works]
select the Total contribution vector as First
select the author's total N of works vector as Second
-- Vectors/Divide (First/Second)
-- File/Vector/Change Label [self-sufficiency]

**collaborativeness** = 1 - self-sufficiency
select the Collaboration Cn network
-- Vector/Create Constant Vector [OK]     
   Constant [1.0000] vector (37790) - 1.0000   
select the self-sufficiency vector as Second
-- Vectors/Subtract (First-Second) (1 - self-suff. = collaborativeness]
-- File/Vector/Change Label [collaborativeness]

**Ordering**
Order by Total contribution:
-- select the Total contribution vector
-- Vector/Make Permutation - те, у кого больше, оказались с самыми высокими значениями permutation, поэтому: 
-- Permutation/Mirror Permutation - сделали их на первых местах 1-2-3... 
-- Operations/Network+Permutation/Reorder Network - по этому permutation изменили порядок сети 
-- File/Network/Change Label: Reordered Collaboration 2 [Cn]]
-- Operations/Vector+Permutation/Reorder Vector - изменили порядок вектора total contribution 
-- File/Vector/Change Label [Ordered self|total-contribution]
...
select the author's total N of works
Operations/Vector+Permutation/Reorder Vector - то же самое с вектором  author's total N of works 
File/Vector/Change Label [Ordered author's total N of works]
...
select the collaborativeness vector 
Operations/Vector+Permutation/Reorder Vector
File/Vector/Change Label [Ordered collaborativness]
...
the result is a table of 
- ordered self contribution 
- ordered total N of works 
- ordered collaborativeness
Save them as vectors 
Save the reordered network    
Insert into Excel 
```
[Collaborativenness file here](https://github.com/Daria-Maltseva/WoS/blob/main/Collaborativenness.xlsx). 

### Ct' collaboration network 
Strict collaboration (Newman). 

`WArns.net`
```
-- Play macro2.mcr (used for network Cn)
-- macro2p.mcr
-- Normalized netw N - Transpose - > Transposed norm netw N - as 1st network 
-- Normalized 2-mode netw N' - as 2nd network    
Multiply      
```
Remove loops    
Arcs -> Edges - Bidirectional only - SUM values
Получаем сеть `Ct'.net`
```
40. Ct' (6824)
==============================================================================
Number of vertices (n): 6824
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           1201
Number of lines with value#1              0           6409
----------------------------------------------------------
Total number of lines                     0           7610
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00032684
Density2 [no loops allowed] = 0.00032689
Average Degree = 2.23036342
```
Let's try to make some analysis! 

**Islands **
[5, 200] = 249 islands. 64% don't make up any clusters.    
```
68. Canonized [Decreasing frequencies] C67 (6824)
==============================================================================
Dimension: 6824
The lowest value:    0
The highest value: 249

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      4348   63.7163      4348   63.7163 #YANITSKI_O
         1       127    1.8611      4475   65.5774 #PODVOISK_D
         2       123    1.8025      4598   67.3798 BORONOEV_A
         3       111    1.6266      4709   69.0064 YAKOVENK_V
         4        41    0.6008      4750   69.6073 LAPIN_N
         5        32    0.4689      4782   70.0762 SOKOLOV_V
         6        30    0.4396      4812   70.5158 #DOBRYAKO_M
         7        28    0.4103      4840   70.9261 SOROKIN_P
         8        27    0.3957      4867   71.3218 MERENKOV_A
         9        27    0.3957      4894   71.7175 EL'MEEV_V
        10        25    0.3664      4919   72.0838 POKROVSK_N
        11        24    0.3517      4943   72.4355 MEDVEDEV_I
        12        23    0.3370      4966   72.7726 BELOV_V
        13        23    0.3370      4989   73.1096 INGLEHAR_R
        14        22    0.3224      5011   73.4320 ROMANOV_P
        15        19    0.2784      5030   73.7104 PONEDELK_A
        16        19    0.2784      5049   73.9889 ROMANENK_L
        17        19    0.2784      5068   74.2673 VORONIN_G
        18        18    0.2638      5086   74.5311 SHAPOVAL_V
        19        18    0.2638      5104   74.7948 SMIRNOV_V
        20        18    0.2638      5122   75.0586 SAMSSONO_V
```
Save to make a picture with distribution - `Ct'_islands.clu`.       
 
1 -- The largest island - 127 nodes: 
![image](https://github.com/Daria-Maltseva/WoS/assets/40298662/96a89849-4cb7-4a65-aed8-caad5508a4d0)       
2 -- 123 nodes      
![image](https://github.com/Daria-Maltseva/WoS/assets/40298662/0c5d346a-31c6-43bf-b4ce-ddfd6d0f3f8d)
3 -- 111 nodes: 
![image](https://github.com/Daria-Maltseva/WoS/assets/40298662/75c2fe30-20d3-49cf-87d9-37f11c1fe85b)      
Should be some Chechen scientists?    
4 -- 41 nodes: 
![image](https://github.com/Daria-Maltseva/WoS/assets/40298662/65d2d3b1-f421-42a4-9458-9cbec30e62ae)
5 and 6: 

**Weak components:** 
Main component consists of 985 nodes (14%).  
```
75. Canonized [Decreasing frequencies] C74 (6824)
==============================================================================
Dimension: 6824
The lowest value:     0
The highest value: 1008

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      2021   29.6161      2021   29.6161 #YANITSKI_O
         1       985   14.4343      3006   44.0504 #PODVOISK_D
         2       111    1.6266      3117   45.6770 YAKOVENK_V
         3        30    0.4396      3147   46.1166 #DOBRYAKO_M
         4        28    0.4103      3175   46.5270 SOROKIN_P
         5        27    0.3957      3202   46.9226 MERENKOV_A
         6        27    0.3957      3229   47.3183 EL'MEEV_V
         7        23    0.3370      3252   47.6553 BELOV_V
         8        23    0.3370      3275   47.9924 INGLEHAR_R
         9        22    0.3224      3297   48.3148 ROMANOV_P
        10        19    0.2784      3316   48.5932 PONEDELK_A
        11        19    0.2784      3335   48.8716 VORONIN_G
```
`Ct'_components.clu`

Analysis in Pajek is saved as the file `Анализ массива WoS за все годы_Социология.paj`