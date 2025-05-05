This library has a built in scaling functionality.  This allows you specify the range of data to be shown by your chart and pass in the data in whatever logical units make sense for your use case, and allow the chart to scale it automatically.

The scale is set with the [xRange](https://sanbeg.github.io/Composable-Charts/composable-chart/com.sanbeg.composable_chart.core/x-range.html)  and [yRange](https://sanbeg.github.io/Composable-Charts/composable-chart/com.sanbeg.composable_chart.core/y-range.html) modifiers, which can be applied to a `Chart`, to ensure consistent scaling, or to a `Plot` or axis to allow plots with different scales to coexist within the same chart.

## Manual scaling

To manually scale your chart, you can specify two floats, for example `Modifier.xRange(0f, 10f)`.  This is equivalent to `Modifier.xRange(chartRangeOf(0f, 10f)`.

## Scaling to fit a data set

To fit a charge range exactly to your data, you can get the X & Y range of the data set, and bind that to the chart, i.e.
```kotlin
Chart(Modifier.xRange(myData.xRange()).yRange(myData.yRange()) { }
```

Often, you'd want to fit the data, but also include the origin; for this we can use the [includeZero](https://sanbeg.github.io/Composable-Charts/composable-chart-data/com.sanbeg.composable_chart_data.geometry/include-zero.html) extension.
```kotlin
val xRange = myData.xRange().includeZero()
val yRange = myData.yRange().includeZero()
Chart(Modifier.xRange(xRange).yRange(yRange)
```

## Inverted scale

Note that unlike a Kotlin range, a `ChartRange` doesn't enforce ordering of its start and end; inverting the range will simply cause the data to be inverted; i.e. specifying `Modifier.yRange(10f, 0f)` would give you a scale with 10 at the bottom and 0 on the top.
