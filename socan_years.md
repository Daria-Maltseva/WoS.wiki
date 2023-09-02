We created [files for data analysis](https://github.com/Daria-Maltseva/WoS/wiki/socR):

# General trends 
## Works and authors 
`WArys.net` 
```
Info on 2-Mode Network 26. WArys+ (6797)
==============================================================================
2-Mode Network.
Number of vertices (n): 6797
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  5674              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=3559, Cols=3238
Density [2-Mode] = 0.00049236
Average Degree = 1.66956010
```
### WA Indegree
**Vector **
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      3560                     45.0000   #TROTSUK_I
         2      3960                     29.0000   PUZANOVA_Z
         3      3744                     28.0000   KRAVCHEN_S
         4      3583                     20.0000   TOSHCHEN_Z
         5      3818                     18.0000   NARBUT_N
         6      3630                     18.0000   ZBOROVSK_G
         7      3566                     18.0000   SOROKIN_P
         8      4163                     18.0000   SOKOLOV_M
         9      3687                     17.0000   GORSHKOV_M
        10      3562                     17.0000   #YANITSKI_O
        11      3781                     16.0000   ROMANOVS_N
        12      4825                     15.0000   TESLYA_A
        13      3854                     14.0000   KOZYREVA_P
        14      3806                     14.0000   SMIRNOV_A
        15      3631                     14.0000   OBRAZTSO_I
        16      3824                     13.0000   TIKHONOV_N
        17      3641                     13.0000   GASPARIS_A
        18      3580                     13.0000   RYBAKOVS_L
        19      3565                     13.0000   LAPIN_N
        20      4970                     13.0000   LARINA_T
--------------------------------------------------------
Sum (all values):                      5674.0000
```

**Partition**
For distribution:     
Indegree partition      
2-mode partition 
Partitions - Extract 1st (Indegree partition) from 2nd (2-mode partition) 
Info
```
79. Extracting from C77 vertices determined by C78 [2] (3238)
==============================================================================
Dimension: 3238
The lowest value:   1
The highest value: 45

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      2274   70.2285      2274   70.2285        11
         2       490   15.1328      2764   85.3613         4
         3       207    6.3928      2971   91.7542         5
         4        78    2.4089      3049   94.1631        27
         5        64    1.9765      3113   96.1396        16
         6        34    1.0500      3147   97.1896        14
         7        26    0.8030      3173   97.9926        22
         8        19    0.5868      3192   98.5794        30
         9         9    0.2779      3201   98.8573       115
        10         9    0.2779      3210   99.1353         2
        11         4    0.1235      3214   99.2588        67
        12         4    0.1235      3218   99.3823        94
        13         5    0.1544      3223   99.5368         6
        14         3    0.0926      3226   99.6294        72
        15         1    0.0309      3227   99.6603      1266
        16         1    0.0309      3228   99.6912       222
        17         2    0.0618      3230   99.7529         3
        18         4    0.1235      3234   99.8765         7
        20         1    0.0309      3235   99.9074        24
        28         1    0.0309      3236   99.9382       185
        29         1    0.0309      3237   99.9691       401
        45         1    0.0309      3238  100.0000         1
 ----------------------------------------------------------------
       Sum      3238  100.0000
```
Save as `WArys_indegree.clu`. We should visualize it and try to fit into the [Lotka's law](https://github.com/bavla/SocNet/wiki/WA#war-and-lotkas-law).

### WA Outdegree 
**Vector**
```
5. Output Degree of N26 (6797)
==============================================================================
Dimension: 6797
The lowest value:                         0.0000
The highest value:                       15.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      3541                     15.0000   STUPAR-R_S(2021)84:79
         2      3061                     14.0000   CHERNYSH_M(2020):50
         3      3236                     12.0000   GOFMAN_A(2021):3
         4      2990                      9.0000   TICHINDE_O(2020)19:130
         5      2813                      8.0000   SHINDE_P(2019)7:541
         6       663                      8.0000   HANKE_K(2013)37:287
         7       978                      7.0000   GRIGORIE_P(2014)40:107
         8       967                      7.0000   WU_M(2014)27:231
         9      3229                      7.0000   BRESCIAN_S(2021)88:103170
        10      3228                      7.0000   KAMENSHC_A(2021)43:353
        11      1487                      7.0000   LEVASHOV_V(2016):13
        12      2356                      7.0000   DELHEY_J(2018)17:426
        13      1835                      6.0000   VODOLAZO_G(2017):22
        14       446                      6.0000   POPOV_V(2012)36:302
        15      1547                      6.0000   PAPE_U(2016)36:547
        16      2806                      6.0000   TESTA_S(2019)71:60
        17       617                      6.0000   ROBERTS_B(2012):60
```
**Partition** 
```
81. Extracting from C80 vertices determined by C78 [1] (3559)
==============================================================================
Dimension: 3559
The lowest value:   1
The highest value: 15

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      2217   62.2928      2217   62.2928         1
         2       844   23.7145      3061   86.0073         4
         3       327    9.1880      3388   95.1953        17
         4       120    3.3717      3508   98.5670       119
         5        34    0.9553      3542   99.5223       974
         6         5    0.1405      3547   99.6628       446
         7         6    0.1686      3553   99.8314       967
         8         2    0.0562      3555   99.8876       663
         9         1    0.0281      3556   99.9157      2990
        12         1    0.0281      3557   99.9438      3236
        14         1    0.0281      3558   99.9719      3061
        15         1    0.0281      3559  100.0000      3541
 ----------------------------------------------------------------
       Sum      3559  100.0000
```
65% of works have 1 author, and 1 - 15 authors. In biblioshiny, we have 2213 of works with 1 author. 

## Works and keywords 
Info 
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
**Indegree**
Vector -- Most used keywords: 
```
6. Input Degree of N17 (10309)
==============================================================================
Dimension: 10309
The lowest value:                         0.0000
The highest value:                     1119.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      3565                   1119.0000   social
         2      3571                    649.0000   russian
         3      3597                    547.0000   sociology
         4      3561                    547.0000   russia
         5      3629                    353.0000   society
         6      3618                    322.0000   sociological
         7      3806                    279.0000   analysis
         8      3582                    261.0000   theory
         9      3734                    253.0000   study
        10      3632                    233.0000   education
        11      3615                    232.0000   state
        12      3574                    231.0000   political
        13      3972                    230.0000   research
        14      3722                    223.0000   development
        15      3667                    223.0000   science
        16      3902                    212.0000   life
        17      3573                    202.0000   cultural
        18      3605                    193.0000   value
        19      4316                    185.0000   practice
        20      3812                    182.0000   public
        21      3600                    180.0000   culture
        22      3718                    178.0000   youth
        23      3688                    178.0000   economic
        24      3985                    177.0000   history
        25      3822                    166.0000   labor
        26      3566                    162.0000   new
        27      3724                    160.0000   factor
        28      4522                    155.0000   identity
        29      3685                    153.0000   problem
        30      3858                    152.0000   student
--------------------------------------------------------
Sum (all values):                     47308.0000
```
Partition: frequency of keyword usage in works   
```
94. Input Degree Partition of N17 (10309)
==============================================================================
Dimension: 10309
The lowest value:     0
The highest value: 1119

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3559   34.5232      3559   34.5232 YANITSKY_O(2011):3
         1      3409   33.0682      6968   67.5914 markov
         2       966    9.3705      7934   76.9619 kind
         3       504    4.8889      8438   81.8508 probability
         4       321    3.1138      8759   84.9646 light
         5       193    1.8722      8952   86.8367 circulation
         6       156    1.5132      9108   88.3500 come
...
       261         1    0.0097     10302   99.9321 theory
       279         1    0.0097     10303   99.9418 analysis
       322         1    0.0097     10304   99.9515 sociological
       353         1    0.0097     10305   99.9612 society
       547         2    0.0194     10307   99.9806 russia
       649         1    0.0097     10308   99.9903 russian
      1119         1    0.0097     10309  100.0000 social
 ----------------------------------------------------------------
       Sum     10309  100.0000
````
saved as `WKry_indegree.clu`

Partition for only 2nd mode (keywords): 
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      3409   50.5037      3409   50.5037        25
         2       966   14.3111      4375   64.8148        77
         3       504    7.4667      4879   72.2815        19
         4       321    4.7556      5200   77.0370        49
         5       193    2.8593      5393   79.8963        11
         6       156    2.3111      5549   82.2074        62
         7       142    2.1037      5691   84.3111        21
         8       102    1.5111      5793   85.8222        28
         9        86    1.2741      5879   87.0963       102
        10        79    1.1704      5958   88.2667         9
```

Visualization: 
```
d <- read.csv("eLib_WK_indegree.clu",header=FALSE,skip=1)$V1
t <- table(d)
t
x <- as.numeric(names(t))

plot(x,t,log="xy",pch=16,col='red', cex=0.9,xlab='Частота использования',ylab='Кол-во ключевых слов', main="WK indegree - Log", axes = FALSE)

axis(1)
yt <- c(0, 500, 1000, 3000); yl <- c("0","500", "1000", "3000")
axis(side=1, at=yt, labels=yl)

yl2 <- c("0", "1", "2", "3", "4", "5", "10", "50", "100", "300","500", "3500","70000")
axis(2, at = yl2)

d1 <- read.csv("WKry_indegree.clu",header=FALSE,skip=1)$V1
t1 <- table(d1)
t1
x1 <- as.numeric(names(t1))
points(x1,t1,log="xy", cex=0.9,pch=16, col='blue')

legend("topright", 
       legend = c("eLibrary", "WoS"), 
       col = c('red', 'blue'), 
       pch = c(16,16), 
       bty = "n", 
       pt.cex = 2, 
       cex = 0.9, 
       text.col = "black", 
       horiz = F , 
       #inset = c(0.1, 0.1)
)
```
![image](https://github.com/Daria-Maltseva/WoS/assets/40298662/8ecbcf27-d4e2-4f71-99bd-947c7f785836)


**Outdegree**
Partition -- how many keywords in works: 
```
89. Extracting from C87 vertices determined by C85 [1] (3559)
==============================================================================
Dimension: 3559
The lowest value:   1
The highest value: 40
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    0.0281         1    0.0281 RADAEV_V(2013)14:145 (checked in data - untitled) 
         2        17    0.4777        18    0.5058 ZAMYATIN_D(2010)9:93
         3        45    1.2644        63    1.7702 YANITSKY_O(2011)59:741
         4       122    3.4279       185    5.1981 FILIPPOV_A(2010)9:66
         5       149    4.1866       334    9.3847 YANITSKY_O(2011):3
         6       172    4.8328       506   14.2175 ROSHCHIN_Y(2010)11:21
         7       141    3.9618       647   18.1793 GREVTSOV_V(2010):48
         8       160    4.4956       807   22.6749 VORONINA_N(2011)12:72
         9       137    3.8494       944   26.5243 AKULICH_M(2010):34
        10       163    4.5799      1107   31.1042 BOLDYREV_I(2011)12:115
        11       232    6.5187      1339   37.6229 PRAVDINA_M(2010)11:91
        12       265    7.4459      1604   45.0688 ZHURAVSK_T(2011)12:54
        13       257    7.2211      1861   52.2900 ZUBOVA_Y(2010):22
        14       268    7.5302      2129   59.8202 GIMPELSO_V(2010)11:24
        15       260    7.3054      2389   67.1256 DIDKOVSK_Y(2010):57
        16       213    5.9848      2602   73.1104 PLOTNIKO_V(2010):41
        17       199    5.5915      2801   78.7019 ERMISHIN_A(2010)11:105
        18       166    4.6642      2967   83.3661 OREKHOV_A(2011):5
        19       114    3.2031      3081   86.5693 DZMITRYI_A(2013)14:144
        20       116    3.2593      3197   89.8286 DEMCHENK_O(2011)92:1118
        21        91    2.5569      3288   92.3855 DELHEY_J(2011)76:786
        22        64    1.7983      3352   94.1838 KAZUN_A(2013)14:104
        23        54    1.5173      3406   95.7010 PONOMARE_I(2011)26:878
        24        31    0.8710      3437   96.5721 MARKIN_M(2011)12:139
        25        27    0.7586      3464   97.3307 MULLER_T(2014)53:739
        26        24    0.6743      3488   98.0051 ANTOCI_A(2015)39:229
        27        23    0.6462      3511   98.6513 TEMKINA_A(2014)62:253
        28         6    0.1686      3517   98.8199 SHEVCHUK_A(2018)38:736
        29         7    0.1967      3524   99.0166 NARBUT_N(2013):16
        30         8    0.2248      3532   99.2414 MAZUROV_N(2013):162
        31         9    0.2529      3541   99.4942 HANKE_K(2013)37:287
        32         3    0.0843      3544   99.5785 DATLER_G(2013)42:906
        33         1    0.0281      3545   99.6066 CHATSVER_I(2018)19:12
        34         4    0.1124      3549   99.7190 FIRAT_R(2015)53:148
        35         1    0.0281      3550   99.7471 YASTREBO_G(2018)91:224
        36         3    0.0843      3553   99.8314 BUMAGIN_R(2018)19:86
        37         2    0.0562      3555   99.8876 ZHAVORON_A(2017):103
        38         2    0.0562      3557   99.9438 SEMENOVA_G(2021)41:37
        40         2    0.0562      3559  100.0000 ALEXANDE_A(2016)129:909
 ----------------------------------------------------------------
       Sum      3559  100.0000
```

## Works and journals

# Network analysis
## WA network Indegree
```
   1    2    3    4    5    6    7    8    9   10   11   12   13   14   15   16   17   18   20 
2274  490  207   78   64   34   26   19    9    9    4    4    5    3    1    1    2    4    1 
  28   29   45 
   1    1    1 
```

## Collaboration 
Network Co - loops removed, arcs to edges: 
```
==============================================================================
44. Co netw_simpl (3238)
==============================================================================
Number of vertices (n): 3238
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           2760
Number of lines with value#1              0            267
----------------------------------------------------------
Total number of lines                     0           3027
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00057742
Density2 [no loops allowed] = 0.00057759
Average Degree = 1.86967264
```

Indegree partition: 
```
93. Input Degree Partition of N44 (3238)
==============================================================================
Dimension: 3238
The lowest value:   0
The highest value: 25

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       903   27.8876       903   27.8876 #YANITSKI_O
         1       874   26.9920      1777   54.8796 ILYINSKY_I
         2       600   18.5300      2377   73.4095 DAVYDOV_S
         3       402   12.4151      2779   85.8246 #PODVOISK_D
         4       199    6.1458      2978   91.9704 OSIPOV_V
         5        76    2.3471      3054   94.3175 POPOV_V
         6        73    2.2545      3127   96.5720 INGLEHAR_R
         7        38    1.1736      3165   97.7455 SOROKIN_P
         8        17    0.5250      3182   98.2705 EFENDIEV_A
         9         9    0.2779      3191   98.5485 GOLENKOV_Z
        10         4    0.1235      3195   98.6720 FILONENK_V
        11         4    0.1235      3199   98.7956 NARBUT_N
        12         3    0.0926      3202   98.8882 TITARENK_L
        13         5    0.1544      3207   99.0426 CHERNYSH_M
        14        19    0.5868      3226   99.6294 DROBIZHE_L
        15         1    0.0309      3227   99.6603 SIMONOVA_O
        16         2    0.0618      3229   99.7221 VANDEVIJ_F
        17         1    0.0309      3230   99.7529 #TROTSUK_I
        18         1    0.0309      3231   99.7838 GASPARIS_A
        19         2    0.0618      3233   99.8456 PUZANOVA_Z
        20         3    0.0926      3236   99.9382 TOSHCHEN_Z
        21         1    0.0309      3237   99.9691 SHCHERBI_V
        25         1    0.0309      3238  100.0000 POKROVSK_N
 ----------------------------------------------------------------
       Sum      3238  100.0000
```
Degree partition is saved as `Co_degree.clu` to make distribution. 


Indegree vector, top-10: 
```
8. Input Degree of N44 (3238)
==============================================================================
Dimension: 3238
The lowest value:                         0.0000
The highest value:                       25.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        22                     25.0000   POKROVSK_N
         2       102                     21.0000   SHCHERBI_V
         3       222                     20.0000   ROMANOVS_N
         4        24                     20.0000   TOSHCHEN_Z
         5       313                     20.0000   GOFMAN_A
         6       401                     19.0000   PUZANOVA_Z
         7       607                     19.0000   KOROTAYE_A
         8        82                     18.0000   GASPARIS_A
         9         1                     17.0000   #TROTSUK_I
        10       640                     16.0000   TIKHONOV_A
--------------------------------------------------------
Sum (all values):                      6054.0000
```
