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
data = {"label":"my menu", "items": [{"label": "test","command": 'print("hello world")'}]}
unimenu.setup(data)
```

#### b. from classes
```python
import unimenu
menu = unimenu.Node(label="my submenu")  # create a submenu, parent defaults to the menu bar
item = unimenu.Node(label="hi", command='print("hi")')  # create a menu item
menu.items.append(item)  # add the item to the submenu
menu.setup()  # setup the menu
```


TODO parent through parent kwarg
```python
import unimenu

menu = unimenu.Node(label="my submenu")  
item = unimenu.Node(label="hi", 
                    command='print("hi")',
                    parent_path="UNIMENU_MT_my_submenu")  
menu.setup()  # setup the menu
```

Now that you are setup and know the basics, you can choose how you'd like to use UniMenu.
create menus from:
- configs
- classes
- dict
- a tools folder



