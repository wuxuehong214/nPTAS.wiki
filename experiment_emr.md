
## Experiment: Entity extraction from electronic medical records

### Experimental preparation

* __Data Scope__：Nephrosis related electronic medical record, including chief complaint and current history
* __Dataset Size__：500 chinese electronic medical records
* __The targets__：extract the entity of "symptom" and "sign" from the medical records, and to distinguish between "yes"（have the symptom or sign）and "no"（not have the symptom or sign）
* __Expreiment process__：the first model is trained when 70 emrs are annotated, and the training process is repeated once every 20 annotated emrs are added
* __Experiment dataset download__: [Download](lab/data/emrs.zip)

> An example of EMR is shown below:

> 主  诉：左侧腰部痛10年，加重7日。<br/>
现病史：患者于起病时间：10年前无明显诱因起病缓急：突然出现症状左侧腰部痛，疼痛呈持续性胀痛，疼痛不向它处放射,伴随症状无尿频、尿急、尿痛、畏寒、发热、血尿、排尿困难，诊治情况发病后在当地医院诊治，诊断为左肾结石，经抗炎输液病情缓解。以后疼痛反复发作，每次经对症治疗好转。近7天来症状明显加重。在当地医院治疗经抗炎、解痉、镇痛等对症处理后无明显效果，为进一步诊断治疗，来我院就诊。门诊以左肾结石收住我科。患者自发病以来，精神状态较差，感畏寒，饮食一般，大便正常。


### 1 Create a project

#### 1.1 Input project basic information
> In the "project management" module, click new project and fill in the basic information of the project, as shown in the following figure:

![create project](images/lab/../../lab/project_create.jpg)



#### 1.2 Project initialization configuration
> Configure the project with data sets, participants, annotation objectives, annotation specifications, etc. 500 data sets need to be annotated in this project, including 2 annotation personnel, 2 reviewers , and 4 annotation tags:

![Configuration](images/lab/../../lab/project_configed.jpg)



#### 1.3 Publish the project
> After the project configuration is completed, the annotation personnel can not view the project until it is published.


### 2 Corpus annotation

#### 2.1 Annotate the corpus

> The annotation personnel log in to the system, choose the project, collect the task and annotate it, as shown in the following figure:

![annotation](images/lab/../../lab/project_annotation.jpg)

#### 2.2 Review the corpus

> The corpus reviewer log in the system, choose the project, collect the task and review it , as shown in the following figure:

![Review](images/lab/../../lab/project_annotation_check.jpg)


#### 2.3 Query the corpus

> When the corpus is approved, we can query and check the details of the corpus ：

![Query](images/lab/../../lab/project_annotation_terms.jpg)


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
<br/><img src="lab/lab_70_start.jpg" width = "400" height = "350" alt="" align=center />

* __Choose the algorithm__
<br/><img src="lab/lab_50_alg.jpg" width = "380" height = "250" alt="" align=center />

* __Train the model__
 ![train](lab/lab_70_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_70_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_70_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />
 

#### 3.2 【90】 emrs are annoatated 
>+ Number of annotated entities： 1077
>  + sysmptom_yes：475
>  + symptom_no：498
>  + sign_yes：89
>  + sign_no： 15
>+ Average annotation time(Seconds)：42
>+ Corpus from 70 emrs：[Download](lab/terms_detail_90.xls)
* __Create the training task__
<br/><img src="lab/lab_90_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_90_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_90_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_90_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.3 【110】 emrs are annoatated 
>+ Number of annotated entities： 1323
>  + sysmptom_yes：577
>  + symptom_no：610
>  + sign_yes：117
>  + sign_no： 19
>+ Average annotation time(Seconds)：42
>+ Corpus from 70 emrs：[Download](lab/terms_detail_110.xls)
* __Create the training task__
<br/><img src="lab/lab_110_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_110_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_110_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_110_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.4 【130】 emrs are annoatated 
>+ Number of annotated entities： 1550
>  + sysmptom_yes：671
>  + symptom_no：726
>  + sign_yes：133
>  + sign_no： 20
>+ Average annotation time(Seconds)：39
>+ Corpus from 70 emrs：[Download](lab/terms_detail_130.xls)
* __Create the training task__
<br/><img src="lab/lab_130_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_130_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_130_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_130_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.5 【150】 emrs are annoatated 
>+ Number of annotated entities： 1834
>  + sysmptom_yes：818
>  + symptom_no：841
>  + sign_yes：153
>  + sign_no： 22
>+ Average annotation time(Seconds)：41
>+ Corpus from 70 emrs：[Download](lab/terms_detail_150.xls)
* __Create the training task__
<br/><img src="lab/lab_150_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_150_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_150_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_150_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.6 【170】 emrs are annoatated 
>+ Number of annotated entities： 2063
>  + sysmptom_yes：932
>  + symptom_no：941
>  + sign_yes：168
>  + sign_no： 22
>+ Average annotation time(Seconds)：40
>+ Corpus from 70 emrs：[Download](lab/terms_detail_170.xls)
* __Create the training task__
<br/><img src="lab/lab_170_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_170_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_170_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_170_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.7 【190】 emrs are annoatated 
>+ Number of annotated entities： 2314
>  + sysmptom_yes：1069
>  + symptom_no：1037
>  + sign_yes：182
>  + sign_no： 26
>+ Average annotation time(Seconds)：38
>+ Corpus from 70 emrs：[Download](lab/terms_detail_190.xls)
* __Create the training task__
<br/><img src="lab/lab_190_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_190_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_190_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_190_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.8 【210】 emrs are annoatated 
>+ Number of annotated entities： 2566
>  + sysmptom_yes：1175
>  + symptom_no：1155
>  + sign_yes：208
>  + sign_no： 28
>+ Average annotation time(Seconds)：37
>+ Corpus from 70 emrs：[Download](lab/terms_detail_210.xls)
* __Create the training task__
<br/><img src="lab/lab_210_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_210_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_210_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_210_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.9 【230】 emrs are annoatated 
>+ Number of annotated entities： 2794
>  + sysmptom_yes：1272
>  + symptom_no：1262
>  + sign_yes：230
>  + sign_no： 30
>+ Average annotation time(Seconds)：36
>+ Corpus from 70 emrs：[Download](lab/terms_detail_230.xls)
* __Create the training task__
<br/><img src="lab/lab_230_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_230_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_230_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_230_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.10 【250】 emrs are annoatated 
>+ Number of annotated entities： 3041
>  + sysmptom_yes：1391
>  + symptom_no：1366
>  + sign_yes：253
>  + sign_no： 31
>+ Average annotation time(Seconds)：37
>+ Corpus from 70 emrs：[Download](lab/terms_detail_250.xls)
* __Create the training task__
<br/><img src="lab/lab_250_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_250_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_250_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_250_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.11 【270】 emrs are annoatated 
>+ Number of annotated entities： 3300
>  + sysmptom_yes：1497
>  + symptom_no：1488
>  + sign_yes：282
>  + sign_no： 33
>+ Average annotation time(Seconds)：35
>+ Corpus from 70 emrs：[Download](lab/terms_detail_270.xls)
* __Create the training task__
<br/><img src="lab/lab_270_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_270_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_270_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_270_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.12 【290】 emrs are annoatated 
>+ Number of annotated entities： 3529
>  + sysmptom_yes：1597
>  + symptom_no：1600
>  + sign_yes：294
>  + sign_no： 38
>+ Average annotation time(Seconds)：33
>+ Corpus from 70 emrs：[Download](lab/terms_detail_290.xls)
* __Create the training task__
<br/><img src="lab/lab_290_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_290_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_290_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_290_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.13 【310】 emrs are annoatated 
>+ Number of annotated entities： 3776
>  + sysmptom_yes：1716
>  + symptom_no：1704
>  + sign_yes：315
>  + sign_no： 41
>+ Average annotation time(Seconds)：36
>+ Corpus from 70 emrs：[Download](lab/terms_detail_310.xls)
* __Create the training task__
<br/><img src="lab/lab_310_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_310_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_310_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_310_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.14 【330】 emrs are annoatated 
>+ Number of annotated entities： 4018
>  + sysmptom_yes：1852
>  + symptom_no：1790
>  + sign_yes：333
>  + sign_no： 43
>+ Average annotation time(Seconds)：33
>+ Corpus from 70 emrs：[Download](lab/terms_detail_330.xls)
* __Create the training task__
<br/><img src="lab/lab_330_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_330_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_330_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_330_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.15 【350】 emrs are annoatated 
>+ Number of annotated entities： 4239
>  + sysmptom_yes：1994
>  + symptom_no：1898
>  + sign_yes：353
>  + sign_no：44
>+ Average annotation time(Seconds)：34
>+ Corpus from 70 emrs：[Download](lab/terms_detail_350.xls)
* __Create the training task__
<br/><img src="lab/lab_350_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_350_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_350_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_350_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.16 【370】 emrs are annoatated 
>+ Number of annotated entities： 4487
>  + sysmptom_yes：2061
>  + symptom_no：2006
>  + sign_yes：375
>  + sign_no：45
>+ Average annotation time(Seconds)：31
>+ Corpus from 70 emrs：[Download](lab/terms_detail_370.xls)
* __Create the training task__
<br/><img src="lab/lab_370_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_370_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_370_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_370_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.17 【390】 emrs are annoatated 
>+ Number of annotated entities： 4713
>  + sysmptom_yes：2157
>  + symptom_no：2122
>  + sign_yes：388
>  + sign_no：46
>+ Average annotation time(Seconds)：32
>+ Corpus from 70 emrs：[Download](lab/terms_detail_390.xls)
* __Create the training task__
<br/><img src="lab/lab_390_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_390_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_390_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_390_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />



#### 3.18 【410】 emrs are annoatated 
>+ Number of annotated entities： 4953
>  + sysmptom_yes：2269
>  + symptom_no：2228
>  + sign_yes：410
>  + sign_no：46
>+ Average annotation time(Seconds)：32
>+ Corpus from 70 emrs：[Download](lab/terms_detail_410.xls)
* __Create the training task__
<br/><img src="lab/lab_410_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_410_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_410_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_410_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />



#### 3.19 【430】 emrs are annoatated 
>+ Number of annotated entities： 5188
>  + sysmptom_yes：2379
>  + symptom_no：2360
>  + sign_yes：432
>  + sign_no：51
>+ Average annotation time(Seconds)：29
>+ Corpus from 70 emrs：[Download](lab/terms_detail_430.xls)
* __Create the training task__
<br/><img src="lab/lab_430_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_430_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_430_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_430_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.20 【450】 emrs are annoatated 
>+ Number of annotated entities： 5417
>  + sysmptom_yes：2476
>  + symptom_no：2438
>  + sign_yes：449
>  + sign_no：54
>+ Average annotation time(Seconds)：31
>+ Corpus from 70 emrs：[Download](lab/terms_detail_450.xls)
* __Create the training task__
<br/><img src="lab/lab_450_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_450_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_450_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_450_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />

#### 3.21 【470】 emrs are annoatated 
>+ Number of annotated entities： 5677
>  + sysmptom_yes：2592
>  + symptom_no：2559
>  + sign_yes：468
>  + sign_no：58
>+ Average annotation time(Seconds)：27
>+ Corpus from 70 emrs：[Download](lab/terms_detail_470.xls)
* __Create the training task__
<br/><img src="lab/lab_470_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_470_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_470_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_470_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />


#### 3.22 【500】 emrs are annoatated 
>+ Number of annotated entities： 6005
>  + sysmptom_yes：2743
>  + symptom_no：2722
>  + sign_yes：481
>  + sign_no：59
>+ Average annotation time(Seconds)：28
>+ Corpus from 70 emrs：[Download](lab/terms_detail_500.xls)
* __Create the training task__
<br/><img src="lab/lab_500_start.jpg" width = "400" height = "350" alt="" align=center />

* __Train the model__
 ![train](lab/lab_500_tasks.jpg) 

* __Report of the model(BiLSTM-CRF & IDCNN-CRF)__
<br/> <img src="lab/lab_500_report_bilstm.jpg" width = "420" height = "320" alt="" align=center />
<img src="lab/lab_500_report_idcnn.jpg" width = "420" height = "320" alt="" align=center />

### Overall of the experimental results
 ![results](lab/results.jpg) 

