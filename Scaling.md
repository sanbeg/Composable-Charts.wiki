This library has a built in scaling functionality.  This allows you specify the range of data to be shown by your chart and pass in the data in whatever logical units make sense for your use case, and allow the chart to scale it automatically.

The scale is set with the `xRange` and `yRange` modifiers, which can be applied to a `Chart`, to ensure consistent scaling, or to a `Plot` or axis to allow plots with different scales to coexist within the same chart.

## Manual scaling

To manually scale your chart, you can specify two floats, for example `Modifier.xRange(0f, 10f)`.  This is equivalent to `Modifier.xRange(chartRangeOf(0f, 10f)`.

## scaling to fit a data set

To fit a charge range exactly to your data, you can get the X & Y range of the data set, and bind that to the chart, i.e.
```kotlin
Chart(Modifier.xRange(myData.xRange()).yRange(myData.yRange()) { }
```

Often, you'd want to fit the data, but also include the origin; for this we can use the `includeZero` extension.
```kotlin
val xRange = myData.xRange().includeZero()
val yRange = myData.yRange().includeZero()
Chart(Modifier.xRange(xRange).yRange(yRange)
```

