
# Experiment: Entity extraction from electronic medical records

## Experimental introduction

* __Data Set__：500 Chinese electronic medical records (including chief complaint and current medical history) were collected from the Internet, and they are all related to Nephrosis. [Download](lab/data/emrs.zip)
* __The targets__：extract the entities of "symptom" and "sign" from the medical records, and to distinguish between "yes"（have the symptom or sign）and "no"（not have the symptom or sign） on nPTAS.
* __Expreiment process__：the first model is trained when 70 emrs are annotated, and the training process is repeated once every 20 annotated emrs are added

* __An example of EMR is shown below__:

> 主  诉：左侧腰部痛10年，加重7日。<br/>
现病史：患者于起病时间：10年前无明显诱因起病缓急：突然出现症状左侧腰部痛，疼痛呈持续性胀痛，疼痛不向它处放射,伴随症状无尿频、尿急、尿痛、畏寒、发热、血尿、排尿困难，诊治情况发病后在当地医院诊治，诊断为左肾结石，经抗炎输液病情缓解。以后疼痛反复发作，每次经对症治疗好转。近7天来症状明显加重。在当地医院治疗经抗炎、解痉、镇痛等对症处理后无明显效果，为进一步诊断治疗，来我院就诊。门诊以左肾结石收住我科。患者自发病以来，精神状态较差，感畏寒，饮食一般，大便正常。


## Experimental Results

### A series of statistical indexes in the process of experiment

<table>
	<tr>
	    <th rowspan="2">No</th>
	    <th rowspan="2">Number of annotated emrs</th>
	    <th rowspan="2">Number of annotated entites</th>
		<th colspan="4" align="center">Number of annotated entities for each type</th>
		<th rowspan="2">Average annotation time(seconds)</th>
		<th colspan="4" align="center">IDCNN-CRF</th>
		<th colspan="4" align="center">BiLSTM-CRF</th>
	</tr >
	<tr>
		<th>symptom_yes</th>
	    <th>symptom_no</th>
	    <th>sign_yes</th> 
		<th>sign_no</th> 
		<th>train duration(m)</th>
	    <th>precision(%)</th>
	    <th>recall(%)</th> 
		<th>F1</th>
		<th>train duration(m)</th>
	    <th>precision(%)</th>
	    <th>recall(%)</th> 
		<th>F1</th>
	</tr >
	<tr><td>1</td><td>70</td><td>814</td><td>356</td><td>380</td><td>64</td><td>14</td><td>43</td><td>3.82</td><td>43.53</td><td>58.73</td><td>0.5</td><td>3.67</td><td>48.82</td><td>61.39</td><td>0.5439</td></tr>
	<tr><td>2</td><td>90</td><td>1077</td><td>475</td><td>498</td><td>89</td><td>15</td><td>42</td><td>3.83</td><td>55.96</td><td>62.89</td><td>0.5922</td><td>4</td><td>59.55</td><td>71.62</td><td>0.6503</td></tr>
	<tr><td>3</td><td>110</td><td>1323</td><td>577</td><td>610</td><td>117</td><td>19</td><td>43</td><td>5.91</td><td>40.86</td><td>57.14</td><td>0.4765</td><td>5.5</td><td>60.83</td><td>66.97</td><td>0.6376</td></tr>
	<tr><td>4</td><td>130</td><td>1550</td><td>671</td><td>726</td><td>133</td><td>20</td><td>39</td><td>5.11</td><td>53.11</td><td>61.04</td><td>0.568</td><td>5.28</td><td>59.56</td><td>72.57</td><td>0.6547</td></tr>
	<tr><td>5</td><td>150</td><td>1834</td><td>818</td><td>841</td><td>153</td><td>22</td><td>41</td><td>4.9</td><td>46.9</td><td>59.55</td><td>0.5248</td><td>5.6</td><td>59.89</td><td>76.26</td><td>0.6709</td></tr>
	<tr><td>6</td><td>170</td><td>2063</td><td>932</td><td>941</td><td>168</td><td>22</td><td>40</td><td>6.23</td><td>53.49</td><td>63.19</td><td>0.5793</td><td>6.9</td><td>56.3</td><td>65.3</td><td>0.6047</td></tr>
	<tr><td>7</td><td>190</td><td>2314</td><td>1069</td><td>1037</td><td>182</td><td>26</td><td>38</td><td>5.99</td><td>61.35</td><td>70</td><td>0.6539</td><td>6.4</td><td>61.13</td><td>74.02</td><td>0.6696</td></tr>
	<tr><td>8</td><td>210</td><td>2566</td><td>1175</td><td>1155</td><td>208</td><td>28</td><td>37</td><td>5.93</td><td>63.84</td><td>71.19</td><td>0.6732</td><td>6.03</td><td>66.4</td><td>74.77</td><td>0.7034</td></tr>
	<tr><td>9</td><td>230</td><td>2794</td><td>1272</td><td>1262</td><td>230</td><td>30</td><td>36</td><td>6.8</td><td>63.31</td><td>74.43</td><td>0.6842</td><td>6.11</td><td>62.7</td><td>76.17</td><td>0.6878</td></tr>
	<tr><td>10</td><td>250</td><td>3041</td><td>1391</td><td>1366</td><td>253</td><td>31</td><td>37</td><td>7.11</td><td>58.59</td><td>65.82</td><td>0.62</td><td>7.25</td><td>56.65</td><td>64.39</td><td>0.6027</td></tr>
	<tr><td>11</td><td>270</td><td>3300</td><td>1497</td><td>1488</td><td>282</td><td>33</td><td>35</td><td>6.82</td><td>64.42</td><td>72.43</td><td>0.6819</td><td>6.73</td><td>62.29</td><td>72.19</td><td>0.6687</td></tr>
	<tr><td>12</td><td>290</td><td>3529</td><td>1597</td><td>1600</td><td>294</td><td>38</td><td>33</td><td>6.4</td><td>69.65</td><td>74.49</td><td>0.7199</td><td>6.71</td><td>72.8</td><td>78.27</td><td>0.7544</td></tr>
	<tr><td>13</td><td>310</td><td>3776</td><td>1716</td><td>1704</td><td>315</td><td>41</td><td>36</td><td>6.63</td><td>62.72</td><td>73.75</td><td>0.6779</td><td>6.56</td><td>56.57</td><td>70.75</td><td>0.6287</td></tr>
	<tr><td>14</td><td>330</td><td>4018</td><td>1852</td><td>1790</td><td>333</td><td>43</td><td>33</td><td>7.11</td><td>63.16</td><td>75</td><td>0.6857</td><td>7.2</td><td>68.6</td><td>79.18</td><td>0.7351</td></tr>
	<tr><td>15</td><td>350</td><td>4239</td><td>1994</td><td>1898</td><td>353</td><td>44</td><td>34</td><td>7.18</td><td>69.18</td><td>73.46</td><td>0.7125</td><td>7.15</td><td>67.21</td><td>75.06</td><td>0.7092</td></tr>
	<tr><td>16</td><td>370</td><td>4487</td><td>2061</td><td>2006</td><td>375</td><td>45</td><td>31</td><td>9.21</td><td>62.92</td><td>68.8</td><td>0.6573</td><td>8.33</td><td>64.22</td><td>74.64</td><td>0.6904</td></tr>
	<tr><td>17</td><td>390</td><td>4713</td><td>2157</td><td>2122</td><td>388</td><td>46</td><td>35</td><td>7.8</td><td>67.04</td><td>73.96</td><td>0.7033</td><td>7.3</td><td>66.67</td><td>75.92</td><td>0.7099</td></tr>
	<tr><td>18</td><td>410</td><td>4953</td><td>2269</td><td>2228</td><td>410</td><td>46</td><td>32</td><td>7.18</td><td>73.61</td><td>80.16</td><td>0.7674</td><td>7.77</td><td>69.73</td><td>76.45</td><td>0.7293</td></tr>
	<tr><td>19</td><td>430</td><td>5188</td><td>2379</td><td>2360</td><td>432</td><td>51</td><td>29</td><td>8.38</td><td>71.89</td><td>80.06</td><td>0.7576</td><td>7.82</td><td>69.74</td><td>77.62</td><td>0.7347</td></tr>
	<tr><td>20</td><td>450</td><td>5417</td><td>2476</td><td>2438</td><td>449</td><td>54</td><td>31</td><td>7.8</td><td>72.11</td><td>79.89</td><td>0.758</td><td>7.73</td><td>70.07</td><td>77.73</td><td>0.737</td></tr>
	<tr><td>21</td><td>470</td><td>5677</td><td>2592</td><td>2559</td><td>468</td><td>58</td><td>27</td><td>7.67</td><td>72.04</td><td>77.76</td><td>0.7479</td><td>7.78</td><td>74.56</td><td>78.74</td><td>0.7659</td></tr>
	<tr><td>22</td><td>500</td><td>6005</td><td>2743</td><td>2722</td><td>481</td><td>59</td><td>28</td><td>9.55</td><td>72.88</td><td>80.7</td><td>0.7659</td><td>9.63</td><td>73.34</td><td>80.31</td><td>0.7667</td></tr>	
</table>

### A series of training tasks in the process of experiment on nPTAS
![tasks](lab/tasks.png)

## The detail processes of the experimental

### 1 Create a project

#### 1.1 Input project basic information
> In the "project management" module, click new project and fill in the basic information of the project, as shown in the following figure:

![create project](lab/project_create.png)



#### 1.2 Project initialization configuration
> Configure the project with data sets, participants, annotation objectives, annotation specifications, etc. 500 data sets need to be annotated in this project, including 2 annotation personnel, 2 reviewers , and 4 annotation tags:

![Configuration](lab/project_configed.png)



#### 1.3 Publish the project
> After the project configuration is completed, the annotation personnel can not view the project until it is published.


### 2 Corpus annotation

#### 2.1 Visual annotation

> The annotation personnel log in to the system, choose the project, collect the task and annotate it, as shown in the following figure:

![annotation](lab/project_annotation.png)

#### 2.2 Review the corpus

> The corpus reviewer log in the system, choose the project, collect the task and review it , as shown in the following figure:

![Review](lab/project_annotation_check.jpg)


#### 2.3 Query the corpus

> When the corpus is approved, we can query and check the details of the corpus ：

![Query](lab/project_annotation_terms.png)


### 3 Train the model

> In order to reflect the effectiveness of the system, the first model is trained when 70 emrs are annotated, and the training process is repeated once every 20 annotated emrs are added. In this experiment, two algorithms are used for model training, they are BiLSTM-CRF and IDCNN-CRF. Each time an iterative model is generated, the recorded experimental process data include: the number of annotated emrs, the number of annotated entities, the average annotation time of each data set (calculated based on the start time and completion time of the task), the time spent in model training, the accuracy of the model(precision), recall rate and the comprehensive index F1 value.。

__The detail processes of the experiment as follows!__

#### 3.1 【70】 emrs are annoatated 
>+ Number of annotated entities： 814
>  + sysmptom_yes：356
>  + symptom_no：380
>  + sign_yes：64
>  + sign_no： 14
>+ Average annotation time(Seconds)：43
>+ Corpus from 70 emrs：[Download](lab/terms_detail_70.xls)
* __Create the training task__

 ![task](lab/lab_70_start.jpg) 

* __Choose the algorithm__
 ![alg](lab/lab_50_alg.jpg) 

* __Train the model__
 ![train](lab/lab_70_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_70_report_bilstm.jpg) 
 ![idcnn](lab/lab_70_report_idcnn.jpg) 

 

#### 3.2 【90】 emrs are annoatated 
>+ Number of annotated entities： 1077
>  + sysmptom_yes：475
>  + symptom_no：498
>  + sign_yes：89
>  + sign_no： 15
>+ Average annotation time(Seconds)：42
>+ Corpus from 90 emrs：[Download](lab/terms_detail_90.xls)
* __Create the training task__

 ![task](lab/lab_90_start.jpg) 


* __Train the model__
 ![train](lab/lab_90_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_90_report_bilstm.jpg) 
 ![idcnn](lab/lab_90_report_idcnn.jpg) 



#### 3.3 【110】 emrs are annoatated 
>+ Number of annotated entities： 1323
>  + sysmptom_yes：577
>  + symptom_no：610
>  + sign_yes：117
>  + sign_no： 19
>+ Average annotation time(Seconds)：42
>+ Corpus from 110 emrs：[Download](lab/terms_detail_110.xls)
* __Create the training task__

 ![task](lab/lab_110_start.jpg) 


* __Train the model__
 ![train](lab/lab_110_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_110_report_bilstm.jpg) 
 ![idcnn](lab/lab_110_report_idcnn.jpg) 


#### 3.4 【130】 emrs are annoatated 
>+ Number of annotated entities： 1550
>  + sysmptom_yes：671
>  + symptom_no：726
>  + sign_yes：133
>  + sign_no： 20
>+ Average annotation time(Seconds)：39
>+ Corpus from 130 emrs：[Download](lab/terms_detail_130.xls)
* __Create the training task__

 ![task](lab/lab_130_start.jpg) 


* __Train the model__
 ![train](lab/lab_130_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_130_report_bilstm.jpg) 
 ![idcnn](lab/lab_130_report_idcnn.jpg) 


#### 3.5 【150】 emrs are annoatated 
>+ Number of annotated entities： 1834
>  + sysmptom_yes：818
>  + symptom_no：841
>  + sign_yes：153
>  + sign_no： 22
>+ Average annotation time(Seconds)：41
>+ Corpus from 150 emrs：[Download](lab/terms_detail_150.xls)

* __Train the model__
 ![train](lab/lab_150_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_150_report_bilstm.jpg) 
 ![idcnn](lab/lab_150_report_idcnn.jpg) 


#### 3.6 【170】 emrs are annoatated 
>+ Number of annotated entities： 2063
>  + sysmptom_yes：932
>  + symptom_no：941
>  + sign_yes：168
>  + sign_no： 22
>+ Average annotation time(Seconds)：40
>+ Corpus from 170 emrs：[Download](lab/terms_detail_170.xls)
* __Create the training task__

 ![task](lab/lab_170_start.jpg) 


* __Train the model__
 ![train](lab/lab_170_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_170_report_bilstm.jpg) 
 ![idcnn](lab/lab_170_report_idcnn.jpg) 


#### 3.7 【190】 emrs are annoatated 
>+ Number of annotated entities： 2314
>  + sysmptom_yes：1069
>  + symptom_no：1037
>  + sign_yes：182
>  + sign_no： 26
>+ Average annotation time(Seconds)：38
>+ Corpus from 190 emrs：[Download](lab/terms_detail_190.xls)
* __Create the training task__

 ![task](lab/lab_190_start.jpg) 


* __Train the model__
 ![train](lab/lab_190_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_190_report_bilstm.jpg) 
 ![idcnn](lab/lab_190_report_idcnn.jpg) 


#### 3.8 【210】 emrs are annoatated 
>+ Number of annotated entities： 2566
>  + sysmptom_yes：1175
>  + symptom_no：1155
>  + sign_yes：208
>  + sign_no： 28
>+ Average annotation time(Seconds)：37
>+ Corpus from 210 emrs：[Download](lab/terms_detail_210.xls)
* __Create the training task__

 ![task](lab/lab_210_start.jpg) 


* __Train the model__
 ![train](lab/lab_210_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_210_report_bilstm.jpg) 
 ![idcnn](lab/lab_210_report_idcnn.jpg) 


#### 3.9 【230】 emrs are annoatated 
>+ Number of annotated entities： 2794
>  + sysmptom_yes：1272
>  + symptom_no：1262
>  + sign_yes：230
>  + sign_no： 30
>+ Average annotation time(Seconds)：36
>+ Corpus from 230 emrs：[Download](lab/terms_detail_230.xls)
* __Create the training task__

 ![task](lab/lab_230_start.jpg) 


* __Train the model__
 ![train](lab/lab_230_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_230_report_bilstm.jpg) 
 ![idcnn](lab/lab_230_report_idcnn.jpg) 


#### 3.10 【250】 emrs are annoatated 
>+ Number of annotated entities： 3041
>  + sysmptom_yes：1391
>  + symptom_no：1366
>  + sign_yes：253
>  + sign_no： 31
>+ Average annotation time(Seconds)：37
>+ Corpus from 250 emrs：[Download](lab/terms_detail_250.xls)
* __Create the training task__

 ![task](lab/lab_250_start.jpg) 


* __Train the model__
 ![train](lab/lab_250_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_250_report_bilstm.jpg) 
 ![idcnn](lab/lab_250_report_idcnn.jpg) 


#### 3.11 【270】 emrs are annoatated 
>+ Number of annotated entities： 3300
>  + sysmptom_yes：1497
>  + symptom_no：1488
>  + sign_yes：282
>  + sign_no： 33
>+ Average annotation time(Seconds)：35
>+ Corpus from 270 emrs：[Download](lab/terms_detail_270.xls)
* __Create the training task__

 ![task](lab/lab_270_start.jpg) 


* __Train the model__
 ![train](lab/lab_270_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_270_report_bilstm.jpg) 
 ![idcnn](lab/lab_270_report_idcnn.jpg) 


#### 3.12 【290】 emrs are annoatated 
>+ Number of annotated entities： 3529
>  + sysmptom_yes：1597
>  + symptom_no：1600
>  + sign_yes：294
>  + sign_no： 38
>+ Average annotation time(Seconds)：33
>+ Corpus from 290 emrs：[Download](lab/terms_detail_290.xls)
* __Create the training task__

 ![task](lab/lab_290_start.jpg) 


* __Train the model__
 ![train](lab/lab_290_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_290_report_bilstm.jpg) 
 ![idcnn](lab/lab_290_report_idcnn.jpg) 


#### 3.13 【310】 emrs are annoatated 
>+ Number of annotated entities： 3776
>  + sysmptom_yes：1716
>  + symptom_no：1704
>  + sign_yes：315
>  + sign_no： 41
>+ Average annotation time(Seconds)：36
>+ Corpus from 310 emrs：[Download](lab/terms_detail_310.xls)
* __Create the training task__

 ![task](lab/lab_310_start.jpg) 


* __Train the model__
 ![train](lab/lab_310_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_310_report_bilstm.jpg) 
 ![idcnn](lab/lab_310_report_idcnn.jpg) 


#### 3.14 【330】 emrs are annoatated 
>+ Number of annotated entities： 4018
>  + sysmptom_yes：1852
>  + symptom_no：1790
>  + sign_yes：333
>  + sign_no： 43
>+ Average annotation time(Seconds)：33
>+ Corpus from 330 emrs：[Download](lab/terms_detail_330.xls)
* __Create the training task__

 ![task](lab/lab_330_start.jpg) 


* __Train the model__
 ![train](lab/lab_330_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_330_report_bilstm.jpg) 
 ![idcnn](lab/lab_330_report_idcnn.jpg) 


#### 3.15 【350】 emrs are annoatated 
>+ Number of annotated entities： 4239
>  + sysmptom_yes：1994
>  + symptom_no：1898
>  + sign_yes：353
>  + sign_no：44
>+ Average annotation time(Seconds)：34
>+ Corpus from 350 emrs：[Download](lab/terms_detail_350.xls)
* __Create the training task__

 ![task](lab/lab_350_start.jpg) 


* __Train the model__
 ![train](lab/lab_350_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_350_report_bilstm.jpg) 
 ![idcnn](lab/lab_350_report_idcnn.jpg) 


#### 3.16 【370】 emrs are annoatated 
>+ Number of annotated entities： 4487
>  + sysmptom_yes：2061
>  + symptom_no：2006
>  + sign_yes：375
>  + sign_no：45
>+ Average annotation time(Seconds)：31
>+ Corpus from 370 emrs：[Download](lab/terms_detail_370.xls)
* __Create the training task__

 ![task](lab/lab_370_start.jpg) 


* __Train the model__
 ![train](lab/lab_370_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_370_report_bilstm.jpg) 
 ![idcnn](lab/lab_370_report_idcnn.jpg) 


#### 3.17 【390】 emrs are annoatated 
>+ Number of annotated entities： 4713
>  + sysmptom_yes：2157
>  + symptom_no：2122
>  + sign_yes：388
>  + sign_no：46
>+ Average annotation time(Seconds)：32
>+ Corpus from 390 emrs：[Download](lab/terms_detail_390.xls)
* __Create the training task__

 ![task](lab/lab_390_start.jpg) 


* __Train the model__
 ![train](lab/lab_390_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_390_report_bilstm.jpg) 
 ![idcnn](lab/lab_390_report_idcnn.jpg) 



#### 3.18 【410】 emrs are annoatated 
>+ Number of annotated entities： 4953
>  + sysmptom_yes：2269
>  + symptom_no：2228
>  + sign_yes：410
>  + sign_no：46
>+ Average annotation time(Seconds)：32
>+ Corpus from 410 emrs：[Download](lab/terms_detail_410.xls)
* __Create the training task__

 ![task](lab/lab_410_start.jpg) 


* __Train the model__
 ![train](lab/lab_410_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_410_report_bilstm.jpg) 
 ![idcnn](lab/lab_410_report_idcnn.jpg) 



#### 3.19 【430】 emrs are annoatated 
>+ Number of annotated entities： 5188
>  + sysmptom_yes：2379
>  + symptom_no：2360
>  + sign_yes：432
>  + sign_no：51
>+ Average annotation time(Seconds)：29
>+ Corpus from 430 emrs：[Download](lab/terms_detail_430.xls)
* __Create the training task__

 ![task](lab/lab_430_start.jpg) 


* __Train the model__
 ![train](lab/lab_430_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_430_report_bilstm.jpg) 
 ![idcnn](lab/lab_430_report_idcnn.jpg) 


#### 3.20 【450】 emrs are annoatated 
>+ Number of annotated entities： 5417
>  + sysmptom_yes：2476
>  + symptom_no：2438
>  + sign_yes：449
>  + sign_no：54
>+ Average annotation time(Seconds)：31
>+ Corpus from 450 emrs：[Download](lab/terms_detail_450.xls)
* __Create the training task__

 ![task](lab/lab_450_start.jpg) 


* __Train the model__
 ![train](lab/lab_450_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_450_report_bilstm.jpg) 
 ![idcnn](lab/lab_450_report_idcnn.jpg) 

#### 3.21 【470】 emrs are annoatated 
>+ Number of annotated entities： 5677
>  + sysmptom_yes：2592
>  + symptom_no：2559
>  + sign_yes：468
>  + sign_no：58
>+ Average annotation time(Seconds)：27
>+ Corpus from 470 emrs：[Download](lab/terms_detail_470.xls)
* __Create the training task__

 ![task](lab/lab_470_start.jpg) 


* __Train the model__
 ![train](lab/lab_470_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_470_report_bilstm.jpg) 
 ![idcnn](lab/lab_470_report_idcnn.jpg) 


#### 3.22 【500】 emrs are annoatated 
>+ Number of annotated entities： 6005
>  + sysmptom_yes：2743
>  + symptom_no：2722
>  + sign_yes：481
>  + sign_no：59
>+ Average annotation time(Seconds)：28
>+ Corpus from 500 emrs：[Download](lab/terms_detail_500.xls)
* __Create the training task__

 ![task](lab/lab_500_start.jpg) 


* __Train the model__
 ![train](lab/lab_500_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__

 ![bilstm](lab/lab_500_report_bilstm.jpg) 
 ![idcnn](lab/lab_500_report_idcnn.jpg) 

### Overall of the experimental results
 ![results](lab/results.jpg) 

