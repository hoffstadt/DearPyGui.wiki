| [Basics](#basics) - [Tips](#tips) - [Updating Series](#updating-series) - [Gallery](#gallery) - [0.6.x](https://github.com/hoffstadt/DearPyGui_06/wiki/Plots) |
|-|

## Basics
Plots are composed of multiple components. These include plot axes, data series, and an optional legend. Below is the minimal example for creating a plot:
```python
import dearpygui.dearpygui as dpg
from math import sin

sindatax = []
sindatay = []
for i in range(0, 100):
    sindatax.append(i/100)
    sindatay.append(0.5 + 0.5*sin(50*i/100))

with dpg.window(label="Tutorial"):

    # create plot
    with dpg.plot(label="Line Series", height=400, width=400):

        # optionally create legend
        dpg.add_plot_legend()

        # REQUIRED: create x and y axes
        dpg.add_plot_axis(dpg.mvXAxis, label="x")
        dpg.add_plot_axis(dpg.mvYAxis, label="y")

        # series belong to a y axis
        dpg.add_line_series(sindatax, sindatay, label="0.5 + 0.5 * sin(x)", parent=dpg.last_item())

dpg.start_dearpygui()
```
Results:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/plots.PNG)

## Tips

* Click & Drag: to pan the plot
* Click & Drag on Axis: to pan the plot in one direction
* Double Click: scales plot to data
* Right Click & Drag: to zoom to an area
* Double Right Click: opens settings
* Shift + Right Click & Drag: to zoom to an area that fills a current axis
* Scroll Mouse Wheel: zooms
* Scroll Mouse Wheel on Axis: zooms only that axis
* Toggle data sets on the legend to hide them


## Updating Series
You can update the series on a plot by either adding a series using the same name or by clearing the plot. This is shown below:

```python
import dearpygui.dearpygui as dpg
from math import sin, cos

# pregenerate id
series_id = dpg.generate_uuid()

sindatax = []
sindatay = []
for i in range(0, 100):
    sindatax.append(i/100)
    sindatay.append(0.5 + 0.5*sin(50*i/100))

def update_series():

    cosdatax = []
    cosdatay = []
    for i in range(0, 100):
        cosdatax.append(i/100)
        cosdatay.append(0.5 + 0.5*cos(50*i/100))
    dpg.set_value(series_id, [cosdatax, cosdatay])

with dpg.window(label="Tutorial"):

    dpg.add_button(label="Update Series", callback=update_series)

    with dpg.plot(label="Line Series", height=400, width=400):
        dpg.add_plot_axis(dpg.mvXAxis, label="x")
        dpg.add_plot_axis(dpg.mvYAxis, label="y")
        dpg.add_line_series(sindatax, sindatay, label="0.5 + 0.5 * sin(x)", parent=dpg.last_item(), id=series_id)

dpg.start_dearpygui()
```

## Gallery

<img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/controls.gif" width="270"> <img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/dnd.gif" width="270"> <img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/pie.gif" width="270">

<img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/query.gif" width="270"> <img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/bars.gif" width="270">
<img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/rt.gif" width="270">

<img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/stem.gif" width="270"> <img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/markers.gif" width="270">
<img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/shaded.gif" width="270">

<img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/candle.gif" width="270"> <img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/heat.gif" width="270">
<img src="https://raw.githubusercontent.com/wiki/epezent/implot/screenshots3/tables.gif" width="270">