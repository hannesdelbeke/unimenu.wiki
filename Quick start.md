### 1. Installation
PIP install the UniMenu python module to your Python path.
```batch
pip install unimenu
```

### 2. Create menu 
#### a. from a dict
Once installed, you can run this code sample to create a new menu from a dict : `my menu/test`
```python
import unimenu
data = {"label":"my menu", "items": [{"label": "hi","command": 'print("hi")'}]}
unimenu.setup(data)
```

#### b. from classes
```python
import unimenu
menu = unimenu.Node(label="my menu")  # create a submenu, parent defaults to the menu bar
item = unimenu.Node(label="hi", command='print("hi")')  # create a menu item
menu.items.append(item)  # add the item to the submenu
menu.setup()  # setup the menu
```

#### c. from configs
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





TODO parent through parent kwarg
```python
import unimenu

menu = unimenu.Node(label="my menu")  
item = unimenu.Node(label="print hi", 
                    command='print("hi")',
                    parent_path="UNIMENU_MT_my_menu")  
menu.setup()  # setup the menu
```

Now that you are setup and know the basics, you can choose how you'd like to use UniMenu.
create menus from:
- configs
- classes
- dicts
- folders



