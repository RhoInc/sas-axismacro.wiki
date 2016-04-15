This example moves slightly beyond the basic functionality of the %axisorder macro. The examples on this page use the same data as the [Getting Started](https://github.com/RhoInc/sas-axismacro/wiki/Getting%20Started) examples. 

The default for the macro is to try to give start, end, and by values that will result in 6 tick marks.

```
*--- default macro application ---;
%axisorder
   (data=plotdata
   ,var=result
   ); 
```

![sas-axismacro beyond the basics](https://github.com/RhoInc/sas-axismacro/blob/master/img/bb1.png)

The macro has an optional parameter that lets you specify a different number of tick marks. For instance, if you have a very small figure you might only want 4 tick marks.

```
*--- ask for 4 tick marks ---;
%axisorder
   (data=plotdata
   ,var=result
   ,majtarg=4
   );
```

![sas-axismacro beyond the basics](https://github.com/RhoInc/sas-axismacro/blob/master/img/bb2.png)

On the other hand, very large figures might have room for many more tick marks.

```
*--- ask for 12 tick marks ---;
%axisorder
   (data=plotdata
   ,var=result
   ,majtarg=12
   );
```

![sas-axismacro beyond the basics](https://github.com/RhoInc/sas-axismacro/blob/master/img/bb3.png)

The macro is able to fit an axis range using more than one variable.

- E.g., if you are including error bars in your plot.

The macro is also able to incorporate hardcoded values into the axis range.

- E.g., if you want to make sure zero is included in your axis range.

```
*--- multiple variables (var=) and zero (val=) ---;
%axisorder
   (data=plotdata
   ,var=result errorupper errorlower
   ,val=0
   );
```

![sas-axismacro beyond the basics](https://github.com/RhoInc/sas-axismacro/blob/master/img/bb4.png)

Visit the [An ODS Graphics Digression](https://github.com/RhoInc/sas-axismacro/wiki/An%20ODS%20Graphics%20Digression) page to see a mini-rant about the default ODS Graphics continuous axis ranges.