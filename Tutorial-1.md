In this first tutorial, we will look at how to use Rcssplot to customize visualizations with style sheets.

The procedure has four steps. First, we create a custom plot function that uses R's base graphics functions. Second, we transform this function into another one that takes style sheets as input. Third, we create style definitions that match the custom plotting function. Fourth, we test the whole system and tweak the style sheets as necessary.


### Step 1 - write a plot function using base graphics

In the first step, we create a custom plot function using R's base graphics functions. For example, a custom scatter plot function may look like this.

```
customScatterPlot <- function(x, y) {
   plot (x, y, type = "n")
   points (x, y)
   title (main = "Base graphics")
}
```

Here, the first command creates of the plotting space, the second command adds the points, and the third command writes a title at the top of the chart.

We can test the function works by running it with some test data, for example from the "mtcars" data frame provided with R, 

```
customScatterPlot (mtcars$hp, mtcars$mpg)
```

&nbsp;
![](https://cloud.githubusercontent.com/assets/7260190/6651442/42547cf2-ca3a-11e4-8ae4-28272fa7d8c1.png)
&nbsp;

Let's ignore the labeling on the axes. Apart from that, the plot looks quite 'normal'.

### Step 2 - make the plot function compatible with Rcss

In the second step, we edit the custom function to enable Rcss functionality. 

```
customRcssScatterPlot <- function(x, y, Rcss = NULL, Rcssclass = c()) {
   Rcssplot (x, y, type = "n", Rcss = Rcss, Rcssclass = Rcssclass)
   Rcsspoints (x, y, Rcss = Rcss, Rcssclass = Rcssclass)
   Rcsstitle (main="Rcss plot", Rcss = Rcss, Rcssclass = Rcssclass)
}
```

The "Rcss" in the function name is really not important at all. The other changes, however, are important. 

In the function definition, there are now new arguments "Rcss" (with default set to `NULL`) and "Rcssclass" (with default set to an empty vector). These will allow us to plot data using different styles.

In the body of the function, there are now "Rcss" prefixes before the calls to `plot` and `points`. The style information from the function header is also passed on to these `Rcssplot` and `Rcsspoints` functions. 

We can check that the function works by running it on test data as before

```
library(Rcssplot)
customRcssScatterPlot (mtcars$hp, mtcars$mpg)
```

&nbsp;
![](https://cloud.githubusercontent.com/assets/7260190/6651443/455556c4-ca3a-11e4-9315-84dac7912e64.png)
&nbsp;

This is equivalent to output of the previous function. (Well, the title is different)


### Step 3 - create a style sheet

We now define a style for plotting. In a separate file, let's enter the following declaration blocks

```
points {
   pch: 19;
}

title {
   font: 2;
   adj: 1;
}

points, title {
   col: #333333;
}
```

The first block states that points should be plotted using symbols (`pch`) with code 19 (closed circles). 

The second block defines properties for the title. The title text is defined as bold (`font`) and aligned to the right (`adj`).

The third blocks sets a color property (`col`). Because the declaration includes two items before the braces, the color property is defined for both the points and the title.

Now, let's introduce classes. Here are two additional declaration blocks.

```
points.large {
   cex: 2;
}

points.red {
   col: #ff0000;
}
```

The first block defines the size of the symbols (`cex`) as twice as large as usual. But because the declaration before the braces includes a dot, (`.large`), the definition is recorded as a subclass (`large`). 

The next block defines another subclass (`red`) in which points are colored red. 

Ok, let's save this style definition file, e.g. `customstyle.Rcss`.


### Step 4 - plot data with style

Back in the R environment, let's load the style definition and then apply the styles to plot our data. 

```
customstyle = Rcss("customstyle.Rcss")
```

This command loads the style sheet. If the style file is formatted correctly, it should finish without producing output. If the Rcss definitions are not formated properly (as above), you will see some error messages.

Now let's apply the style sheets to our custom plot. 

```
customRcssScatterPlot (mtcars$hp, mtcars$mpg, 
		Rcss = customstyle)
customRcssScatterPlot (mtcars$hp, mtcars$mpg, 
		Rcss = customstyle, Rcssclass = c("large"))
customRcssScatterPlot (mtcars$hp, mtcars$mpg, 
		Rcss = customstyle, Rcssclass = c("red"))
customRcssScatterPlot (mtcars$hp, mtcars$mpg, 
		Rcss = customstyle, Rcssclass = c("large", "red"))
```

&nbsp;
![](https://cloud.githubusercontent.com/assets/7260190/6651444/473eacc4-ca3a-11e4-9372-485b54c72ad6.png)
&nbsp;

These four commands produce four different-looking plots. Note how certain requests specified in the style sheet are either incorporated or ignored in the plot depending on what classes are passed to the Rcssclass argument.



### Exercises

The above examples can be tweaked and customized even further. Here are some ideas/exercises to try out. 



1. Change the way points are displayed. For example, use different colors for their background and outline.

  *Hint:* use parameters `col`, `bg`, `lwd` in the points block of the Rcss.  

2. Change the way the axes are displayed. For example, adjust the spacing between the axes lines and the labels.

  *Hint:* In function `customScatterPlot`, prevent `plot` from drawing axes automatically and draw them separately using R's `axis` commands. Then correspondingly tweak the Rcssplot version of the function. Add corresponding blocks in the Rcss file.  

3. Try to code a function for a scatter plot which allows the user to customize all the features as above (style of points, title, and axes). Compare the length of this traditional implementation with the Rcssplot version.

