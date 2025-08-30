This page contains some more detailed and advanced topics.

## Discrete axis for strings or integers

If the x or y values of your function are integers or floats, the chart will default to continuous axes which means, it will support interpolation of ticks and dynamically adjust the axes ranges.

If you have specific string values for one domain, you can simply use them as x-values when creating the `Function`:

```gdscript
var f := Function.new(
		['A', 'B', 'C'],
		[10, 20, 15],
		'Function Name',
		{ color = Color.GREEN, marker = Function.Marker.CIRCLE, type = Function.Type.SCATTER }
	)
```

In case you have a y-axis domain of integers and want to make it discrite (i.e. avoid any interpolation), you have to override the default behavior by defining your own `ChartAxisDomain` and y-label printing function _before_ plotting:

```gdscript
var y_max_value = ... # Compute the maximum of your y values
chart.set_y_domain(0, y_max_value) # Overwrite the default y-domain
chart.y_labels_function = func(value: float): return str(int(value)) # Define a custom y-label printing function

chart.plot(f)
```

A working example can be found in the `ScatterChartDiscrete` example in `addons/easy_charts/examples/scatter_chart_discrete/`. The following screenshot is from this example and illustrates a string-based x-domain (time as "hours of day") and integer-based y-domain ("count of spotted animals").

![Screenshot demonstrating a chart with string-based x-axis and integer-based y-axis](assets/discrete-axis-domains.png)
