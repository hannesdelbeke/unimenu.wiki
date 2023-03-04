### 1. Installation
PIP install the UniMenu python module to your Python path.
```batch
pip install unimenu
```

### 2. Create menu 
Once installed, you can start making menus.

#### 💻a. from a dict
The dict is the most basic setup, but in production use Node classes instead.
Run this code sample to create a new menu from a dict : `my menu/test`
```python
import unimenu
data = {"label":"my menu", "items": [{"label": "hi", "command": 'print("hi")'}]}
unimenu.setup(data)
```

#### 💻b. from classes
The Node classes let you build a menu, and manipulate every part of your menu hierarchy.
When ready, you can call `setup()` to create the menu in the app.
Or maybe you don't want to make a menu, but just load the data in a custom tool with `my_root_node.all_command_nodes`, or just get the name `node.label`

```python
import unimenu
menu = unimenu.Node(label="my menu")  # create a menu
item = unimenu.Node(label="hi", command='print("hi")')  # create a menu item
menu.items.append(item)  # add the item to the menu
menu.setup()  # setup the menu in the app, parented by default to the main menu bar
```

#### 📝c. from configs
A config can be of type YAML or JSON, the `load_config` method will autodetect the type
```yaml
items:
  - label: my menu
    items:
      - label: print hi
        command: print("hi")
```

```python
import unimenu
unimenu.setup("path/to/config.yaml")
```

#### 📂d. from a folder/python module
UniMenu can create a menu from a bunch of tools in a folder.
This way you can just add new scripts to a folder without having to update a menu.
This can save time, but might not give you as much control as a config or classes.

> [!TODO]
> (not yet supported) You can always load the folder in a node-tree and then manipulate the nodes.

The folder needs to be a python module, importable from PATH & have an `__init__` file
```python
import unimenu
# import all tools from the cool_tools folder
unimenu.setup_module("cool_tools", function_name="run")  
```



> [!TODO]
> TODO parent through parent kwarg
> ```python
> import unimenu
> 
> menu = unimenu.Node(label="my menu")  
> item = unimenu.Node(label="print hi", 
>                     command='print("hi")',
>                     parent_path="UNIMENU_MT_my_menu")  
> menu.setup()  # setup the menu
> ```