<a name="set_config" href="#set_config">#</a> graph.<b>setConfig</b>(<i>config</i>)

Set [Cosmos configuration](https://github.com/cosmograph-org/cosmos/wiki/Cosmos-configuration#cosmos-configuration-properties). The changes will be applied in real time.

<br/><br/>
<a name="set_point_positions" href="#set_point_positions">#</a> graph.<b>setPointPositions</b>(<i>pointPositions</i>)

The `setPointPositions` method is used to set the positions of the points in a Cosmos graph. This method takes a single argument, `pointPositions`, which is an array of numbers representing the x and y coordinates of each point in the graph. The format of the array is as follows:

`[x1, y1, x2, y2, ..., xn, yn]`

Here, `n` represents the index of the point. For instance, if you have three points in your graph, the `pointPositions` array would look like this:

`[x1, y1, x2, y2, x3, y3]`

Each pair of numbers in the array represents the x and y coordinates of a single point. For example, `[1, 2, 3, 4, 5, 6]` would set the first point to (1, 2), the second point to (3, 4), and the third point to (5, 6).

Here's an example of how you might use this method in your code:

```javascript
// Assuming 'graph' is an instance of a Cosmos graph

// Set the positions of the points
graph.setPointPositions([1, 2, 3, 4, 5, 6]);

// Render the graph
graph.render();
```

<br/><br/>
<a name="set_point_colors" href="#set_point_colors">#</a> graph.<b>setPointColors</b>(<i>pointColors</i>)

The `setPointColors` method sets the colors for the points in a Cosmos graph. The `pointColors` parameter is an array representing the colors of points in the format `[r1, g1, b1, a1, r2, g2, b2, a2, ..., rn, gn, bn, an]`, where each color is represented in RGBA format. Here's a breakdown of the format:

* `r`: Red value (0-1)
* `g`: Green value (0-1)
* `b`: Blue value (0-1)
* `a`: Alpha value (0-1, where 0 is fully transparent and 1 is fully opaque)

Each group of four values (`r`, `g`, `b`, `a`) represents the color of a single point in the graph. The order of the colors in the array corresponds to the order of the points in the graph's data.

Suppose you have a Cosmos graph with three points, and you want to set the first point to red, the second point to green, and the third point to blue. Here's how you can use the `setPointColors` method to achieve this:

```javascript
// Assuming 'graph' is an instance of a Cosmos graph

// Define the point colors in RGBA format
const pointColors = [
  1, 0, 0, 1, // Red
  0, 1, 0, 1, // Green
  0, 0, 1, 1  // Blue
];

// Set the point colors
graph.setPointColors(pointColors);

// Render the graph
graph.render();
```

This will set the colors of the points in the graph to the specified values. Note that the number of colors in the `pointColors` array should match the number of points in the graph's data. If there are more colors than points, the extra colors will be ignored. If there are fewer colors than points, the remaining points will use the default color.

<br/><br/>
<a name="set_point_sizes" href="#set_point_sizes">#</a> graph.<b>setPointSizes</b>(<i>pointSizes</i>)

The `setPointSizes` method sets the sizes for the graph points. The `pointSizes` parameter is an array representing the sizes of points in the format `[size1, size2, ..., sizen]`, where `n` is the index of the point. Each size value corresponds to the size of the point at the same index in the graph's data.

Suppose you have a graph with three data points, and you want to set the size of the first point to 10, the second point to 20, and the third point to 30. Here's how you can use the `setPointSizes` method to achieve this:

```javascript
// Assuming 'graph' is an instance of the graph class

// Set the point sizes on the graph
graph.setPointSizes([10, 20, 30]);

// Render the graph
graph.render();
```

<br/><br/>
<a name="set_links" href="#set_links">#</a> graph.<b>setLinks</b>(<i>links</i>)

The `setLinks` sets the links for the graph. The `links` parameter is an array representing the connections between points in the format `[source1, target1, source2, target2, ..., sourcen, targetn]`, where `source` and `target` are the indices of the points being linked. Each pair of elements in the array represents a single link.

Suppose you have a graph with 4 points, and you want to create links between point 0 and point 1, point 1 and point 2, and point 2 and point 3. Here's how you can use the `setLinks` method to achieve this:

```javascript
// Assuming 'graph' is an instance of a Cosmos graph

// Define the links between points
const links = [0, 1, 1, 2, 2, 3];

// Set the links for the graph
graph.setLinks(links);

// Alternatively, you can also use a nested array format for better readability
const linksNested = [[0, 1], [1, 2], [2, 3]];
graph.setLinks(linksNested.flat()); // Use the flat() method to convert the nested array into a flat array
```

The resulting graph will have 3 links in total.

<br/><br/>
<a name="set_link_colors" href="#set_link_colors">#</a> graph.<b>setLinkColors</b>(<i>linkColors</i>)

The `setLinkColors` method sets the colors for the graph links. The `linkColors` parameter is an array representing the colors of links in the format `[r1, g1, b1, a1, r2, g2, b2, a2, ..., rn, gn, bn, an]`, where each color is in RGBA format. Here's a breakdown of the format:

* `r`: Red value (0-1)
* `g`: Green value (0-1)
* `b`: Blue value (0-1)
* `a`: Alpha value (0-1, where 0 is fully transparent and 1 is fully opaque)

The array should contain a multiple of 4 elements, where each set of 4 elements represents the RGBA color for a single link. The order of the colors in the array corresponds to the order of the links in the graph.

Suppose you have a graph with three links, and you want to set the first link to red, the second link to green, and the third link to blue. Here's how you can use the `setLinkColors` method:

```javascript
// Assuming 'graph' is an instance of a Cosmos graph

// Set the link colors
const linkColors = [
  1, 0, 0, 1, // Red
  0, 1, 0, 1, // Green
  0, 0, 1, 1, // Blue
];
graph.setLinkColors(linkColors);
```

In this example, the `linkColors` array contains three sets of 4 elements, each representing the RGBA color for a single link. The first set `[255, 0, 0, 1]` sets the first link to red, the second set `[0, 255, 0, 1]` sets the second link to green, and the third set `[0, 0, 255, 1]` sets the third link to blue.

<br/><br/>
<a name="set_link_widths" href="#set_link_widths">#</a> graph.<b>setLinkWidths</b>(<i>linkWidths</i>)

The `setLinkWidths` method sets the widths for the graph links. The `linkWidths` parameter is an array representing the widths of links in the format `[width1, width2, ..., widthn]`, where `n` is the index of the link. The order of the widths in the array should correspond to the order of the links in the graph.

Suppose you have a graph with three links, and you want to set the width of the first link to 1, the second link to 2, and the third link to 3. You can achieve this by calling the `setLinkWidths` method as follows:

```javascript
// Assuming 'graph' is an instance of a Cosmos graph

// Set link widths
graph.setLinkWidths([1, 2, 3]);

// Render the graph
graph.render();
```

<br/><br/>
<a name="set_link_arrows" href="#set_link_arrows">#</a> graph.<b>setLinkArrows</b>(<i>linkArrows</i>)

The `setLinkArrows` method sets the arrows for the graph links. **linkArrows** - An array of booleans indicating whether each link should have an arrow. The array should have the same length as the number of links in the graph. The value at each index corresponds to the link with the same index. For example, `[true, false, true]` sets arrows on the first and third links, but not on the second link.

Suppose we have a graph with three links, and we want to set arrows on the first and third links. Here's how we can use the `setLinkArrows` method:

```javascript
// Assuming 'graph' is an instance of a Cosmos graph

// Set arrows on the first and third links
graph.setLinkArrows([true, false, true]);

// Render the graph
graph.render();
```

<br/><br/>
<a name="set_link_strengths" href="#set_link_strengths">#</a> graph.<b>setLinkStrength</b>(<i>linkStrength</i>)

The `setLinkStrength` sets the strength for the graph links. The `linkStrength` parameter should be an array representing the strength of each link in the format `[strength1, strength2, ..., strengthn]`, where `n` is the index of the link. The length of the `linkStrength` array should match the number of links in the graph.

Suppose we have a graph with three links, and we want to set the strength of the first link to 0.1, the second link to 0.2, and the third link to 0.3. Here's how we can use the `setLinkStrength` method:

```javascript
// Assuming 'graph' is an instance of a Cosmos graph

// Create an array of link strengths
const linkStrengths = [0.1, 0.2, 0.3];

// Set the link strengths
graph.setLinkStrength(linkStrengths);

// Render the graph
graph.render();
```

<br/><br/>
<a name="render" href="#render">#</a> graph.<b>render</b>([<i>runSimulation</i>])

The `render` method renders the graph and optionally runs the simulation. **`runSimulation`** (optional, default: `true`) - A boolean flag that determines whether the simulation should run when the graph is rendered. If set to `false`, the graph will be rendered without running the simulation.

<br/><br/>
<a name="zoom_to_node_by_index" href="#zoom_to_node_by_index">#</a> graph.<b>zoomToPointByIndex</b>(<i>index</i>, [<i>duration</i>], [<i>scale</i>], [<i>canZoomOut</i>])

Center the view on the specified point (by its <i>index</i>) and zoom in with a given animation <i>duration</i> and <i>scale</i> value. The default <i>duration</i> is 700 and the default <i>scale</i> is 3. To zoom in closer set a greater scale value. If the <i>scale</i> value is less than the current scale value, the view will be zoomed out. To prevent zooming out from the node, set <i>canZoomOut</i> value to `false`.

<br/><br/>
<a name="set_zoom_level" href="#set_zoom_level">#</a> graph.<b>setZoomLevel</b>(<i>value</i>, [<i>duration</i>])

The `setZoomLevel` method is used to zoom the view in or out to the specified zoom level <i>value</i>. The <i>value</i> parameter should be a number representing the desired zoom level. The optional <i>duration</i> parameter specifies the duration of the animation in milliseconds. If not provided, the default value is 0, which means the zoom level will change instantly without any animation.

<br/><br/>
<a name="fit_view" href="#fit_view">#</a> graph.<b>fitView</b>(<i>duration</i>)

Centers and zooms the view to fit all points in the scene with an optional animation <i>duration</i>. This method is useful when you want to ensure that all nodes are visible within the current viewport. The default <i>duration</i> is 250 ms.

<br/><br/>
<a name="fit_view_by_point_indices" href="#fit_view_by_point_indices">#</a> graph.<b>fitViewByPointIndices</b>(<i>indices</i>, [<i>duration</i>], [<i>padding</i>])

The `fitViewByPointIndices` method centers and zooms the view to fit the points specified by their <i>indices</i> in the scene, with an optional animation <i>duration</i> and <i>padding</i>.

* **`indices`** (Array): An array of point indices to fit in the view.
* **`duration`** (Number, optional): The duration of the animation in milliseconds. Default is 250 ms.
* **`padding`** (Number, optional): The padding around the viewport in percentage. This value should be between 0 and 1. Default is 0.1 (10% padding).

<br/><br/>
<a name="fit_view_by_point_positions" href="#fit_view_by_point_positions">#</a> graph.<b>fitViewByPointPositions</b>(<i>positions</i>, [<i>duration</i>], [<i>padding</i>])

The `fitViewByPointPositions` method centers and zooms the view to fit the points specified by their <i>positions</i> in the scene, with an optional animation <i>duration</i> and <i>padding</i>.

* **`positions`** (Array): An array of point positions to fit in the view.
* **`duration`** (Number, optional): The duration of the animation in milliseconds. Default is 250 ms.
* **`padding`** (Number, optional): The padding around the viewport in percentage. This value should be between 0 and 1. Default is 0.1 (10% padding).

<br/><br/>
<a name="select_nodes_in_range" href="#select_nodes_in_range">#</a> graph.<b>selectPointsInRange</b>(<i>selection</i>)

Select nodes within a rectangular area defined by two corner points `[[left, top], [right, bottom]]`. The `left` and `right` values represent the horizontal position in pixels, relative to the left edge of the canvas, with `0` being the leftmost position and the width of the canvas being the rightmost position.

The `top` and `bottom` values represent the vertical position in pixels, relative to the top edge of the canvas, with `0` being the topmost position and the height of the canvas being the bottommost position.


