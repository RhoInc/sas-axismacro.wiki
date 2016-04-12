The aesthetics of ODS Graphics are very different from those of SAS/GRAPH. One notable difference is that by default ODS Graphics do not require that all data points be bounded by tick marks.

![sas-axismacro ods digression](https://github.com/RhoInc/sas-axismacro/blob/master/img/dig1.png)

The simplest way to bound all data points with tick marks in ODS Graphics is to use the options THRESHOLDMIN and THRESHOLDMAX (9.3 and higher).

```
*--- using thresholds ---;
yaxis thresholdmin=1 thresholdmax=1;
```

![sas-axismacro ods digression](https://github.com/RhoInc/sas-axismacro/blob/master/img/dig2.png)

However, using this approach leaves SAS in charge of choosing how many tick marks are created. Unfortunately, SAS seems to be rather inflexible as it relates to the number of tick marks shown.

```
*--- 2in tall ---;
ods graphics / height=2in width=4in;
```

![sas-axismacro ods digression](https://github.com/RhoInc/sas-axismacro/blob/master/img/dig3.png)

```
*--- 6in tall ---;
ods graphics / height=6in width=6in;
```

![sas-axismacro ods digression](https://github.com/RhoInc/sas-axismacro/blob/master/img/dig4.png)

```
*--- 12in tall ---;
ods graphics / height=12in width=9in;
```

![sas-axismacro ods digression](https://github.com/RhoInc/sas-axismacro/blob/master/img/dig5.png)

This insistence on the part of SAS that we use a certain number of tick marks is not appealing. Instead it makes more sense to use the %AxisOrder macro and specify a value of MajTarg that makes sense based on the height of your output.

```
*--- 2in tall - MajTarg=4 ---;
ods graphics / height=2in width=4in;

%axisorder
   (data=plotdata
   ,var=result 
   ,majtarg=4
   );
```

![sas-axismacro ods digression](https://github.com/RhoInc/sas-axismacro/blob/master/img/dig6.png)

```
*--- 6in tall - MajTarg=10 ---;
ods graphics / height=6in width=6in;

%axisorder
   (data=plotdata
   ,var=result 
   ,majtarg=10
   );
```

![sas-axismacro ods digression](https://github.com/RhoInc/sas-axismacro/blob/master/img/dig7.png)

```
*--- 12in tall - MajTarg=20 ---;
ods graphics / height=12in width=9in;

%axisorder
   (data=plotdata
   ,var=result 
   ,majtarg=20
   );
```

![sas-axismacro ods digression](https://github.com/RhoInc/sas-axismacro/blob/master/img/dig8.png)

Thus endeth the digression. 

Visit the [Round Values are Overrated](https://github.com/RhoInc/sas-axismacro/wiki/Round%20Values%20are%20Overrated) page to see how to obtain less-round by values in your axis range.