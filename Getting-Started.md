This page illustrates a basic application of the %axisorder macro. 

We begin by generating some DUMMY data. 

```
*------------------------------------------------------------;
*---------- dummy data generation ----------;
*------------------------------------------------------------;

data plotdata;
   do time = 0 to 10;
      result = 21*ranuni(1) + 13;
      output;
   end;
run;
```

We now allow SGPLOT to produce a plot using its defaults.

```
*------------------------------------------------------------;
*---------- default plot ----------;
*------------------------------------------------------------;

proc sgplot data=plotdata;
   series y=result x=time;
run;
```

![sas-axismacro getting started](https://github.com/RhoInc/sas-axismacro/blob/master/img/gs1.png)

Many viewers will be put off by the fact that there are not tick marks to bound the low and high values on the y-axis. While there are options for forcing SGPLOT to give you bounding tick marks in later SAS versions, the %axisorder macro can give you bounding tick marks regardless of the SAS version. 

The result of the below macro call is a set of macro variables `&_AxisStart`, `&_AxisEnd`, and `&_AxisBy` which get used in a `YAXIS` statement. 

```
*-------------------------------------------------------------;
*---------- the macro produces some macro variables ----------;
*-------------------------------------------------------------;

%axisorder
   (data=plotdata
   ,var=result
   );


*-------------------------------------------------------------;
*---------- these macro variables are used in YAXIS ----------;
*-------------------------------------------------------------;

proc sgplot data=plotdata;
   series y=result x=time;
   yaxis values=(&_AxisStart to &_AxisEnd by &_AxisBy);
run;
```

![sas-axismacro getting started](https://github.com/RhoInc/sas-axismacro/blob/master/img/gs2.png)

Now that the macro code is in place, the `YAXIS` is on autopilot for all of eternity; just set it and forget it!

Visit the [Beyond the Basics](https://github.com/RhoInc/sas-axismacro/wiki/Beyond%20the%20Basics) page to see a slightly more advanced application of the %axisorder macro.