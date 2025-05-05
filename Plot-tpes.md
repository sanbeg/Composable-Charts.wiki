
# Plot types

The library supports several plot types.

## line

`line(dataSet, color=Color.Black)`

![line](https://github.com/sanbeg/Composable-Charts/blob/main/composable-chart/src/debug/screenshotTest/reference/com/sanbeg/composable_chart/PreviewPlotTypes/PlotPreview_748aa731_4f59fc0b_0.png)

## scatter

`scatter(dataSet, radius=1.dp, color=Color.Black)`

![scatter](https://github.com/sanbeg/Composable-Charts/blob/main/composable-chart/src/debug/screenshotTest/reference/com/sanbeg/composable_chart/PreviewPlotTypes/PlotPreview_748aa731_4f59fc0b_1.png)

## area

`area(dataSet, brush=SolidColor(Color.Cyan))`

![scatter](https://github.com/sanbeg/Composable-Charts/blob/main/composable-chart/src/debug/screenshotTest/reference/com/sanbeg/composable_chart/PreviewPlotTypes/PlotPreview_748aa731_4f59fc0b_2.png)


## step

Step graphs can be drawn with the step either after or before the
point.  This can be seem more easily when drawn in conjunction with a
scatter plot, i.e.

```kotlin
step(it, color=Color.Blue)
scatter(it, radius=1.dp, color=Color.Black)
```

![step](https://github.com/sanbeg/Composable-Charts/blob/main/composable-chart/src/debug/screenshotTest/reference/com/sanbeg/composable_chart/PreviewPlotTypes/PlotPreview_748aa731_4f59fc0b_4.png)

```kotlin
step(it, color=Color.Blue, where=StepVertical.Pre)
scatter(it, radius=1.dp, color=Color.Black)
```

![scatter](https://github.com/sanbeg/Composable-Charts/blob/main/composable-chart/src/debug/screenshotTest/reference/com/sanbeg/composable_chart/PreviewPlotTypes/PlotPreview_748aa731_4f59fc0b_5.png)

# Discrete functions

To plot a mathematical function, you can use `Function` composable.  This supports similar plot types to the `Plot` composable, but rather than take a `DataSet` as it's first argument, it takes a lambda as it's last argument.  i.e.

```kotlin
Chart(
    modifier = Modifier
         .size(150.dp)
         .yRange(-1f, 1f)
         .xRange(0f, 100f)
    ) {
        Function {
            line { x -> sin(x / PI.toFloat().times(2)) }
        }
}
```

![function](https://github.com/sanbeg/Composable-Charts/blob/main/composable-chart/src/debug/screenshotTest/reference/com/sanbeg/composable_chart/PreviewFunctions/PreviewSinFunction_748aa731_0.png)

## Reference

See the [KDocs](https://sanbeg.github.io/Composable-Charts/composable-chart/com.sanbeg.composable_chart.plots/index.html) for more info.

