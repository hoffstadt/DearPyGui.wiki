# NEW IN 0.6.197
## Basics
A Node Editor presents an editable schematic or graph, displaying nodes and the connections between their attributes. It allows you to view, modify, and create new node connections. You can see an example below:

![](https://raw.githubusercontent.com/Nelarius/imnodes/master/img/imnodes.gif?token=ADH_jEpqbBrw0nH-BUmOip490dyO2CnRks5cVZllwA%3D%3D)

### There are 4 main components:
1. **Node Editor** - the area in which the nodes are located
2. **Nodes** - the free floating "windows" which contains attributes
3. **Attributes** - the collections of widgets with pins to create links to/from. Can be input, output, or static.
4. **Links** - the connections between attributes

## Regular usage
You must first create a node editor, followed by nodes which contains attributes. Attributes can contain any _Dear PyGui_ widgets. Below is a basic example. You can grab an output pin and connect it to an input pin. You can detach a link by **ctrl** clicking and dragging the link away.
```python
with node_editor("Node Editor"):

    with node("Node 1"):

        with node_attribute("Node A1"):
            add_input_float("F1", width=150)

        with node_attribute("Node A2", output=True):
            add_input_float("F2", width=150)

    with node("Node 2##demo"):

        with node_attribute("Node A3"):
            add_input_float("F3", width=200)

        with node_attribute("Node A4", output=True):
            add_input_float("F4", width=200)
```

## Link and Delink Callbacks
You can specify a callback to be ran when a link is created or destroyed like so:
```python
with node_editor("Node Editor 1", link_callback=some_link_callback, delink_callback=some_delink_callback):
    pass
```

## Programmatic Control
You can create and destroy links programmatically using `add_node_link(...)`  and `delete_node_link(...)` like so:
```python
add_node_link("Node Editor 1", "Node A2", "Node A3")
delete_node_link("Node Editor 1", "Node A2", "Node A3")
```

You can also retrieve selected nodes and links (and clear this selections with the following commands)
```python
get_selected_nodes("Node Editor 1")
get_selected_links("Node Editor 1")
get_links("Node Editor 1")
clear_selected_nodes("Node Editor 1")
clear_selected_links("Node Editor 1")
```