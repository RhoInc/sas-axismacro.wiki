 The default for the %axisorder macro is to return by values of the form:

- 1, 2, 2.5, or 5.

In this particular example, the macro selects 5 as the best choice.

```
*--- default macro application ---;
%axisorder
   (data=plotdata
   ,var=result
   );
```

![sas-axismacro round values](https://github.com/RhoInc/sas-axismacro/blob/master/img/rv1.png)

However, there is an optional parameter `RoundBys` that will allow the macro to search among a larger set of candidate by values. The larger set adds the following values to our original list:

- 1.25, 1.5, 3, 4, 6, 7.5, and 8

The amount of wasted space at the top and bottom is what drives the selection of the recommended by values. In the case of our dummy dataset, we have less wasted space when we use 4 as the by value.

```
*--- RoundBys=N broadens the search list ---;
%axisorder
   (data=plotdata
   ,var=result
   ,roundbys=N
   );
```

![sas-axismacro round values](https://github.com/RhoInc/sas-axismacro/blob/master/img/rv2.png)

Visit the [Unbounded Data Points](https://github.com/RhoInc/sas-axismacro/wiki/Unbounded%20Data%20Points) page to see how to obtain axis ranges that allow the highest/lowest data points to be unbounded by tick marks.