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
UniMenu can automatically create a menu from a folder with python files.
Great for a folder full of tools that need launching when clicking a button.
This can save time, but gives less control as a config or a menu from classes. But you could load the folder in a node-tree with `unimenu.load_module()` and then manipulate the nodes.

1.  Ensure the folder is [importable](https://docs.python.org/3/tutorial/modules.html#the-module-search-path) as a module (your module should be in the `sys.path` & contain an `__init__` file)
2.  Create a method in all submodules with the same name, e.g. `def show()`

The folder needs to be a python module, importable from PATH & have an `__init__` file
```python
import unimenu
# import all tools from the cool_tools folder
unimenu.setup_module("cool_tools", function_name="show"")  
```



> [!TODO]
> TODO parent through parent kwarg / config
> ```python
> import unimenu
> 
> menu = unimenu.Node(label="my menu")  
> item = unimenu.Node(label="print hi", 
>                     command='print("hi")',
>                     parent_path="UNIMENU_MT_my_menu")  
> menu.setup()  # setup the menu
> ```


## menu attributes
So you now know how to make a basic menu. But what else can you do with a config or a MenuNode?
