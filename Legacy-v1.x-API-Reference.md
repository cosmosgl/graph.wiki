<a name="set_config" href="#set_config">#</a> graph.<b>setConfig</b>(<i>config</i>)

Set [Cosmos configuration](https://github.com/cosmograph-org/cosmos/wiki/Cosmos-configuration#cosmos-configuration-properties). The changes will be applied in real time.

<a name="set_data" href="#set_data">#</a> graph.<b>setData</b>(<i>nodes</i>, <i>links</i>, [<i>runSimulation</i>])

Pass data to Cosmos: an array of <i>nodes</i> and an array of <i>links</i>. When <i>runSimulation</i> is set to `false`, the simulation won't be started automatically (`true` by default).

<a name="zoom_to_node_by_id" href="#zoom_to_node_by_id">#</a> graph.<b>zoomToNodeById</b>(<i>id</i>, [<i>duration</i>], [<i>scale</i>], [<i>canZoomOut</i>])

Center the view on the specified node (by its <i>id</i>) and zoom in with given animation <i>duration</i> and <i>scale</i> value. The default <i>duration</i> is 700 and the default <i>scale</i> is 3. To zoom in closer set a greater scale value. If the <i>scale</i> value is less than the current scale value, the view will be zoomed out. To prevent zooming out from the node, set <i>canZoomOut</i> value to `false`.

<a name="zoom_to_node_by_index" href="#zoom_to_node_by_index">#</a> graph.<b>zoomToNodeByIndex</b>(<i>index</i>, [<i>duration</i>], [<i>scale</i>], [<i>canZoomOut</i>])

Center the view on the specified node (by its <i>index</i>) and zoom in with given animation <i>duration</i> and <i>scale</i> value. The default <i>duration</i> is 700 and the default <i>scale</i> is 3. To zoom in closer set a greater scale value. If the <i>scale</i> value is less than the current scale value, the view will be zoomed out. To prevent zooming out from the node, set <i>canZoomOut</i> value to `false`.

<a name="set_zoom_level" href="#set_zoom_level">#</a> graph.<b>setZoomLevel</b>(<i>value</i>, [<i>duration</i>])

Zoom the view in or out to the specified zoom level <i>value</i> with given animation <i>duration</i>. The default <i>duration</i> is 0.

<a name="fit_view" href="#fit_view">#</a> graph.<b>fitView</b>(<i>duration</i>)

Center and zoom in/out the view to fit all nodes in the scene with given animation <i>duration</i>. The default <i>duration</i> is 250 ms.

<a name="fit_view_by_node_ids" href="#fit_view_by_node_ids">#</a> graph.<b>fitViewByNodeIds</b>(<i>ids</i>, [<i>duration</i>])

Center and zoom in/out the view to fit nodes by their <i>ids</i> in the scene with given animation <i>duration</i>. The default <i>duration</i> is 250 ms.

<a name="select_nodes_in_range" href="#select_nodes_in_range">#</a> graph.<b>selectNodesInRange</b>(<i>selection</i>)

Select nodes inside a rectangular area defined by two corner points `[[left, top], [right, bottom]]`.
The `left` and `right` values should be from 0 to the width of the canvas in pixels.

The `top` and `bottom` values should be from 0 to the height of the canvas in pixels.

<a name="select_node_by_id" href="#select_node_by_id">#</a> graph.<b>selectNodeById</b>(<i>id</i>, [<i>selectAdjacentNodes</i>])

Select a node by <i>id</i>. If you want the adjacent nodes to get selected too, provide `true` as the second argument.

<a name="select_node_by_index" href="#select_node_by_index">#</a> graph.<b>selectNodeByIndex</b>(<i>index</i>, [<i>selectAdjacentNodes</i>])

Select a node by <i>index</i>. If you want the adjacent nodes to get selected too, provide `true` as the second argument.

<a name="select_node_by_ids" href="#select_node_by_ids">#</a> graph.<b>selectNodesByIds</b>(<i>ids</i>)

Select multiple nodes by an array of their <i>ids</i>.

<a name="select_node_by_indices" href="#select_node_by_indices">#</a> graph.<b>selectNodesByIndices</b>(<i>indices</i>)

Select multiple nodes by an array of their <i>indices</i>.

<a name="unselect_nodes" href="#unselect_nodes">#</a> graph.<b>unselectNodes</b>()

Unselect all nodes.

<a name="get_selected_nodes" href="#get_selected_nodes">#</a> graph.<b>getSelectedNodes</b>()

Get an array of currently selected nodes.

<a name="get_adjacent_nodes_to_node_id" href="#get_adjacent_nodes_to_node_id">#</a> graph.<b>getAdjacentNodes</b>(<i>id</i>)

Get nodes that are adjacent to a specific node by its <i>id</i>.

<a name="get_node_radius_by_index" href="#get_node_radius_by_index">#</a> graph.<b>getNodeRadiusByIndex</b>(<i>index</i>)

Get node radius by its <i>index</i>.

<a name="get_node_radius_by_id" href="#get_node_radius_by_id">#</a> graph.<b>getNodeRadiusById</b>(<i>id</i>)

Get node radius by its <i>id</i>.

<a name="track_node_positions_by_ids" href="#track_node_positions_by_ids">#</a> graph.<b>trackNodePositionsByIds</b>(<i>ids</i>)

Track multiple node positions by their _ids_ on each Cosmos tick. Use the [**getTrackedNodePositionsMap**](#get_tracked_node_positions_map) method to get a `Map` object with node coordinates.

<a name="track_node_positions_by_indices" href="#track_node_positions_by_indices">#</a> graph.<b>trackNodePositionsByIndices</b>(<i>indices</i>)

Track multiple node positions by their _indices_ on each Cosmos tick. Use the [**getTrackedNodePositionsMap**](#get_tracked_node_positions_map) method to get a `Map` object with node coordinates.

<a name="get_tracked_node_positions_map" href="#get_tracked_node_positions_map">#</a> graph.<b>getTrackedNodePositionsMap</b>()

If node positions are tracked, get a `Map` object with node coordinates. The keys of the `Map` are the _ids_ of the nodes being tracked and the values are their X and Y coordinates in the `[number, number]` format. Works in pairs with the [**trackNodePositionsByIds**](#track_node_positions_by_ids) or [**trackNodePositionsByIndices**](#track_node_positions_by_indices) method.

<a name="get_sampled_node_positions_map" href="#get_sampled_node_positions_map">#</a> graph.<b>getSampledNodePositionsMap</b>()

For the nodes that are currently visible on the screen, get a sample of node ids with their coordinates. The keys of the `Map` are the _ids_ of the nodes being tracked and the values are their X and Y coordinates in the `[number, number]` format. The resulting number of nodes will depend on the `nodeSamplingDistance` [configuration property](https://github.com/cosmograph-org/cosmos/wiki/Cosmos-configuration#cosmos-configuration-properties), and the sampled nodes will be evenly distributed.

<a name="set_focused_node_by_id" href="#set_focused_node_by_id">#</a> graph.<b>setFocusedNodeById</b>(<i>id</i>)

Focus on a node using its _id_. A ring will be highlighted around the node that is in focus. The default color of the ring is white, but it can be changed using the <i>focusedNodeRingColor</i> configuration. 

<a name="set_focused_node_by_index" href="#set_focused_node_by_index">#</a> graph.<b>setFocusedNodeByIndex</b>(<i>index</i>)

Focus on a node using its _index_. A ring will be highlighted around the node that is in focus. The default color of the ring is white, but it can be changed using the <i>focusedNodeRingColor</i> configuration. 

<a name="start" href="#start">#</a> graph.<b>start</b>([<i>alpha</i>])

Start the simulation. The <i>alpha</i> value can be from 0 to 1 (1 by default). The higher the value, the more initial energy the simulation will get.

<a name="pause" href="#pause">#</a> graph.<b>pause</b>()

Pause the simulation.

<a name="restart" href="#restart">#</a> graph.<b>restart</b>()

Restart the simulation.

<a name="step" href="#step">#</a> graph.<b>step</b>()

Render only one frame of the simulation. The simulation will be paused if it was active.

<a name="destroy" href="#destroy">#</a> graph.<b>destroy</b>()

Destroy this Cosmos instance.


<a name="get_zoom_level" href="#get_zoom_level">#</a> graph.<b>getZoomLevel</b>()

Get current zoom level of the view.

<a name="get_node_positions" href="#get_node_positions">#</a> graph.<b>getNodePositions</b>()

Get an object with node coordinates, where keys are the _ids_ of the nodes and values are their X and Y coordinates in the `{ x: number; y: number }` format.

<a name="get_node_positions_map" href="#get_node_positions_map">#</a> graph.<b>getNodePositionsMap</b>()

Get a `Map` object with node coordinates, where keys are the _ids_ of the nodes and the values are their X and Y coordinates in the `[number, number]` format.

<a name="get_node_positions_array" href="#get_node_positions_array">#</a> graph.<b>getNodePositionsArray</b>()

Get an array of `[number, number]` arrays corresponding to the X and Y coordinates of the nodes.

<a name="space_to_screen_position" href="#space_to_screen_position">#</a> graph.<b>spaceToScreenPosition</b>(<i>coordinates</i>)

Converts the X and Y node <i>coordinates</i> in the `[number, number]` format from the space coordinate system to the screen coordinate system.

<a name="space_to_screen_radius" href="#space_to_screen_radius">#</a> graph.<b>spaceToScreenRadius</b>(<i>radius</i>)

Converts the node <i>radius</i> value from the space coordinate system to the screen coordinate system.

<a name="is_simulation_running" href="#is_simulation_running">#</a> graph.<b>isSimulationRunning</b>

A boolean value showing whether the simulation is active or not.

<a name="max_point_size" href="#max_point_size">#</a> graph.<b>maxPointSize</b>

The maximum point size the user's hardware can render. This value is a limitation of the `gl.POINTS` primitive of WebGL and differs from GPU to GPU.

