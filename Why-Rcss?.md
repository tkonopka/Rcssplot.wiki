The R graphical system is easy to use. To create a scatter plot - a complex  collection with lines, points, and labels - we write

```plot(x, y)```

where `x` and `y` are vectors of numbers. It is also possible to customize the  plot to give it a distinctive look. To change symbols and colors, for example, we can ammend the command as follows

```plot (x, y, col = "red", pch = 19)```

This approach is great for interactive data exploration. We type a small command  and immediately see the results. Based on what we see, we ammend the command and again immediately see the changes. And so on.

Yet the simplicity also has disadvantages. 


### Complex plots

What happens if we want customize other elements of the chart? In R we can tune every aspect of a chart (colors, widths, positions, etc. of symbols, lines, axes, labels, etc.) But if specify each property within the `plot` command, the code soon becomes unwieldy. 

What happens if we want to create a complex chart with several elements, each with its own graphical properties? The code becomes even more complex. In practice, we may end up with more code defining the graphics than processing data.

One solution for this issue is to wrap the base graphics commands in new functions. For example, we can define a new function, say `plotCustom`, with the desired aesthetics. We can then use it instead of `plot`. However, with this approach it is difficult to create several custom functions with a consistent look.

So, what to do? Similar difficulties arose in web design many years ago. 
The web community solved them with [cascading style sheets](http://www.w3.org/Style/CSS/Overview.en.html).


### Style sheets

In web design, the content and the aesthetics of a web page are clearly separated. The content is programmed using hypertext markup language ([HTML](http://www.w3schools.com/html/default.asp)). The look-and-feel is defined via cascading style sheets ([css](http://www.w3schools.com/css/)). 

The separation is powerful. It allows a designer to tweak the look of an entire web site by modifying a few settings in a dedicated file. At the same time, it allows a developer to navigate/debug the functionality of a page without looking at (and maybe breaking) code dealing only with graphics.


### Style sheets in R

The aim of the Rcssplot package is to provide an equivalent of cascading style sheets for the R environment. Style sheets in R should separate data from aesthetics. They would thereby simplify data analysis and data visualization.

In practice, the custom plot in the example above would be implemented using the Rcssplot package as follows. We would have two distinct files. In an R style sheet, say `mystyle.Rcss`, we would enter definitions such as

```
plot {
  col: red;
  pch: 19;
}
```

In an R script (or in interactive mode), we would first load the style definition. Then, we would plot the data with the style. Together, it would look like this

```
mystyle = Rcss ("mystyle.Rcss")
Rcssplot (x, y, Rcss = mystyle)
```

Here, the function `Rcssplot` replaces the previous `plot` to allow the package to interpret and apply the desired style. 


### Action

The simple example may not look impressive at first. But the method does pay dividends when dealing with more complex compositions. 

Consider the two charts below. They were created using the same R code; all differences between them are due to style sheets. 

&nbsp;
![](https://cloud.githubusercontent.com/assets/7260190/6651254/e67084c4-ca31-11e4-8c8b-88ccac3489a0.png)

&nbsp;
The tutorials and documentation explain how to use the Rcssplot package for your plots.
