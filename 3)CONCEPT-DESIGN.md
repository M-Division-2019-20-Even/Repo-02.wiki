# 2.Conceptual Design and Product Architecture
### 2.1 Establishing Functions
|SlNo|Functions|
|-|-|
|1|Tool with one arm and four fingers|
|2|Base|
|3|Arm should come back to original position|
|4|Arm to move across the piano|
|5|Arm should press the keys properly|
|6|Particular key should be pressed|
|7|Tune should be played twice|
### 2.2 Function Tree
### MUSICAL BOT
|HANDLE TOOLS|HANDLE KEYS|MOVEMENT|
|-|-|-|
|One arm,one finger|Arm should press the key properly|Arm should move left and right|
|Base|Arm should press particular key|Finger should move left and right|
|Arm should come back to original position|-|Finger should move u and down|
|Arm should move across the piano|-|-|
### 2.3 Function Clustering
### MUSICAL BOT
|DRIVING UNIT|MOVING UNIT|PLAYING UNIT|BASE|
|-|-|-|-|
|Arm should move left and right|One arm|One finger|Base|
|Finger should move left and right|Arm move across the piano|Arm should come back to its original position|-|
|-|Finger should move left and right|Arm should press particular key|-|
|-|-|Arm should press the key properly|-|
|-|-|Finger should move up and down|-|
### sub-system identified
1. DRIVING UNIT
2. MOVING UNIT
3. PLAYING UNIT
4. BASE
### MORPHOLOGICAL CHART
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/Screenshot%20(2).png)
### CONCEPT1
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/IMG_20200204_122949.jpg)
### CONCEPT2
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/IMG_20200204_123005.jpg)
### CONCEPT3
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/IMG_20200204_123012.jpg)
### CONCEPT4
![](https://github.com/M-Division-2019-20-Even/Repo-02/blob/master/IMG_20200204_132420263.jpg)