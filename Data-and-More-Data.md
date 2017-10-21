Welcome to the SPRE.R wiki!

## Data organization/transformation in SPRE for statistical and data science
It should be noted that while any OT or medical data can be input into Excel, the data is often statistically transformed depending upon the OT practice area for analysis in SPRE. In medical research, for example, the data has been given as consecutive values of the Gleason score for prostate cancer.

### Data organization for Hippotherapy in OT
For data in the HEAT measure for Hippotherapy (Malone et al., 2016, Brenau University, GA), the raw data for each domain was analyzed as: 
```		
     HEATTOTAL/HEATStaticPosture
```
And the HEATTOTAL data, the additive sum of all subdomains for a single participant, is analyzed as:
```
     HEATTOTAL/1
```
### Data organization for Falls in Elders in OT
The data for falls in elders is further transformed by enclosing the ratio in a square root. This reduces the magnitude of the data and thus reduces the value of the error fuction in imputed data.

```
      SQ.RT [#Falls(or)FOF/OT Measure]
```
### Data organization for Obesity - weight loss in children in OT
The data for Obesity studies are taken as a ratio of 'skill that promotes weight loss'/'BMI'. In general, the skill would be 'volition'.  The final data 'FData' are ordered comparing the first to last values of BMI, since that is the area of primary interest. Using this method, changes in BMI affecting obesity can be recorded in weeks rather than in months.

```
     volition/BMI or communication/BMI or motor_skills/BMI
```

If communication and motor skills are part of the OT program, then an overall score may be obtained by adding volition and 1 other domain, then dividing by BMI. This increases the scale of the data and allows for more detail in the results.

```
     volition+Communication/BMI and volition+motor_skills/BMI
```

### In General:
Data for 5 of the 6 practice areas in OT have been transformed using either the specific examples as above, or more usually the sq.rt [ratio] transform given similar to the one used in Falls in Elders.

In SPRE, as statistics and data science, each participant is their own control, which means that the efficacy of data no longer depends on having a homogeneous participant pool. In this case, participants with varying comorbidities can be analyzed separately as single-subjects. Total data can be taken and then analyzed for a small group.  All the data is recorded in Excel, and missing data imputed where the whole of the data represents the participant’s actual results. The method used is given below:

```
Weissman-Miller, D. Holmes, W. (2015). Novel Low-Error Interpolation Method for a Fall Prevention Program Using the Single- Subject Design Statistical Model SPRE. International Journal of Current Research in Life Sciences. Vol. 4, No. 10, pp.429-435 October 21015. http://www.ijcrls.com
```
NOTE: The imputation method implies that the data points should either be closer together or transform the data to lower order of magnitude to reduce the error function. In general, if the transforms above are used in OT data, then data can be imputed as the middle value between 2 existing data points. In personalized medical data, where instrumentation data is used, then no imputation is necessary.